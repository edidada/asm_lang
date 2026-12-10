# 09 · ARM：不卖芯片的 RISC 架构

> 一句话：**ARM 既是公司名也是 ISA 名；它靠授权 IP 核与架构许可赚钱，自己不造芯片，却几乎装进了每一部手机。**

---

## 1. 名字与身份

| 名称 | 含义 |
| --- | --- |
| ARM（原义） | **A**corn **R**ISC **M**achine，1980 年代 Acorn 公司自研处理器 |
| ARM（后义） | **A**dvanced **R**ISC **M**achines，1990 年成立的公司名（ARM Holdings） |
| ARM 架构 / ARM ISA | 指令集规范（ARMv7、ARMv8-A、ARMv9-A…） |
| ARM 公司 | 设计并授权 IP 核与架构许可，**不生产、不销售芯片** |
| AArch32 / AArch64 | 32 位 / 64 位两套架构状态（architecture state） |
| A32 / T32 / A64 | 三套指令集：A32（32 位 ARM 指令）、T32（Thumb/Thumb-2，16+32 位）、A64（AArch64 的 32 位定长指令） |

> 「ARM 处理器」通常指**实现 ARM ISA 的芯片**，但芯片可能是苹果、高通、三星、联发科等公司自己设计的。

---

## 2. 简史

| 年份 | 事件 |
| --- | --- |
| 1983–1985 | 英国 Acorn 为替代 6502 自研 RISC 处理器，**1985 年 ARM1 流片**；ARM2 用于 Acorn Archimedes |
| 1990 | Acorn、Apple、VLSI Technology 合资成立 **Advanced RISC Machines**；Apple Newton 采用 ARM610 |
| 1990s | 确立 IP 授权模式；ARM7TDMI 成为经典嵌入式核（诺基亚手机等） |
| 2000s | ARMv7 / Cortex 系列：A（应用）、R（实时）、M（微控制器）三分；智能手机爆发 |
| 2011–2013 | **ARMv8-A** 发布，引入 **AArch64** 64 位；Apple A7 成为首款 64 位手机 SoC |
| 2016 | 软银收购 ARM Holdings |
| 2020 | Apple 发布 **M1**，Mac 从 x86 转向自研 ARM 架构芯片 |
| 2021 | **ARMv9-A** 发布（SVE2、安全与机密计算增强） |
| 2023 | ARM 在纳斯达克重新上市 |

---

## 3. 商业模式：为什么它特别

ARM 不卖芯片，卖的是「设计」：

| 授权方式 | 客户拿到什么 | 客户能做什么 | 例子 |
| --- | --- | --- | --- |
| **IP 核授权** | 现成的 CPU/GPU 设计（RTL），如 Cortex-A78、Cortex-M4、Mali | 把它集成进自己的 SoC | 绝大多数手机/MCU 厂商 |
| **架构授权** | ARM ISA 的许可 | **自行设计**兼容该 ISA 的微架构 | Apple（A/M 系列）、高通、三星等 |
| 其他 | 工具、物理 IP、软件生态 | — | — |

后果：

- 同一 ISA 下有**极其多样**的实现（从几毛钱的 Cortex-M0 到 100+ 核的服务器 CPU）
- 授权费/版税按芯片计，商业模式与 Intel/AMD 的「自己设计自己造自己卖」完全不同
- **ISA 规范可公开查阅 ≠ 免费使用**：使用 ARM ISA 或 IP 核需要商业授权（与 [10 RISC-V](10-riscv.md) 的关键差别）

---

## 4. 三条产品线（Profile）

| Profile | 定位 | 特征 | 典型场景 |
| --- | --- | --- | --- |
| **Cortex-A**（Application） | 应用处理器 | 带 MMU、可跑完整 OS、高性能、NEON/SIMD | 手机、平板、智能电视、服务器、PC |
| **Cortex-R**（Real-time） | 实时控制 | 低延迟、确定性、紧耦合内存 | 汽车制动、硬盘/SSD 控制器、基带 |
| **Cortex-M**（Microcontroller） | 微控制器 | 主要跑 Thumb/Thumb-2、无 MMU（可选 MPU）、NVIC 中断、极低功耗 | IoT、传感器、家电、工业控制 |
| **Neoverse**（基础设施） | 服务器/云/网络 | 高核数、多通道内存、虚拟化 | AWS Graviton、Ampere Altra、鲲鹏等服务器 CPU |

---

## 5. 版本演进

```text
ARMv1–v3 (1985–1990s)    早期 26 位地址，ARM1/2/3/6/7
ARMv4 / v4T (1990s)      引入 Thumb 16 位指令；ARM7TDMI
ARMv5TE                 增强 DSP 指令、Jazelle（Java 字节码加速，后废弃）
ARMv6 / v6KZ            SIMD、TrustZone 安全扩展起点；ARM11
ARMv7-A/R/M (2000s)     三 Profile 分立；Thumb-2（16/32 混合）、NEON、VFPv3
ARMv8-A (2011)          ★ AArch64 / A64 64 位；EL0–EL3 异常级别；AArch32 兼容
ARMv8.1–8.x             VHE、PAN、SVE、FP16、PAC（指针认证）、BTI、MTE、SVE2 等
ARMv9-A (2021)          SVE2、机密计算架构 CCA（Realm）、SME 矩阵扩展
```

