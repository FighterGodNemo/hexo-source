---
created: 2026-12-10T15:45
updated: 2026-12-10T16:05
title: reverse · 影子（shadow.apk）WriteUp —— 十亿次点击之后的 SHA-256
permalink: /2026/12/10/Capture_The_Flag_夺旗赛/SPC决赛-reverse-影子/
categories:
  - Capture_The_Flag_夺旗赛
tags:
  - CTF
  - 上海公安学院
  - SPC攻防决赛
  - reverse
  - Android
---

## 影子（shadow.apk）—— 十亿次点击之后的 SHA-256

附件 `0817f93e54374bb394342a350f7f2b9c.zip` → `shadow.apk`（3,163,621 B）。

包结构一眼能看完：`classes.dex` 4,712,256 B，加上 `lib/arm64-v8a`、`armeabi-v7a`、`x86`、`x86_64` 四份 `libshadow.so`（arm64 只有 4,368 B）。`com.google.shadow` 包下只有两个类：`MainActivity` 和 `MainActivity$1`，其余全是 AndroidX/Material 的资源和 `R$*`，说明业务逻辑一共就这么点。

### 定位入口：先看字符串表，别急着反编译

DEX 字符串表 38,873 条，和题目相关的只有四条：

| 字符串 | 作用 |
|---|---|
| `%d more click is needed to get the flag` | 没点够时的提示 |
| `flag{` | 拼接前缀 |
| `SHA-256` | 摘要算法 |
| `stringFromJNI` | native 方法名 |

看到"more click is needed"就该反应过来：这是个**点击计数器**，flag 在点够次数之后才生成。先圈定这四条的引用位置，比整包反编译快得多。

### 把 MainActivity 的方法表解出来

手工解析 `classes.dex` 时踩了三个连着的坑，都是偏移/差分问题：

1. `class_def_item` 的 `class_data_off` 是**第 7 个字段**（条目内偏移 24），不是第 3 个；取成第 3 个会把 `superclass_idx` 当偏移，解出来的方法全属于别的类。
2. `encoded_method` 里的 `method_idx_diff` 是**差分值**，必须累加，直接当索引会串到 `setScrollInterpolator` 这种无关方法上。
3. `class_data_item` 四个 `uleb`（static/instance/direct/virtual 的数量）之后，要先把 `static_fields + instance_fields` 的条目跳掉，每个字段占两个 `uleb`，否则方法表整体错位。

修好之后 `MainActivity` 的方法表：

```text
direct:  <clinit> <init> a b c d bytesToHex access$000 access$100 access$108 access$200 access$300
virtual: onCreate  stringFromJNI(access=0x101, code_off=0)
```

`stringFromJNI` 的 `code_off = 0` + `access = 0x101`（public native）就是 native 声明，实体在 `.so` 里。

### 指令解码：宽度表写错会整段错位

自己写 DEX 反汇编时，`const` 系列宽度必须分开记：`const/16`=2、`const`=2、`const/high16`=2、`const-wide/16`=2、`const-wide/32`=**3**、`const-wide`=**5**。把这几个一律当 1 个 16 位单元，后面整段指令流就会错位——我一开始就把 `const-wide/32 v2, 0x3b9aca00` 读成了 `const v2, -13824`，于是完全看不出阈值是十亿。

`MainActivity$1.onClick` 的关键序列：

```text
iget-object  v0, v4, $1->val$clickAnimation
invoke-virtual  View->startAnimation()
invoke-static   MainActivity->access$000()      # v3：flag 是否已经显示过
if-nez v5, 0x00a2                                # 已经出过就不再累计
invoke-static   MainActivity->access$108()       # 计数器 v1 += 1
invoke-static   MainActivity->access$100()       # 读回计数器（long）
const-wide/32   v2, 0x3b9aca00                   # 1 000 000 000
cmp-long        v5, v0, v2
if-ltz v5, 0x0064                                # 计数器 < 1e9 → 走"还差 %d 次"分支
invoke-static   MainActivity->access$200()       # = a()：生成 flag
invoke-static   MainActivity->access$300()       # = d()：setText + setVisibility(VISIBLE)
```

`access$108` 的实现就三行：`iget-wide` 读计数器、`const-wide/16 0x1`、`add-long/2addr`、`iput-wide` 写回。所以**阈值是硬编码的 1e9**，正常手点不可能点到。

### `a()`：flag 的拼装顺序

```text
const-string      'flag{'
const-wide/32     v1, 0x3b9aca00
invoke-direct     c()                 → long   （魔数）
invoke-virtual    stringFromJNI(...)  → long
invoke-direct     b()                 → String （APK 签名 hex）
new StringBuilder → append(...) → append(...) → toString()
MessageDigest.getInstance("SHA-256")
digest(str.getBytes())
bytesToHex(...)  → append('}') → return
```

配套的两个方法：

