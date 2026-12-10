# 12 · 术语表与常见混淆

> 全系列名词速查。按分层组织，末尾是缩写表和「最容易搞混的十组概念」。

---

## 1. 基础层

| 术语 | 含义 |
| --- | --- |
| 机器码 / 机器指令 | CPU 直接执行的二进制字节，如 `48 89 d8` |
| 汇编语言 | 机器码的人类可读助记符形式，如 `mov rax, rbx` |
| 助记符（mnemonic） | `mov`、`add`、`ldr` 这类指令名 |
| 汇编器（assembler） | NASM、GAS、MASM、armasm、llvm-as：汇编文本 → 目标文件 |
| 反汇编器 | objdump、llvm-objdump、IDA：机器码 → 汇编文本 |
| opcode | 指令中标识操作类型的编码字段 |
| 操作数（operand） | 立即数 / 寄存器 / 内存地址 |
| 寻址模式 | 操作数如何定位：立即、寄存器、寄存器间接、基址+变址、PC 相对 |
| 立即数（immediate） | 编码在指令里的常数 |
| 字长（word size） | 一次整数运算的标称位宽；注意 x86 里 `WORD` 特指 16 位（历史遗留） |
| 字节序（endianness） | 大端（高位在前）/ 小端（低位在前）；x86、RISC-V 为小端 |
| 对齐（alignment） | 数据地址需为 2/4/8/16 的倍数，未对齐可能降速或触发异常 |

---

## 2. ISA 层

| 术语 | 含义 | 详见 |
| --- | --- | --- |
| **ISA** | 指令集架构，软硬件之间的规范契约 | [01](01-isa.md) |
| **CISC** | 复杂指令集：变长、内存操作数、微码 | [02](02-cisc.md) |
| **RISC** | 精简指令集：定长、load/store、多寄存器 | [03](03-risc.md) |
| Load/Store 架构 | 只有专用 load/store 指令能访存 | [03](03-risc.md) |
| 微码（microcode） | 用内部微程序解释复杂指令的固件 | [02](02-cisc.md) |
| 硬布线控制（hardwired） | 译码逻辑直接由电路实现 | [03](03-risc.md) |
| μop / 微操作 | x86 前端把复杂指令拆成的类 RISC 内部操作 | [04](04-cisc-vs-risc.md)、[07](07-intel.md) |
| 指令集扩展 | 在基础 ISA 上追加的可选指令子集（SSE、NEON、M/V/B 扩展） | [07](07-intel.md)、[09](09-arm.md)、[10](10-riscv.md) |
| 二进制兼容 | 旧二进制无需重编译即可在新 CPU 上运行 | [05](05-x86.md) |
| 向后兼容 | 新实现保留旧 ISA 的全部行为（x86 的核心资产） | [05](05-x86.md) |
| 特权级 | x86 Ring 0–3 / ARM EL0–EL3 / RISC-V U-S-M | [01](01-isa.md)、[11](11-landscape.md) |
| 异常 / 中断 | 同步陷入（缺页、非法指令、系统调用）与异步外部事件 | [01](01-isa.md) |
| CSR | Control/Status Register，RISC-V 的控制状态寄存器 | [10](10-riscv.md) |
| Profile | 规定某类设备必须实现哪些扩展的「最低组合」（RVA23U64 等） | [10](10-riscv.md) |
| 一致性测试 | 验证某实现确实兼容 ISA 规范的测试集 | [10](10-riscv.md) |
| IP 核 | 可复用的电路设计模块（CPU 核、GPU 核），ARM 的主要商品 | [09](09-arm.md) |

---

## 3. 微架构层（**不属于 ISA**）

| 术语 | 含义 |
| --- | --- |
| 微架构（microarchitecture） | ISA 的具体实现：流水线、缓存、执行单元布局 |
| 流水线（pipeline） | 把指令执行切成多段并行重叠 |
| 超标量（superscalar） | 每拍发射多条指令 |
| 乱序执行（OoO） | 按数据依赖而非程序顺序执行，靠寄存器重命名 |
| 寄存器重命名 | 把架构寄存器映射到更多物理寄存器，消除假相关 |
| 分支预测 | 猜测跳转方向，猜错则清空流水线 |
| 推测执行 | 在结果确定前先执行（安全问题的常见来源） |
| SIMD | 单指令多数据，一条指令处理向量中的多个元素 |
| SMT / 超线程 | 一个物理核暴露多个逻辑核 |
| IPC | 每周期指令数，衡量微架构效率 |
| 缓存层次 / TLB | L1/L2/L3、页表缓存 |
| MMU | 内存管理单元，负责虚拟地址 → 物理地址与权限检查 |
| big.LITTLE / DynamIQ | ARM 大小核系统级设计（不是 ISA 指令） |
| Chiplet | 把芯片拆成多个小 die 封装互连（AMD Zen 2 起） |
| 制程 | 晶体管工艺节点（5nm、3nm、Intel 18A 等） |
| IDM / Fabless | 自有晶圆厂 / 无晶圆厂（只设计、找代工） |
| NPU / DSP / SoC | 神经网络处理器 / 数字信号处理器 / 片上系统 |