---

## 6. 技术特征

### AArch32（32 位状态）

| 特征 | 说明 |
| --- | --- |
| 16 个 32 位 GPR | R0–R12 通用；**R13=SP、R14=LR、R15=PC**（PC 可当通用寄存器用，是老 ARM 的标志） |
| 定长 4 字节指令 | T32/Thumb-2 为 2 或 4 字节混合，提升代码密度 |
| Load/Store 架构 | 只有 `ldr/str` 及多寄存器 `ldm/stm` 访存 |
| **条件执行** | 几乎每条指令可带条件后缀（`ADDEQ`、`BNE`），配合 4 位条件码减少分支 |
| 桶形移位器 | 第二操作数可免费移位：`ADD R0, R1, R2, LSL #2` |
| CPSR / SPSR | 当前/保存程序状态寄存器（N/Z/C/V 标志、中断屏蔽、模式位） |

### AArch64（64 位状态）

| 变化 | 内容 |
| --- | --- |
| 31 个 64 位 GPR | **X0–X30**，低 32 位用 W0–W30；不再有「PC 是 R15」 |
| 独立 SP、独立零寄存器 | SP 单独；`XZR/WZR` 读为 0、写被丢弃 |
| X29 = 帧指针，X30 = LR | 约定更规整 |
| 固定 4 字节指令 | 不再有 Thumb；译码极简 |
| 条件执行大幅削减 | 只保留条件选择（`csel`）、条件比较、条件分支；去掉了「每条指令带条件码」 |
| 更多寄存器 + 更好的立即数 | `movz/movk` 合成大常数、literal load、PC 相对寻址 |
| 32 个 128 位向量寄存器 | V0–V31（NEON / 浮点共用） |
| 异常级别 | **EL0**（用户）/ **EL1**（内核）/ **EL2**（Hypervisor）/ **EL3**（Secure Monitor） |

---

## 7. 主要扩展

| 扩展 | 作用 |
| --- | --- |
| **VFP** | 浮点（早期独立，AArch64 已整合） |
| **NEON** | 128 位 SIMD，多媒体/信号处理 |
| **SVE / SVE2** | **可伸缩向量**：向量长度 128–2048 位由实现决定，同一份二进制可在不同向量宽度的 CPU 上跑（VLA 编程模型） |
| **SME** | 可伸缩矩阵扩展（ARMv9），面向矩阵运算 |
| **TrustZone** | 安全世界 / 普通世界隔离，TEE 基础 |
| 虚拟化扩展 | EL2 + 二阶段页表 |
| **PAC / BTI / MTE** | 指针认证、分支目标识别、内存标记，缓解内存安全攻击 |
| big.LITTLE / DynamIQ | 大小核调度（**系统/微架构层面**，不是 ISA 指令） |

---

## 8. ABI 与软件

- **AAPCS**（AArch32）/ **AAPCS64**（AArch64）：ARM 过程调用标准
- AArch64 参数：X0–X7；返回 X0；X19–X28 被调者保存；X29 帧指针、X30 LR；SP 需 16 字节对齐
- 数据模型：LP64（Linux/Android AArch64）
- 汇编语法与 x86 的 Intel/AT&T 都不同：`ldr x0, [x1, #8]`、`add x0, x1, x2`
- 工具链：GCC / Clang / LLVM、GNU as、ARM Compiler（armclang）、Keil、QEMU

### 生态现状

| 领域 | 情况 |
| --- | --- |
| 移动 / 嵌入式 | 绝对主导（手机 SoC、Cortex-M 微控制器出货量极大） |
| PC / 笔记本 | Apple M 系列、Windows on ARM、高通骁龙 X 系列 |
| 服务器 / 云 | AWS Graviton、Ampere、鲲鹏、富士通 A64FX（超算，SVE） |
| 汽车 / IoT / 工业 | Cortex-R / Cortex-M 广泛覆盖 |

---

## 9. 常见误解

| 误解 | 更正 |
| --- | --- |
| 「ARM 是开源免费的」 | 规范可查，但 ISA/IP 核需商业授权；免费开放的是 RISC-V |
| 「ARM 一定比 x86 省电」 | 源于长期面向电池设备的微架构积累与商业定位，不是 RISC 的天生属性（见 [04](04-cisc-vs-risc.md)） |
| 「AArch64 就是 ARMv8」 | AArch64 是架构状态；ARMv8-A 是包含它的 ISA 版本，还含 AArch32 兼容态 |
| 「ARM 公司生产芯片」 | 不生产，只授权；芯片由被授权方制造 |

---

## 10. 小结

| 关键词 | 内容 |
| --- | --- |
| 身份 | 公司 + ISA 名 + IP 核供应商，不卖芯片 |
| 流派 | RISC（load/store、定长、多寄存器） |
| 关键转折 | ARMv8-A 引入 AArch64，从 32 位走向 64 位 |
| 商业护城河 | IP 核授权 + 架构授权 + 庞大软件生态 |
| 与 x86 的根本差别 | 不在 CISC/RISC，而在**授权模式与生态组织方式** |

---

[← 08 AMD](08-amd.md) · [↑ 返回总纲](README.md) · [→ 10 RISC-V](10-riscv.md)
