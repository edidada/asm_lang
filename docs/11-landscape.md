# 11 · 横向对比：技术、商业、生态三条轴

> 把前面所有概念放到一张图上。结论先行：**x86-64、AArch64、RV64GC 的差别，只在「技术轴」上是 CISC/RISC 之别；真正拉开差距的是「商业轴」的授权模式和「生态轴」的积累。**

---

## 1. 三条轴

```text
                技术轴（ISA 设计）        商业轴（谁能做、怎么赚钱）      生态轴（软件/工具/市场）
x86-64    ──  CISC、变长、兼容包袱重  ──  封闭 + 双厂商交叉授权      ──  PC/服务器最成熟
AArch64   ──  RISC、定长、规整        ──  IP 核 / 架构授权收版税    ──  移动/嵌入式最成熟
RV64GC    ──  RISC、模块化开放标准    ──  免授权费，人人可实现      ──  成长最快，仍在补齐
```

---

## 2. 技术轴：三套 ISA 逐项对照

| 维度 | **x86-64**（AMD64 / Intel 64） | **AArch64**（ARMv8/9-A） | **RV64GC**（RISC-V） |
| --- | --- | --- | --- |
| 流派 | CISC（外） | RISC | RISC |
| 指令长度 | 变长 1–15 字节 | 固定 4 字节 | 固定 4 字节 + `C` 扩展 2 字节 |
| 编码格式 | 前缀 + opcode + ModR/M + SIB + 位移/立即数 | 规整的几类格式 | 仅 R/I/S/B/U/J 六类 |
| 通用寄存器 | 16 × 64 位（RAX…R15） | 31 × 64 位（X0–X30）+ 独立 SP + XZR | 32 × 64 位（x0–x31，x0 恒 0） |
| 访存 | 运算指令可直接带内存操作数 | Load/Store | Load/Store |
| 零寄存器 | 无 | XZR / WZR | x0 |
| 条件机制 | FLAGS 标志 + 条件跳转 | NZCV 条件标志 + `csel` + 条件分支 | 无条件码，`beq/bne/blt` 比较+分支合一 |
| PC | RIP（可用 RIP 相对寻址） | 独立 PC，不可作 GPR | 独立 PC，`auipc`/`jalr` 实现 PC 相对 |
| 特权级 | Ring 0–3（+ VMX root/non-root） | EL0 / EL1 / EL2 / EL3 | U / S / M（+ H 扩展） |
| 系统调用 | `syscall` / `sysret` | `svc` / `hvc` / `smc` | `ecall` / `mret` / `sret` |
| 向量 / SIMD | MMX → SSE → AVX/AVX2 → AVX-512、AMX | VFP → NEON → SVE/SVE2、SME | `V` 向量扩展（可伸缩） |
| 字节序 | 小端 | 通常小端（架构可配置） | 规范以小端为主 |
| 地址 | 48 位 / LA57 57 位规范地址 | 依实现（常见 48/52 位） | Sv39 / Sv48 / Sv57 |
| 汇编语法 | Intel 语法 / AT&T 语法 | A64 语法（`ldr x0, [x1]`） | RISC-V 语法（`ld a0, 0(sp)`） |
| 主要 ABI | System V AMD64 / Microsoft x64 | AAPCS64（LP64） | RV64 LP64 ABI + Profile |
| 代码密度 | 高（变长天然紧凑） | 中（4 字节定长） | 中（靠 `C` 扩展补到接近 x86） |
| 兼容包袱 | 极重（1978 年至今） | 中等（AArch64 借机砍掉旧特性） | 几乎为零（无历史负担） |

### 读这张表要注意

- 表中差异**只影响编译器、汇编程序员、CPU 前端译码器**；应用开发者通常感受不到。
- 「寄存器多」「定长」「load/store」这些确实让 RISC 前端更省晶体管，但如 [04](04-cisc-vs-risc.md) 所说，现代性能差距主要来自微架构、制程与内存系统。
- x86-64 的**变长编码 + 层层前缀（REX / VEX / EVEX / REX2）**是兼容税最直观的体现；RISC-V 的六格式编码是最简洁的一端。

---

## 3. 商业轴：授权模式才是根本分野

