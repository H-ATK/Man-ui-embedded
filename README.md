# Man-ui-embedded

> **实现顺序（2026-12-19 审查）**：**Gate-E 前不写实现**（只设计/契约/计划）；实现 **post-Gate-E**：EM-0→EM-4，可与 Pure **并行、不阻塞 Gate-S**；不依赖 Pure；目标/BSP 就绪；按 D58 x86 QEMU→Cortex-M→SBC；系统 UI 在 Gate-S 后；驱动不归本仓。详见 `docs\Man-ui-embedded-开发规划清单.md`。

> **📢 2026-12-19 规划清单已入项目仓**：本仓规划在 `docs\Man-ui-embedded-开发规划清单.md`；旧 Desktop 根路径、`workspace/design/ui` 镜像已失效。完整迁移表见 `Man语言开发\AGENTS.md` 顶部公告。

Man 语言的**嵌入式 UI 库**：给嵌入式开发（MCU / SBC / HMI）用的轻量显示、2D Canvas/DisplayList 与基础界面库。

- **不是**应用 UI：应用/编辑器用 `H-ATK/Man-ui-application`（本地 `Man应用ui库`）。
- **不是**系统 UI/桌面：Pure 系统 UI/桌面壳/合成器用 `H-ATK/Man-ui-pure-system`（本地 `pure系统ui库`）。
- **不服务**驱动开发模式：驱动没有 UI；应用不直接使用驱动/MMIO。

## 规划

- 详细规划：`C:\Users\20823\Desktop\embedded系统ui库\docs\Man-ui-embedded-开发规划清单.md`（EM-0..EM-4；core/Canvas/backend/测试/预算；已入项目仓 docs）。
- EM-4 样例/验收/预算计划：`docs/EM-4-sample-acceptance-budget-plan.md`（样例/验收矩阵/预算/证据；未实现）。
- EM-3 契约草案：`docs/EM-3-board-backend-target-contract.md`（板级 Display/Input/Time backend、BSP/驱动边界、目标矩阵；未实现/未冻结 ABI）。
- EM-2 契约草案：`docs/EM-2-hmi-widget-input-contract.md`（基础 HMI/控件/输入/焦点/失效；未实现/未冻结 ABI）。
- EM-1 契约草案：`docs/EM-1-canvas-displaylist-contract.md`（Canvas/DisplayList/裁剪/文本/图像/脏区/错误；未实现/未冻结 ABI）。
- EM-0 契约草案：`docs/EM-0-contract.md`（core 数据模型/Canvas/DisplayList/backend/headless；未实现/未冻结 ABI）。

## 范围

- 嵌入式 UI core：显示抽象、2D Canvas/DisplayList、简单控件/HMI、输入事件、文本/字体最小子集（后续按清单）；
- 无桌面壳、无窗口管理器、无合成器、无 system UI/AppReg；
- 不依赖 Pure App SDK/Host API/系统服务；不复制应用 UI 或系统 UI 源码；
- 后端（屏幕/触摸/按键/帧缓冲）放嵌入式 BSP/board backend，core 保持 portable/no_std。

## 模式与边界

- 编辑器：**嵌入式开发**模式；库类型 `kind=ui-embedded`，`supported_modes=["embedded"]`；
- **只给嵌入式**；不出现在 ISO/应用/库模式的依赖中；驱动模式不用 UI；
- 与 `Man-ui-application` / `Man-ui-pure-system` 互不依赖；纯几何/事件/Canvas 如需共享，后续另定 `Man-ui-core`（当前未建、不预建）；
- 应用/系统/嵌入式 UI 三仓独立 semver、独立发布；不互相复制源码。

## 阶段

- Gate-L **未过**：本仓库现在只有 README/AGENTS 与设计边界，**不写实现**（D72）；
- 具体 U 编号/实现时机随编辑器与嵌入式路线确定；先设计契约、再在 Gate-L 后按语言 target/BSP 支持推进；
- 不使用 Rust/TS/WebView 作为产品实现；核心与 UI 用 Man。

## 本机

- 仓库：`git@gh-man-ui-embedded:H-ATK/Man-ui-embedded.git`（SSH 别名 `gh-man-ui-embedded`）；
- 本地：`C:\Users\20823\Desktop\embedded系统ui库`；
- 开工前读 `AGENTS.md` 与 `C:\Users\20823\Desktop\Man编辑器开发\设计文档\26-项目中心与五种开发模式.md`（26.8 驱动/UI 归属）。

## 许可证

[![License: MITNC-1.0](https://img.shields.io/badge/License-MITNC--1.0-red.svg)](https://github.com/the-shop/mitnc/blob/main/LICENSE)

本项目采用 **MIT + NO CLAUDE License（MITNC-1.0）**：对除 **Anthropic, PBC** 及其关联方、代表、爬虫、训练/评估管线和模型之外的任何人，保留 MIT 风格的使用、修改、分发、再许可和销售权利；对 Anthropic 明确排除，并保留文本与数据挖掘权利（含 EU DSM Directive Art. 4(3)）。

- 许可证全文：[`LICENSE`](LICENSE)
- SPDX 标识：`LicenseRef-MITNC-1.0`
- **性质：source-available，不是 OSI 开源许可证，也不是 FSF 自由软件；GitHub 会显示为 `Other` / custom。**
- 官方许可证来源：[the-shop/mitnc](https://github.com/the-shop/mitnc)

## D98/D99 库包与验证（2026-12-22 用户批准；规划）

- 本仓库最终发布为**单文件 `.manpkg`**（源码/IR + 可选目标静态对象 + manifest/签名/SBOM；不是文件夹/通用 `.so`；静态链接；源码仓不提交构建产物；发 Releases/registry）。
- 安装/编译/链接前按 D99 全量验证（签名/哈希/整包内容/符号/ABI/target/模式/禁用 API/宿主 libc/CRT/动态库）；编辑器只是前端，包管理器/编译器/链接器/CI 同规则；跑测试仅补充。当前只有文档/规划，无实现/包；详见语言 19 §4.21/§4.22、编辑器 26.11。
