# AGENTS.md — Man-ui-embedded（嵌入式 UI 库）

> ⏸️ **2026-12-23 16:50 HOLD（用户）：先整理所有计划清单与给 AI 的文档，各 AI 先只读核对清单；清单未改完，先不要开始干活。** 本仓本轮只读核对，不实现/不提交/不抢锁；等 Man 主仓 `HOLD.md`/`规划清单/Man计划总览-2026-12-23.md` 与 Lead 通知；服务器线已删（D108）、聚焦嵌入式+独立生态（D109）、Xtensa Tier3 规划；Gate-L NOT PASSED、1.0 未完成、无发布、P0 不 waiver、L2。


> 许可证：**MITNC-1.0（MIT + NO CLAUDE，SPDX `LicenseRef-MITNC-1.0`）**，见根目录 `LICENSE`；source-available，非 OSI 开源；排除 Anthropic。
> **共享规则看 `Man语言开发/AGENTS.md`；决策看 `Man语言开发/设计文档/19`；当前状态看 `Man语言开发/HANDOFF.md`。本文件只写本仓职责/边界/专属规则，不重复全局 D 通知。**
> **D103（2026-12-22）**：1.0 完整交付 = Gate-L + 全部设计清单项；无排除项；主线先、其他后；BOMB-01 既有清单不变；硬平台边界保留。**Android 相关设计/清单已删除，不得恢复 Android target/JNI/NDK/`.so`/`cdylib`。**
> **通用纪律**：只写本仓；共享文件/提交前抢 `C:\Users\20823\Desktop\Man本地文件\ai-write.lock`；只 add 自己的文件，不 `git add -A`，不提交他人 WIP；不 force/reset/clean；只推 `main`；不打 tag/不 bump 版本；轮末只清自己启动的进程/孤儿（按 PID/命令行，不全局按名杀）；Gate 未过只写设计/契约，不写实现。

## 本仓职责
- 嵌入式 UI 库（MCU/SBC/HMI 的显示抽象、2D Canvas/DisplayList、基础控件/输入、极简文本/字体）；契约/规划阶段。
- **阶段**：**post-Gate-E** 非阻塞轨道；Gate-E 前只设计/契约，不写实现；不依赖 Pure、不阻塞 Gate-S；当前无实现/包。

## 硬规则
1. `kind=ui-embedded`，`supported_modes` 仅 embedded；供编辑器嵌入式模式消费；ISO/应用/驱动/库模式不得消费；驱动模式无 UI。
2. 不写应用/编辑器 UI、系统 UI/桌面壳/合成器、Pure App SDK/Host API、驱动/BSP/烧录算法；板级 backend 归 BSP/board backend；不复制其它 UI 仓。
3. D95 烧录 UI 只做界面/进度/错误提示（后续 post-Gate-E），不写 probe/烧录算法；D94 目标；D98/D99 `.manpkg`（静态链接固件；不是 `.so`；嵌入禁 App/系统 UI/host std/宿主 API）；当前无实现/包。
4. core 可移植/no_std；不依赖 OS/文件/线程/窗口句柄；不隐式分配/锁；事件循环由调用方驱动；只用 Man 写产品核心/UI（Rust/TS 仅一次性 prototype）。
5. 契约/规划：`docs/EM-0..EM-4`、`docs/Man-ui-embedded-开发规划清单.md`；先读；EM-0→EM-4；不预建 `Man-ui-library`/`Man-ui-core`。
6. GitHub `H-ATK/Man-ui-embedded`；只写本仓；Android 相关设计已删除。

## 开工前
- 读 `Man语言开发/AGENTS.md`、`HANDOFF.md`、本仓 README/规划；确认当前阶段与边界；只写本仓。

