# 同级 Git 仓库总览（含 HTTP 协议 submodule 路径）

> 扫描路径：`D:\develops\git\github\asm\`（下文统一写作 `asm/`）
> 扫描结果：共 **29 个目录，全部是独立 Git 仓库**；除本仓库 `asm_lang` 外，有 **28 个同级仓库**。
> 本仓库 `asm_lang` 目前为空仓库（无 remote），定位为「文档 + 索引」的元仓库。

---

## 1. 这些仓库整体在干什么

一句话：**这是一个围绕「汇编语言 / 指令集 / 计算机底层」的个人学习与实验仓库群**。

按投入方向可分成六类：

| 类别 | 主题 | 代表仓库 |
| --- | --- | --- |
| A. 教材与随书代码 / 学习笔记 | 王爽、Kip Irvine、李忠、《Professional Assembly Language》、0xAX 博客 | `Assembly-Language`、`assembly3`、`x86_assembly`、`asm` |
| B. 习题、实验与课程作业 | 课后答案、实验、CS61C Project 2 | `AssemblyLab`、`Intel-Assembly-Language-Programming-Exercises`、`cs61c-fa26-proj2` |
| C. 工具链与环境验证 | NASM / SASM / GAS / MASM / XIRASM 的「能不能跑通」 | `test_asm_sasm`、`test_asm_xirasm`、`test_nasm`、`test_xirasm_calc` |
| D. 系统级：启动与固件 | 引导扇区、UEFI Bootloader、SeaBIOS + QEMU + GDB | `mybootloader`、`test_asm_seabios`、`Apollo-11` |
| E. 性能工程与实战 | SIMD 手写汇编做数据分析、NPU 算子、FFmpeg 汇编课程 | `asm-data-engine`、`npu-hotspot-asm`、`asm-lessons` |

> 六类之间有交叉（例如 `Apollo-11` 既是固件样本也是第三方资料，`test_nasm` 既是练习也是工具链验证），故各类数量之和大于 28。

下面按类别逐个介绍。

---

## 2. 分类逐个介绍

### A. 教材与随书代码 / 学习笔记

| 目录 | 用途 | 关键内容 |
| --- | --- | --- |
| `Assembly-Language` | 王爽《汇编语言（第四版）》配套仓库 | 全书检测点、实验、课程设计答案；`汇编语言.md` 全文、插图、源代码、DOSBox 0.74 |
| `Assembly2` | 王爽《汇编语言（第三版）》的 300 个例程 | 编号目录 `001 - 二的三次方` … `026 - ...`，逐个覆盖 LOOP、栈、段、串操作、大小写转换等 |
| `AssemblyLab` | 王爽《汇编语言（第四版）》实验专用 | `Lab4`–`Lab15` + `Checkpoints` + `Project1`，另附 `masm/`、`cpu_instruction_check/` 等辅助目录 |
| `assembly3` | 王爽《汇编语言（第三版）》系统性笔记 | `doc/` 下 18 章 Markdown：环境搭建、寄存器、内存访问、中断、端口、直接定址表、BIOS 调用等 |
| `asm-study` | 王爽《汇编语言（第四版）》学习代码 | `Lab/`、`p-ex/`，环境为 DOSBox 0.74 + MASM |
| `x86_assembly` | 李忠《x86 汇编语言：从实模式到保护模式》配套代码 | `c05`–`c18` 章，NASM 编写；MBR、段/分页、特权级、中断；GitHub Actions 自动汇编校验 |
| `codeOfAssembly` | 同上书（李忠）的源代码备份 | 章节源码 + PDF + `booktool/`，CI 用 NASM 2.07 校验各章源码 |
| `assembly-lang` | 《Professional Assembly Language》边读边敲 | 大量 `.s`（AT&T / GAS 语法）与 `.c` 片段，`docs/` 有逐文件详解；CI 跨 Linux/Windows/macOS 校验 |
| `asmbook` | Kip Irvine 教材的 VS 示例工程 | `Project32_*` / `Project64_*`（VS2019/2022/2026）+ `Irvine/` 库，用于直接打开编译 |
| `asm` | 0xAX/asm 博客文章仓库（fork） | x86_64 + GNU/Linux 主题的系列长文：架构、系统调用、栈/堆、浮点、C 调汇编；计划补 ARM64 |
| `asm_code` | Linux 汇编开发指南资料索引 | 知乎 / IBM developerWorks 两篇经典教程的链接，附 `hello.s` 等示例 |
| `Assembly` | x86 概念笔记（fork） | `Number.md`（计算机中的数）、`BitOperation.md`（位运算）、`Notes/`、`segment.c`（GDT 辅助理解） |

> 说明：A 类实际 12 个，其中「教材主线」以王爽（16 位 8086 / 实模式）和 Kip Irvine（32/64 位 MASM / Windows）两条线为主，李忠 / 《Professional Assembly Language》补 保护模式 与 Linux/GAS 语法。

### B. 习题、实验与课程作业

| 目录 | 用途 | 关键内容 |
| --- | --- | --- |
| `Assembly-Language-for-x86-processors---Kip-Irvine-solutions-for-parts-4-16-` | Kip Irvine 教材第 4–16 部分习题解答 | 根目录保留原始 `.txt` 片段；`solutions/partNN/` 为可构建版本，第 13 章含 C++ + MASM 混合工程 |
| `Intel-Assembly-Language-Programming-Exercises` | Kip Irvine 第 7 版习题解答（VS 工程） | `.sln` 解决方案，依赖 Irvine32 库，VS + MASM 环境 |
| `cs61c-fa26-proj2` | UC Berkeley CS61C Project 2: CS61Classify | `src/`、`tests/`、`convert.py`、`framework.py`，课程框架代码（RISC-V / 分类神经网络方向） |
| `test_asm_seabios` | SeaBIOS + QEMU + GDB 从复位向量单步调试 | `seabios/` 为子模块，`docs/` 有逐行代码导读，`build-seabios.sh` 编译固件 |
| `test_nasm` | NASM 循序渐进练习（Gitee） | `day00`–`day90` 系列：打印、宏、函数、数组、SIMD、结构体、CMake 混编、IDA 使用等 |
| `test_sasm` | SASM 学习工程 | `Makefile.win` / `Makefile.linux`，Windows `new.asm` 与 Linux `linux/*.asm` 双平台示例 |

### C. 工具链与环境验证

| 目录 | 用途 | 关键内容 |
| --- | --- | --- |
| `test_asm_sasm` | 用 SASM 自带工具链构建 Win64 NASM 程序 | `build.ps1`（默认 SASM 的 nasm + MinGW64 gcc，可选 MSYS2 UCRT64）；示例计算 1..100 累加 |
| `testasm` | NASM 最小示例集 | `hello.asm`、`helloworld.asm`、`createfile.asm`、`testfile.c`，源自 NASM 教程；`test.sh` |
| `linuxnasm` | Linux NASM HelloWorld | `HelloWorld.s` / `.o` / `.out`，附 CSDN 教程链接 |
| `test_asm_xirasm` | 在 GitHub Actions 上验证 XIRASM 0.3.5 | 验证「中文源码 → UTF-8 控制台 → listing → 二进制」全链路不乱码；演示汇编期函数/循环生成平方表 |
| `test_xirasm_calc` | XIRASM 写的科学计算器 | `linux-x86-64` 分支为 ELF64 + System V AMD64 ABI；`main` 为 Win64 PE64 + Win64 ABI；仓库自带 `tools/xirasm.exe` |
| `test_nasm` / `test_sasm` / `AssemblyLab` | 见 B 类，同样承担工具链验证 | — |
| `asm_code` / `linuxnasm` | 见 A/C，偏 Linux + GAS/NASM 语法入门 | — |

### D. 系统级：启动与固件

| 目录 | 用途 | 关键内容 |
| --- | --- | --- |
| `mybootloader` | 自己写的 UEFI x86-64 Bootloader（ThinkBook 2024） | UEFI 菜单、链式启动 Windows `bootmgfw.efi`、启动 UEFI Shell、COM1 日志；保留 512 字节 BIOS MBR 作参考；`mini/` 为分步骤教学版 |
| `test_asm_seabios` | 见 B 类：QEMU 单步观察 CPU 复位后的第一条汇编 | — |
| `Apollo-11` | 阿波罗 11 号制导计算机（AGC）原始源码 | `Comanche055/`（指令舱）、`Luminary099/`（登月舱）汇编源码；NASA 历史代码，非 x86 |

### E. 性能工程与实战

| 目录 | 用途 | 关键内容 |
| --- | --- | --- |
| `asm-data-engine` | 用 x86-64 手写汇编 + SIMD 做数据分析 | 纽约出租车金额列 → `amounts.bin`（raw double）→ NASM 实现 SUM/AVG/MIN/MAX/COUNT，SSE2/AVX2/AVX-512，与 C 对比性能；CMake + benchmarks + tests |
| `npu-hotspot-asm` | NPU 自定义 ISA 热点算子的手写汇编工程模板 | 位精确 C 参考实现 + AVX2 intrinsics + 手写 AVX2 汇编 + 运行时派发 + 自动位精确校验 + 性能门禁，全部接入 GitHub Actions |
| `asm-lessons` | FFmpeg 汇编学校（FFmpeg Assembly School） | `lesson_01`–`lesson_03`，多语言 README（含中文 `README.zh.md`），讲汇编在 FFmpeg 中的实际用法，前置要求 C 指针 |

### F. 第三方 / 资料型

| 目录 | 用途 | 关键内容 |
| --- | --- | --- |
| `Apollo-11` | 见 D 类 | 唯一非 x86 的指令集样本（AGC） |
| `Assembly` | 见 A 类，偏概念速查 | 数制、位运算、GDT |

---

## 3. HTTP 协议（HTTPS）仓库路径

现有 remote 基本都是 **SSH 形式**（`git@github.com:owner/repo.git`）。转换为 HTTP(S) 形式的规则：

```
git@github.com:OWNER/REPO.git   →  https://github.com/OWNER/REPO.git
git@gitee.com:OWNER/REPO.git    →  https://gitee.com/OWNER/REPO.git
git@HOST_ALIAS:OWNER/REPO.git   →  查 ~/.ssh/config 的 Hostname 后套用对应站点
```

注意点：

- `github.com` 的 SSH 配置走 `ssh.github.com:443`（见 `~/.ssh/config`），但 HTTP 地址仍是 `https://github.com/...`。
- `asm` 的 remote 是自定义别名 `git@wdidada126_github.com:wdidada126/asm.git`，该别名在 ssh config 中 `Hostname ssh.github.com`、账号 `wdidada@126.com`，因此对应的 HTTPS 路径**推断**为 `https://github.com/wdidada126/asm.git`；其上游原仓库是 `https://github.com/0xAX/asm.git`。此条使用前请确认账号/仓库归属。
- `Assembly`、`codeOfAssembly` 有**两个 remote**（上游 + 自己的 fork）；`test_sasm` 同时有 Gitee 与 GitHub。下表取主路径并在备注列出备用。
- `test_asm_seabios` 自身还带一个子模块 `https://github.com/qemu/seabios.git`（见其 `.gitmodules`），嵌套拉取时需 `--recurse-submodules`。
- HTTPS 需要凭据（PAT / Git Credential Manager），SSH 走密钥；若仓库为私有，用 HTTPS 前先配好凭据。

### 完整 URL 清单（28 个）

| # | 目录名 | HTTP 协议仓库路径 | 备注 |
| --- | --- | --- | --- |
| 1 | `Apollo-11` | `https://github.com/chrislgarry/Apollo-11.git` | 上游 NASA AGC |
| 2 | `Assembly` | `https://github.com/edidada/Assembly.git` | 备用上游 `https://github.com/Richyeohx/Assembly.git` |
| 3 | `Assembly-Language` | `https://github.com/edidada/Assembly-Language.git` | |
| 4 | `Assembly-Language-for-x86-processors---Kip-Irvine-solutions-for-parts-4-16-` | `https://github.com/edidada/Assembly-Language-for-x86-processors---Kip-Irvine-solutions-for-parts-4-16-.git` | |
| 5 | `Assembly2` | `https://github.com/edidada/Assembly2.git` | |
| 6 | `AssemblyLab` | `https://github.com/edidada/AssemblyLab.git` | |
| 7 | `Intel-Assembly-Language-Programming-Exercises` | `https://github.com/edidada/Intel-Assembly-Language-Programming-Exercises.git` | |
| 8 | `asm` | `https://github.com/wdidada126/asm.git` | 由 SSH 别名推断，待确认；上游 `https://github.com/0xAX/asm.git` |
| 9 | `asm-data-engine` | `https://github.com/edidada/asm-data-engine.git` | |
| 10 | `asm-lessons` | `https://github.com/edidada/asm-lessons.git` | |
| 11 | `asm-study` | `https://github.com/edidada/asm-study.git` | |
| 12 | `asm_code` | `https://github.com/edidada/asm_code.git` | |
| 13 | `asmbook` | `https://github.com/edidada/asmbook.git` | |
| 14 | `assembly-lang` | `https://github.com/edidada/assembly-lang.git` | |
| 15 | `assembly3` | `https://github.com/edidada/assembly3.git` | |
| 16 | `codeOfAssembly` | `https://github.com/edidada/codeOfAssembly.git` | 备用 `https://github.com/liracle/codeOfAssembly.git` |
| 17 | `cs61c-fa26-proj2` | `https://github.com/edidada/cs61c-fa26-proj2.git` | |
| 18 | `linuxnasm` | `https://github.com/edidada/linuxnasm.git` | |
| 19 | `mybootloader` | `https://github.com/edidada/mybootloader.git` | |
| 20 | `npu-hotspot-asm` | `https://github.com/edidada/npu-hotspot-asm.git` | |
| 21 | `test_asm_sasm` | `https://github.com/edidada/test_asm_sasm.git` | |
| 22 | `test_asm_seabios` | `https://github.com/edidada/test_asm_seabios.git` | 内含子模块 `https://github.com/qemu/seabios.git` |
| 23 | `test_asm_xirasm` | `https://github.com/edidada/test_asm_xirasm.git` | |
| 24 | `test_nasm` | `https://gitee.com/edidada/test_nasm.git` | Gitee |
| 25 | `test_sasm` | `https://gitee.com/edidada/test_sasm.git` | 备用 `https://github.com/edidada/test_sasm.git` |
| 26 | `test_xirasm_calc` | `https://github.com/edidada/test_xirasm_calc.git` | |
| 27 | `testasm` | `https://github.com/edidada/testasm.git` | |
| 28 | `x86_assembly` | `https://github.com/edidada/x86_assembly.git` | |

---

## 4. 作为 git submodule 添加（HTTP 协议）

### 4.1 `.gitmodules` 写法

把下面内容存为仓库根目录 `.gitmodules`（`path` 建议与同级目录同名，便于对照）：

```gitconfig
[submodule "Apollo-11"]
	path = repos/Apollo-11
	url = https://github.com/chrislgarry/Apollo-11.git
[submodule "Assembly"]
	path = repos/Assembly
	url = https://github.com/edidada/Assembly.git
[submodule "Assembly-Language"]
	path = repos/Assembly-Language
	url = https://github.com/edidada/Assembly-Language.git
[submodule "Assembly-Language-for-x86-processors---Kip-Irvine-solutions-for-parts-4-16-"]
	path = repos/Assembly-Language-for-x86-processors---Kip-Irvine-solutions-for-parts-4-16-
	url = https://github.com/edidada/Assembly-Language-for-x86-processors---Kip-Irvine-solutions-for-parts-4-16-.git
[submodule "Assembly2"]
	path = repos/Assembly2
	url = https://github.com/edidada/Assembly2.git
[submodule "AssemblyLab"]
	path = repos/AssemblyLab
	url = https://github.com/edidada/AssemblyLab.git
[submodule "Intel-Assembly-Language-Programming-Exercises"]
	path = repos/Intel-Assembly-Language-Programming-Exercises
	url = https://github.com/edidada/Intel-Assembly-Language-Programming-Exercises.git
[submodule "asm"]
	path = repos/asm
	url = https://github.com/wdidada126/asm.git
[submodule "asm-data-engine"]
	path = repos/asm-data-engine
	url = https://github.com/edidada/asm-data-engine.git
[submodule "asm-lessons"]
	path = repos/asm-lessons
	url = https://github.com/edidada/asm-lessons.git
[submodule "asm-study"]
	path = repos/asm-study
	url = https://github.com/edidada/asm-study.git
[submodule "asm_code"]
	path = repos/asm_code
	url = https://github.com/edidada/asm_code.git
[submodule "asmbook"]
	path = repos/asmbook
	url = https://github.com/edidada/asmbook.git
[submodule "assembly-lang"]
	path = repos/assembly-lang
	url = https://github.com/edidada/assembly-lang.git
[submodule "assembly3"]
	path = repos/assembly3
	url = https://github.com/edidada/assembly3.git
[submodule "codeOfAssembly"]
	path = repos/codeOfAssembly
	url = https://github.com/edidada/codeOfAssembly.git
[submodule "cs61c-fa26-proj2"]
	path = repos/cs61c-fa26-proj2
	url = https://github.com/edidada/cs61c-fa26-proj2.git
[submodule "linuxnasm"]
	path = repos/linuxnasm
	url = https://github.com/edidada/linuxnasm.git
[submodule "mybootloader"]
	path = repos/mybootloader
	url = https://github.com/edidada/mybootloader.git
[submodule "npu-hotspot-asm"]
	path = repos/npu-hotspot-asm
	url = https://github.com/edidada/npu-hotspot-asm.git
[submodule "test_asm_sasm"]
	path = repos/test_asm_sasm
	url = https://github.com/edidada/test_asm_sasm.git
[submodule "test_asm_seabios"]
	path = repos/test_asm_seabios
	url = https://github.com/edidada/test_asm_seabios.git
[submodule "test_asm_xirasm"]
	path = repos/test_asm_xirasm
	url = https://github.com/edidada/test_asm_xirasm.git
[submodule "test_nasm"]
	path = repos/test_nasm
	url = https://gitee.com/edidada/test_nasm.git
[submodule "test_sasm"]
	path = repos/test_sasm
	url = https://gitee.com/edidada/test_sasm.git
[submodule "test_xirasm_calc"]
	path = repos/test_xirasm_calc
	url = https://github.com/edidada/test_xirasm_calc.git
[submodule "testasm"]
	path = repos/testasm
	url = https://github.com/edidada/testasm.git
[submodule "x86_assembly"]
	path = repos/x86_assembly
	url = https://github.com/edidada/x86_assembly.git
```

### 4.2 可执行的 `git submodule add` 命令

在本仓库根目录执行（PowerShell / Git Bash 均可，注意路径用正斜杠）：

```bash
git submodule add https://github.com/chrislgarry/Apollo-11.git repos/Apollo-11
git submodule add https://github.com/edidada/Assembly.git repos/Assembly
git submodule add https://github.com/edidada/Assembly-Language.git repos/Assembly-Language
git submodule add https://github.com/edidada/Assembly-Language-for-x86-processors---Kip-Irvine-solutions-for-parts-4-16-.git repos/Assembly-Language-for-x86-processors---Kip-Irvine-solutions-for-parts-4-16-
git submodule add https://github.com/edidada/Assembly2.git repos/Assembly2
git submodule add https://github.com/edidada/AssemblyLab.git repos/AssemblyLab
git submodule add https://github.com/edidada/Intel-Assembly-Language-Programming-Exercises.git repos/Intel-Assembly-Language-Programming-Exercises
git submodule add https://github.com/wdidada126/asm.git repos/asm
git submodule add https://github.com/edidada/asm-data-engine.git repos/asm-data-engine
git submodule add https://github.com/edidada/asm-lessons.git repos/asm-lessons
git submodule add https://github.com/edidada/asm-study.git repos/asm-study
git submodule add https://github.com/edidada/asm_code.git repos/asm_code
git submodule add https://github.com/edidada/asmbook.git repos/asmbook
git submodule add https://github.com/edidada/assembly-lang.git repos/assembly-lang
git submodule add https://github.com/edidada/assembly3.git repos/assembly3
git submodule add https://github.com/edidada/codeOfAssembly.git repos/codeOfAssembly
git submodule add https://github.com/edidada/cs61c-fa26-proj2.git repos/cs61c-fa26-proj2
git submodule add https://github.com/edidada/linuxnasm.git repos/linuxnasm
git submodule add https://github.com/edidada/mybootloader.git repos/mybootloader
git submodule add https://github.com/edidada/npu-hotspot-asm.git repos/npu-hotspot-asm
git submodule add https://github.com/edidada/test_asm_sasm.git repos/test_asm_sasm
git submodule add https://github.com/edidada/test_asm_seabios.git repos/test_asm_seabios
git submodule add https://github.com/edidada/test_asm_xirasm.git repos/test_asm_xirasm
git submodule add https://gitee.com/edidada/test_nasm.git repos/test_nasm
git submodule add https://gitee.com/edidada/test_sasm.git repos/test_sasm
git submodule add https://github.com/edidada/test_xirasm_calc.git repos/test_xirasm_calc
git submodule add https://github.com/edidada/testasm.git repos/testasm
git submodule add https://github.com/edidada/x86_assembly.git repos/x86_assembly
```

克隆带子模块的仓库：

```bash
git clone --recurse-submodules <本仓库URL>
# 已克隆的补拉
git submodule update --init --recursive
```

> 提醒：`git submodule add` 会**真实克隆**仓库并把 gitlink 写入索引，是一次会改变仓库状态且需要网络的操作。上表与命令已按 HTTP 协议路径整理好，是否实际执行由你决定；本文件只做文档记录，未执行任何 `submodule add`。

---

## 5. 建议的学习顺序（结合这些仓库）

1. **入门 16 位实模式**：`Assembly-Language` → `assembly3`（笔记）→ `Assembly2` / `AssemblyLab`（动手）→ `asm-study`
2. **过渡到 32 位保护模式 / 启动**：`x86_assembly` + `codeOfAssembly`（李忠）→ `mybootloader` → `test_asm_seabios`
3. **Windows 系 MASM**：`asmbook` → `Intel-Assembly-Language-Programming-Exercises` → `Assembly-Language-for-x86-processors---Kip-Irvine-solutions-for-parts-4-16-`
4. **Linux 系 NASM / GAS**：`linuxnasm` / `testasm` → `assembly-lang` → `asm_code` → `test_nasm` → `asm`
5. **64 位与性能优化**：`test_asm_sasm` / `test_sasm` → `asm-data-engine` → `npu-hotspot-asm` → `asm-lessons`
6. **其他 ISA 视野**：`cs61c-fa26-proj2`（RISC-V 课程）→ `Apollo-11`（非 x86 的历史 ISA）

概念部分见 [../docs/README.md](../docs/README.md)。
