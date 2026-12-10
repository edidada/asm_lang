# 07 · Intel：x86 的开创者与微架构推动者

> 一句话：**Intel 是「公司 + 微架构厂商」，不是指令集名字。它定义了 x86，并长期主导其指令集扩展；但 64 位扩展（AMD64）是 AMD 定义的。**

---

## 1. 三个身份别混

| 身份 | 说明 |
| --- | --- |
| ISA 的定义者 | 8086 → IA-32 → 与 AMD 共同演进 x86-64；维护 Intel SDM（软件开发手册） |
| 微架构设计者 | Core、Sunny Cove、Golden Cove、Redwood Cove 等内核设计 |
| 芯片制造者 | IDM（自有晶圆厂）；同时对外开放代工（Intel Foundry） |

另外，「**Intel 语法**」是汇编语法（[05-x86.md](05-x86.md) 第 5 节），与「Intel 公司」是两回事。

---

## 2. 公司简史

| 年份 | 事件 |
| --- | --- |
| 1968 | Robert Noyce、Gordon Moore 创立 Intel（「摩尔定律」出自 Moore 1965 年的观察） |
| 1971 | **4004**：世界首款商用单芯片微处理器（4 位） |
| 1972/1974 | 8008 / 8080（8 位） |
| 1978 | **8086**：x86 起点 |
| 1981 | 8088 被 IBM PC 采用，x86 成为 PC 事实标准 |
| 1985–1993 | 80386（32 位）、80486、Pentium，奠定 PC 时代 |
| 1990s | 靠 x86 成为全球最大半导体公司；同时启动 IA-64 计划 |
| 2000s | Pentium 4（NetBurst）受挫，2006 年靠 Core 微架构翻身 |
| 2010s | PC 市场见顶，转向数据中心；错过移动市场（ARM 崛起） |
| 2020s | 制程追赶（Intel 7 / 4 / 3 / 18A）、IDM 2.0、代工业务、混合架构与 NPU |

---

## 3. 微架构演进（实现层面，不是 ISA）

| 年代 | 微架构 | 代表产品 | 关键点 |
| --- | --- | --- | --- |
| 1978–1989 | 8086 / 286 / 386 / 486 | — | 从无流水线到 5 级流水线、集成 FPU/Cache |
| 1993 | P5 | Pentium | 超标量双发射 |
| 1995–1999 | **P6** | Pentium Pro / II / III | **首次把 x86 译码成 μops**，乱序执行、寄存器重命名 → 现代 x86 内核的祖型 |
| 2000–2006 | **NetBurst** | Pentium 4 / Xeon | 超长流水线追高频，功耗失控、IPC 低，被放弃 |
| 2006 | **Core** | Core 2 Duo | 回归 P6 路线，主打能效比；「频率战」结束 |
| 2008 | Nehalem | 1st Gen Core i | 集成内存控制器、QPI、三级缓存、超线程回归 |
| 2011 | Sandy Bridge | 2nd Gen Core | 引入 **AVX**；环形总线；CPU/GPU 融合 |
| 2013–2015 | Haswell / Skylake | 4th / 6th Gen | AVX2 / FMA；成熟稳定的 14nm 长期迭代 |
| 2019–2020 | Sunny Cove / Willow Cove | Ice Lake / Tiger Lake | 10nm，更大乱序窗口 |
| 2021 | **Alder Lake** | 12th Gen Core | **混合架构**：P-core（Golden Cove 性能核）+ E-core（Gracemont 能效核）；DDR5 / PCIe 5.0 |
| 2023 | Meteor Lake | Core Ultra | 分离式 Tile 设计、首次集成 **NPU** |
| 2022–2024 | Sapphire Rapids / Emerald Rapids | 第 4/5 代 Xeon | 服务器侧 **AMX**、CXL、多 Tile 封装 |

> 注意：上述每一个都是**微架构**，跑的都是同一套 x86-64 ISA。换成 AMD Zen、换成国产 x86 CPU，软件不用重编。

---

## 4. Intel 主导的指令集扩展时间线