| | **x86-64** | **ARM / AArch64** | **RISC-V** |
| --- | --- | --- | --- |
| ISA 是否可自由使用 | 否 | 否（需授权/版税） | **是（免授权费）** |
| 主要持有者 | Intel、AMD（长期交叉授权） | ARM Holdings | RISC-V International（中立标准组织） |
| 谁能造兼容芯片 | 极少数通过授权/合资获得资格的厂商 | 拿到 IP 核授权或架构授权的客户 | 任何组织/个人 |
| 主流商业模式 | 自己设计 + 自己（或代工）造 + 卖芯片 | 卖 IP 核 / 架构许可，按芯片收版税 | 卖自家芯片、IP、工具与服务；规范本身不收费 |
| 实现是否必须开源 | 否 | 否 | **否**（可开源也可闭源，见 [10](10-riscv.md)） |
| 兼容性由谁保证 | 事实上的双厂商 + 海量软件回归 | 单一组织发放授权与认证 | Profile + 一致性测试 |
| 定制指令 | 由 Intel/AMD 定义，其他人跟随 | 一般不允许 | 明确预留自定义 opcode 空间 |
| 供应链特点 | 高度集中 | IP 集中、制造分散 | 完全开放、可自建 |

> 这一列解释了产业现象：为什么手机芯片厂商众多（ARM 授权），为什么 x86 服务器 CPU 只有少数几家，为什么 RISC-V 在 IoT / 专用加速器 / 教学领域铺得最快。

---

## 4. 生态轴：软件栈在哪边

| 层面 | x86-64 | AArch64 | RV64GC |
| --- | --- | --- | --- |
| 桌面 OS / 应用 | 最完整（Windows、Linux、macOS 历史版本） | 成熟中（macOS、Windows on ARM、Linux） | 桌面生态早期 |
| 服务器 / 云 | 绝对主流 | 已成规模（多家云厂商自研 CPU） | 起步，主要在原型与特定负载 |
| 移动 / 嵌入式 | 少量 | **绝对主导**（Cortex-A / Cortex-M） | 增长快（MCU、IoT） |
| 编译器 / 调试 | GCC/Clang/MSVC/ICC，最成熟 | GCC/Clang/armclang，成熟 | GCC/LLVM 上游完整支持，持续完善 |
| 二进制分发 | 最丰富 | 丰富 | 需按 Profile 重新构建 |
| 高性能库 / 驱动 / 闭源软件 | 最全 | 较全 | 仍在补齐 |

**生态是 ISA 最难迁移的部分**：ISA 可以几年设计出来，工具链、驱动、固件、闭源应用和海量已编译二进制却要十几年积累。这也解释了 x86 为何能靠兼容性存活 40 多年。

---

## 5. 常见选型视角

| 目标 | 更合适的选择 | 原因 |
| --- | --- | --- |
| 学汇编、理解底层 | x86-64（资料最多）或 RISC-V（最简洁） | 同级 28 个仓库几乎都是 x86 系；RISC-V 规范最短最干净 |
| 写 PC / 服务器软件 | x86-64 | 二进制生态与工具链最完整 |
| 做电池供电 / 嵌入式产品 | AArch64 或 Cortex-M | 低功耗微架构与 IP 生态成熟 |
| 自研芯片 / 定制加速器 / 供应链自主 | RISC-V | 免授权费、可裁剪、可加自定义指令 |
| 追求单核峰值性能 | 看具体微架构与制程，不看 ISA 流派 | 见 [04](04-cisc-vs-risc.md) |

---

## 6. 与同级仓库的对应

| ISA / 主题 | 本仓库群里的对应仓库 |
| --- | --- |
| 16 位 8086 / 实模式（x86 起点） | `Assembly-Language`、`assembly3`、`Assembly2`、`AssemblyLab`、`asm-study` |
| 实模式 → 保护模式（x86 进阶） | `x86_assembly`、`codeOfAssembly` |
| Windows / MASM / Irvine 教材 | `asmbook`、`Intel-Assembly-Language-Programming-Exercises`、`Assembly-Language-for-x86-processors---Kip-Irvine-solutions-for-parts-4-16-` |
| Linux / NASM / GAS | `testasm`、`linuxnasm`、`assembly-lang`、`test_nasm`、`asm_code`、`asm` |
| Win64 / System V AMD64 ABI | `test_asm_sasm`、`test_sasm`、`test_xirasm_calc`、`asm-data-engine` |
| BIOS / UEFI / 启动 | `mybootloader`、`test_asm_seabios` |
| SIMD / 性能工程 | `asm-data-engine`、`npu-hotspot-asm`、`asm-lessons` |
| 其他 ISA | `cs61c-fa26-proj2`（RISC-V 课程）、`Apollo-11`（AGC，非 x86） |

详见 [../repos/README.md](../repos/README.md)。

---

## 7. 一句话收束

- **ISA 是契约，微架构是实现，ABI 是约定，生态是护城河。**
- CISC / RISC 描述的是**编码风格**；封闭 / 授权 / 开放描述的是**商业模式**；x86 / ARM / RISC-V 描述的是**具体家族**。
- 三条轴彼此独立，混在一起谈「谁更好」是绝大多数误解的来源。

---

[← 10 RISC-V](10-riscv.md) · [↑ 返回总纲](README.md) · [→ 12 术语表](12-glossary.md)