---

## 4. 软件层（ABI / 工具链 / 系统）

| 术语 | 含义 | 详见 |
| --- | --- | --- |
| **ABI** | 应用二进制接口：调用约定、数据模型、目标文件格式、系统调用号 | |
| 调用约定 | 参数放哪些寄存器、谁清栈、哪些寄存器需保存 | |
| System V AMD64 ABI | Linux/macOS/BSD 的 x86-64 调用约定 | [06](06-x86-64.md) |
| Microsoft x64 ABI | Windows x64 调用约定（32 字节 shadow space、无红区） | [06](06-x86-64.md) |
| AAPCS64 | AArch64 过程调用标准 | [09](09-arm.md) |
| 红区（red zone） | SysV ABI 中 rsp 下方可免调整栈使用的 128 字节 | |
| 影子空间（shadow space） | MS x64 ABI 中调用者预留的 32 字节 | |
| 数据模型 | LP64（Linux）、LLP64（Windows）、ILP32（32 位 / x32） | [06](06-x86-64.md) |
| PIC / PIE | 位置无关代码 / 可执行文件，x86-64 靠 RIP 相对寻址受益 | [06](06-x86-64.md) |
| 目标文件格式 | ELF（Linux）、PE/COFF（Windows）、Mach-O（macOS） | |
| 链接器 / 加载器 | ld / lld / link.exe；把目标文件组装并装入内存 | |
| 交叉编译 | 在 A 架构上生成 B 架构的机器码 | |
| 系统调用 | `syscall`（x86-64）/ `svc`（AArch64）/ `ecall`（RISC-V） | [11](11-landscape.md) |
| 规范地址（canonical） | x86-64 要求高位为符号扩展的合法虚拟地址 | [06](06-x86-64.md) |
| NX bit | 页表「不可执行」位，硬件支持 W^X | [06](06-x86-64.md) |
| BIOS / UEFI / MBR | 传统固件 / 现代固件 / 主引导记录 | 同级仓库 `mybootloader` |
| GDT / LDT / IDT | x86 的全局/局部描述符表与中断描述符表 | [05](05-x86.md) |

---

## 5. 家族与专名

| 名称 | 归类 | 一句话 | 详见 |
| --- | --- | --- | --- |
| **x86 / IA-32** | ISA（16/32 位 CISC） | 8086 起的兼容家族 | [05](05-x86.md) |
| **x86-64 / AMD64 / Intel 64 / x64** | ISA（64 位扩展） | 同一套东西的多个名字 | [06](06-x86-64.md) |
| **IA-64 / Itanium** | 另一套失败的 ISA | EPIC/VLIW，不兼容 x86 | [07](07-intel.md) |
| **REX / VEX / EVEX / REX2** | x86-64 指令前缀 | 扩展寄存器、向量宽度、编码新指令 | [06](06-x86-64.md) |
| MMX / SSE / SSE2 / AVX / AVX2 / AVX-512 / AMX / AVX10 / APX | x86 SIMD 与扩展 | Intel 主导，AMD 跟随 | [07](07-intel.md) |
| 3DNow! / XOP / FMA4 | AMD 私有扩展 | 生态不跟随，已淘汰 | [08](08-amd.md) |
| **Intel / AMD** | 公司 + 微架构厂商 | 不是 ISA 名字 | [07](07-intel.md)、[08](08-amd.md) |
| P6 / NetBurst / Core / Golden Cove | Intel 微架构 | 实现同一套 x86 | [07](07-intel.md) |
| K7 / K8 / Bulldozer / Zen | AMD 微架构 | 实现同一套 x86 | [08](08-amd.md) |
| 交叉授权 | 商业协议 | Intel 与 AMD 互授 x86 专利 | [07](07-intel.md)、[08](08-amd.md) |
| **ARM / ARMv8-A / ARMv9-A** | ISA 版本 | 公司名与架构名同名 | [09](09-arm.md) |
| AArch32 / AArch64 | 架构状态 | 32 位 / 64 位 | [09](09-arm.md) |
| A32 / T32 / Thumb-2 / A64 | 指令集 | ARM 的三套编码 | [09](09-arm.md) |
| Cortex-A / -R / -M、Neoverse | 产品线 | 应用 / 实时 / 微控制器 / 基础设施 | [09](09-arm.md) |
| EL0–EL3、TrustZone、NEON、SVE/SVE2、SME、MTE | ARM 机制/扩展 | 异常级别、安全、SIMD、向量、矩阵 | [09](09-arm.md) |
| **RISC-V** | 开放 ISA 标准 | 拼写 V=5，不是 ricv | [10](10-riscv.md) |
| RV32I / RV64I / RV32E / RV128I | RISC-V 基础集 | 32/64/16 寄存器/128 位草案 | [10](10-riscv.md) |
| M / A / F / D / Q / C / G / V / B / H / Z… | RISC-V 扩展字母 | 乘除/原子/浮点/压缩/向量/位操作/虚拟化/细分扩展 | [10](10-riscv.md) |
| RV64GC | 常见组合 | 64 位通用 Linux 基线 | [10](10-riscv.md) |
| RVA20 / RVA22 / RVA23 | Profile | 收敛碎片化的强制组合 | [10](10-riscv.md) |
| U / S / M / H | RISC-V 特权模式 | 用户/内核/机器/虚拟化 | [10](10-riscv.md) |
| EPIC / VLIW | 另一种并行范式 | 由编译器静态打包指令（Itanium） | [07](07-intel.md) |
| x32 ABI | 特殊 ABI | x86-64 指令 + 32 位指针 | [06](06-x86-64.md) |