ISA 层面的「加法」大多由 Intel 发起，AMD 随后跟随（也有反向，见 [08](08-amd.md)）：

| 年份 | 扩展 | 内容 |
| --- | --- | --- |
| 1996 | **MMX** | 8 个 64 位 MMX 寄存器，整数 SIMD；复用 x87 寄存器，上下文切换麻烦 |
| 1999 | **SSE** | 8 个独立 128 位 XMM 寄存器，单精度浮点 SIMD |
| 2000 | **SSE2** | 双精度 + 整数 128 位 SIMD；**x86-64 强制要求** |
| 2004 | SSE3 / SSSE3 | 水平运算、shuffle 增强 |
| 2006–2007 | SSE4.1 / SSE4.2 | 点积、字符串/CRC 指令 |
| 2005–2006 | VT-x / VT-d | 硬件虚拟化（AMD 对应 AMD-V / IOMMU） |
| 2008 | **AVX** | VEX 编码，256 位 YMM，三操作数非破坏式（`vaddps ymm0, ymm1, ymm2`） |
| 2013 | **AVX2 / FMA3** | 整数 256 位 SIMD、FMA、gather |
| 2016 | **AVX-512** | EVEX 编码，512 位 ZMM、32 个向量寄存器、opmask 掩码；首发于 Xeon Phi / Skylake-X |
| 2021 起 | 消费级禁用 AVX-512 | Alder Lake 起因 E-core 不支持而屏蔽，避免大小核 ISA 不一致 |
| 2022 | **AMX** | Tile 矩阵寄存器，AI 推理加速（Sapphire Rapids） |
| 2023 | **AVX10** | 统一 256/512 位向量 ISA，解决 AVX-512 版本碎片 |
| 2023 | **APX** | REX2 编码，GPR 从 16 → **32 个**，新增三操作数、条件化 load/store 等 |
| 2023+ | FRED / LA57 / CET / TDX | 中断交付简化、57 位虚拟地址、控制流保护、机密计算 |

> 教训：SIMD 扩展一代代叠加，导致 x86-64 的编码空间非常紧张（VEX / EVEX / REX2 层层前缀），这正是「CISC 兼容税」的代价。

---

## 5. IA-64 / Itanium：一次重要的失败

| | IA-64（Itanium） | AMD64（x86-64） |
| --- | --- | --- |
| 设计思路 | EPIC / VLIW，编译器显式打包并行指令 | 在 x86 上做兼容扩展 |
| 兼容 x86 | 不兼容，靠软件模拟，性能差 | 硬件原生兼容 32/16 位 |
| 编译器要求 | 极高（静态调度），实际编译器难做好 | 沿用成熟 x86 编译器 |
| 结果 | 仅停留在高端服务器，2021 年终止 | 成为 PC/服务器事实标准 |

这是理解「**生态 > 架构洁癖**」最经典的案例，也解释了为什么 64 位标准由 AMD 命名。

---

## 6. 与 AMD 的关系

- 双方有长期的 **x86 专利交叉授权协议**：AMD 因此可以合法生产 x86 兼容 CPU，Intel 也能使用 AMD64。
- 竞争发生在**微架构、制程、功耗、价格**层面，不在 ISA 层面（ISA 是共用的）。
- 曾爆发多年反垄断诉讼，2009 年和解。
- 详见 [08 AMD](08-amd.md)。

---

## 7. 小结

| 问题 | 答案 |
| --- | --- |
| Intel 是一种指令集吗 | 不是，是公司；x86 / x86-64 才是 ISA |
| Intel 定义了 64 位 x86 吗 | 不是，AMD 定义（AMD64），Intel 采纳并改名 Intel 64 |
| Intel 的主要贡献 | 开创 x86、P6 μops 路线、SSE/AVX/AVX-512/AMX 等扩展、长期制程与制造 |
| Intel 与 AMD 的软件为什么能互跑 | 实现同一套 x86-64 ISA + 交叉授权 |

---

[← 06 x86-64](06-x86-64.md) · [↑ 返回总纲](README.md) · [→ 08 AMD](08-amd.md)