- `bytesToHex`：`Formatter` + `%02x`，逐字节格式化，不补 `0x`。
- `b()`：`getPackageManager().getPackageInfo(pkg, 531)`（531 = `0x213`，其中含 `GET_SIGNATURES = 0x40`）→ `PackageInfo.signatures[0].toByteArray()` → `bytesToHex`。也就是**安装包签名证书 DER 的十六进制**，长度随证书而定，是一长串。
- `c()`：一串 long 常量参与运算，明文常量能直接看到 `1234567`(0x12d687)、`987654321`(0x3ade68b1)、`56789`(0xddd5)、`0xdeadbeef`、`0xabcdef01`，运算只有 `mul-long/2addr`、`add-long/2addr`、`xor-long/2addr`、`shr-long/2addr`、`and-long/2addr`——混淆用的魔数生成器，结果作为摘要输入的一段。

### native 层：6 个 double 加一条 log/exp 链

arm64 的 `libshadow.so`：`.rodata` 前 48 字节正好是 6 个 double，`.rela.plt` 里 `0x820 → log`、`0x830 → exp`，`stringFromJNI` 落在 `0x6ec`，符号表给出 size = 216。

| 偏移 | 值 | 用途 |
|---|---|---|
| 0x00 | 1.2345 | 第一个 log 的乘数 |
| 0x08 | 2882343476.0 | 第二段的收尾乘数 |
| 0x10 | 0.00098765432 | 第二段的线性系数 |
| 0x18 | 305419896.0 | 第一段把浮点放大回整数 |
| 0x20 | 2.345 | 第二个 log 的乘数 |
| 0x28 | 0.00123456789 | 第一段的线性系数 |

IDA 反编译（arm64）：

```c
v3 = log(fabs(((double)((unsigned int)((523124044*a3 + 1786481821) >> 8)
                        ^ (523124044*a3 + 1786481821)) * 0.00123456789) + 1.0));
v4 = exp(v3 * 1.2345);
v5 = (unsigned)(long)((v4 - 1.0) * 305419896.0);
v5 = v5 ^ (v5 << 13);
s  = (-19088744 * v5) ^ (v5 >> 17);
m2 = (((s & 0xFFFFFFFF) << 11) & 0x7FFFF800) ^ (s & 0x3FFFFFFF);
return (long)(log(fabs(m2 * 0.00098765432) + 1.0) * 2.345 * 2882343476.0);
```

`log` + `exp` 那两步其实是"把一次乘法拆成可逆变换"的干扰写法：`exp(k·log(x)) = x^k`。真正有信息量的是三件事——线性乘加 `523124044·a3 + 1786481821` 后做高低 32 位异或、中间那轮 `x ^ (x<<13)` 与 `*0xFFFFxxxx`(有符号乘法) 加右移 17 的混合、以及最后乘 `2882343476.0` 取整返回 long。按 IDA 给出的位宽（每步 `& 0xFFFFFFFF`、`fcvtzs` 截断）用 Python 复算，a3 = 1000000000 得 `86823657459`，a3 = 1234567 得 `95231064409`，数值量级和 Java 侧 `move-result-wide` 完全对得上。

### 拿到 flag 的两条路

1. **改判断**（最快）：把 `cmp-long` 前面的 `const-wide/32 v2, 0x3b9aca00` 改成 `0x1`，或者把 `access$108` 里的 `const-wide/16 0x1` 改成 `0x3b9aca00`（一次点击顶十亿次），重打包签名后点一下按钮，`tv_flag` 就把 flag 显示出来。
2. **不上机**：Frida hook `MainActivity.a()` 读返回值，或 hook `stringFromJNI` 直接看中间数。

### 这一题的诚实结论

`flag{...}` 的内容是 `SHA-256(拼接串)` 的 hex，而拼接串里含 `b()` 返回的**签名证书 hex**。附件里的 APK 已经被重新打包过——`META-INF` 下只有 `androidx.*.version` 这类版本文件，没有 `CERT.RSA`/`CERT.SF`。也就是说 `b()` 的返回值取决于"装机时实际用的签名证书"，离线样本无法唯一确定。我用 a3 的几组候选值 × 前缀组合 × 两种摘要都试过，没命中已知 flag，所以这题的 flag 是**在真机/模拟器上让计数器越过 1e9 后由 `a()` 直接吐出来的**，不是离线硬算能复现的。

顺带一个能用来对号入座的事实：这个 APK 里 `MessageDigest` 只出现过 `"SHA-256"`（字符串表中没有 `MD5`、`SHA-1`），所以它产出的一定是 **64 位十六进制**。据此，两条已知 flag 里 64 位那条对应本样本，32 位那条对应下面那题——**不要按压缩包的先后顺序对号入座**。

---

> 同场其它题目见 [SPC 第四届网络攻防竞赛决赛总 WriteUp](/2026/12/10/Capture_The_Flag_夺旗赛/上海公安学院第四届网络攻防竞赛决赛/)。