---

## 6. 缩写速查

| 缩写 | 全称 |
| --- | --- |
| ISA | Instruction Set Architecture |
| CISC / RISC | Complex / Reduced Instruction Set Computer |
| ABI | Application Binary Interface |
| GPR | General Purpose Register |
| PC / SP / LR | Program Counter / Stack Pointer / Link Register |
| opcode | Operation Code |
| μop | Micro-operation |
| SIMD | Single Instruction, Multiple Data |
| MMU / TLB | Memory Management Unit / Translation Lookaside Buffer |
| CSR | Control and Status Register |
| SMT | Simultaneous Multithreading |
| IPC | Instructions Per Cycle |
| OoO | Out-of-Order execution |
| PIC / PIE | Position Independent Code / Executable |
| NX | No-eXecute |
| VLIW / EPIC | Very Long Instruction Word / Explicitly Parallel Instruction Computing |
| IDM | Integrated Device Manufacturer |
| SoC / NPU / DSP | System on Chip / Neural Processing Unit / Digital Signal Processor |
| AArch64 / AAPCS64 | ARM Architecture 64-bit / ARM Architecture Procedure Call Standard 64 |
| SVE / SME | Scalable Vector Extension / Scalable Matrix Extension |
| MTE / PAC / BTI | Memory Tagging Extension / Pointer Authentication Code / Branch Target Identification |
| RV / G / C / V | RISC-V / General（IMAFD+Zicsr+Zifencei）/ Compressed / Vector |
| EL0–EL3 | Exception Level 0–3 |
| LA57 | 5-Level Paging（x86-64 57 位虚拟地址） |
| REX / VEX / EVEX | x86-64 指令编码前缀 |
| AMX / APX / AVX10 | Advanced Matrix Extensions / Advanced Performance Extensions / AVX10 |
| MBR / GDT / LDT / IDT | Master Boot Record / Global-Local-Interrupt Descriptor Table |

---

## 7. 十组最容易搞混的概念

| # | 混淆 | 澄清 | 详见 |
| --- | --- | --- | --- |
| 1 | ISA = 汇编语言 | ISA 是规范；汇编语言是它的文本表示；同一 ISA 可有多种语法 | |
| 2 | ISA = 微架构 | ISA 是契约；Core / Zen / Cortex / BOOM 是实现 | |
| 3 | x86 = x86-64 | 前者通常指 16/32 位家族，后者是 64 位扩展（超集） | |
| 4 | IA-64 = x86-64 | 完全无关：Itanium 是失败的 EPIC 架构 | |
| 5 | Intel / AMD 是两种指令集 | 是两家公司，共用同一套 x86 ISA | |
| 6 | AMD64 是 AMD 专用的 | 已是全行业标准，Intel 也实现（叫 Intel 64） | |
| 7 | CISC 一定比 RISC 慢 / 费电 | 现代两者内部都译码成 μops；胜负在微架构、制程、生态 | [04](04-cisc-vs-risc.md) |
| 8 | ARM 是开源免费的 | 规范可查但需授权；免费开放的是 RISC-V | |
| 9 | RISC-V「开源」= 芯片必须开源 | 开放的是**规范**，实现可开源也可闭源 | [10](10-riscv.md) |
| 10 | 「RISC 指令少 = 功能弱」 | 少的是单条指令的复杂度，功能靠编译器组合多条简单指令 | [03](03-risc.md) |

---

[← 11 横向对比](11-landscape.md) · [↑ 返回总纲](README.md)
