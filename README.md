# asm_lang · 汇编 / 指令集知识库

本仓库是一个**文档型元仓库**：不存放汇编代码，只做两件事——

1. 说明 `D:\develops\git\github\asm\` 下 **28 个同级 Git 仓库**分别是干什么的，并整理出可供 `git submodule add` 使用的 **HTTP(HTTPS) 协议仓库路径**；
2. 用一组相互链接的文档，把 **ISA、x86、x86-64、Intel、AMD、ARM、RISC-V、CISC、RISC** 等概念拆开、讲清、串成体系。

---

## 目录结构

```text
asm_lang/
├── README.md                  ← 本文件：全仓库入口与文档地图
├── repos/
│   └── README.md              同级仓库总览 + HTTPS submodule 路径 + .gitmodules 示例
└── docs/
    ├── README.md              概念体系总纲与阅读顺序  ★ 从这里开始
    ├── 01-isa.md              ISA 指令集架构
    ├── 02-cisc.md             复杂指令集 CISC
    ├── 03-risc.md             精简指令集 RISC
    ├── 04-cisc-vs-risc.md     CISC vs RISC：争论、融合与结论
    ├── 05-x86.md              x86 / IA-32
    ├── 06-x86-64.md           x86-64 / AMD64 / Intel 64
    ├── 07-intel.md            Intel（公司 / 微架构 / 扩展）
    ├── 08-amd.md              AMD（公司 / Zen / AMD64）
    ├── 09-arm.md              ARM（架构 / 授权模式 / AArch64）
    ├── 10-riscv.md            RISC-V（开放标准 / 模块化）
    ├── 11-landscape.md        横向对比：技术 / 商业 / 生态
    └── 12-glossary.md         术语表、缩写速查、常见混淆
```

---

## 快速导航

| 我想… | 去这里 |
| --- | --- |
| 系统学一遍概念 | [docs/README.md](docs/README.md)（含知识地图与阅读顺序） |
| 查某个名词/缩写 | [docs/12-glossary.md](docs/12-glossary.md) |
| 搞清 x86 与 x86-64 的关系 | [docs/05-x86.md](docs/05-x86.md) → [docs/06-x86-64.md](docs/06-x86-64.md) |
| 搞清 Intel / AMD 谁是谁 | [docs/07-intel.md](docs/07-intel.md) / [docs/08-amd.md](docs/08-amd.md) |
| 搞清 ARM 与 RISC-V 的区别 | [docs/09-arm.md](docs/09-arm.md) / [docs/10-riscv.md](docs/10-riscv.md) → [docs/11-landscape.md](docs/11-landscape.md) |
| 了解同级仓库用途 | [repos/README.md](repos/README.md) |
| 拿 HTTP 协议的 submodule URL | [repos/README.md](repos/README.md) 第 3、4 节 |

### 最短阅读路径

```text
docs/README.md          （总纲，2 分钟）
  → 01-isa.md           （ISA 是什么）
  → 04-cisc-vs-risc.md  （两大流派与今天的结论）
  → 06-x86-64.md        （你现在用的机器）
  → 09-arm.md / 10-riscv.md （另外两条路）
  → 11-landscape.md     （一张表收口）
```

---

## 关于 git submodule

[repos/README.md](repos/README.md) 第 3、4 节给出了：

- 28 个仓库的 **HTTPS URL 完整清单**（由各仓库 `git remote -v` 的 SSH 地址按协议转换推导）
- 一份可直接复制的 **`.gitmodules` 示例**
- 28 条可直接执行的 **`git submodule add https://...` 命令**
- SSH 别名、Gitee 双 remote、嵌套子模块（`test_asm_seabios` → SeaBIOS）等注意事项

> 这些是**文档记录**，未实际执行 `git submodule add`。执行会真实克隆 28 个仓库并写入 gitlink，属于会改变仓库状态且需要网络的操作，是否执行请你决定。

---

## 数据来源与维护

| 项 | 说明 |
| --- | --- |
| 扫描时间 | 2026-11-10 |
| 扫描范围 | `D:\develops\git\github\asm\` 下 29 个目录，全部为独立 Git 仓库；本仓库之外共 28 个 |
| 用途判断依据 | 各仓库 `README*`、顶层目录结构、最近一次提交信息 |
| URL 依据 | 各仓库 `git remote -v`；SSH → HTTPS 转换规则见 [repos/README.md](repos/README.md) 第 3 节 |
| 待确认项 | `asm` 的 remote 用了自定义 SSH 别名 `wdidada126_github.com`，其 HTTPS 路径为推断值，使用前请确认 |

后续若新增/删除同级仓库，或 remote 变更，请同步更新 [repos/README.md](repos/README.md) 的三处：分类介绍表、URL 清单、`.gitmodules` 示例与命令块。

---

## 概念体系一句话

> **ISA 是契约，微架构是实现，ABI 是约定，生态是护城河；CISC/RISC 说的是编码风格，封闭/授权/开放说的是商业模式。**

详见 [docs/11-landscape.md](docs/11-landscape.md)。
