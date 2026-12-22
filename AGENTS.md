# AGENTS.md — Man 嵌入式 UI 库（Man-ui-embedded）

> **D102（2026-12-22 用户计划校准：1.0 覆盖语言设计清单全部项/全部线路；主线先、其他后）**：**1.0 完整交付 = Gate-L 核心 + 全部设计清单线路/产品线**（含嵌入式、编辑器、Pure/PC、UI/驱动、服务器完整栈 GAP-27、Man-App、N/MR/CC/UX、H4 等原 1.x 规划项）；**不推 1.x、缺一项不算 1.0**；**D96 的“服务器 1.x/不进 1.0”与 D101 的“产品线不纳入 1.0”条款由 D102 覆盖**；**主线核心先、其他线路后**（不抢 P0/资源；D72 阶段不变；修复 AI 支线排在主线后）；不新增 Gate/语法，不改 D90/测试，BOMB-01 既有清单不变；仍排除宏/L10、GPU/W2/原生游戏、P5/W3、完整 U5、认证等后-BOMB/非目标；当前主线暂停 B3-R20、修复 AI 待命；详见 19 §4.25。

> **D101（2026-12-22 用户计划：1.0 完成语言设计清单全部线路；主线先、支线后）**：**1.0 = Gate-L 核心 + 语言设计清单全部主线/支线**；支线不推给 1.x；D93/D94/D97/D98/D99、待修/工具链/文档/测试/CI/打包均属 1.0；缺一项不算 1.0；**先完成主线核心，再做支线**（支线不得提前抢 P0；修复 AI 支线排在主线核心完成之后；恢复并行需用户明确）；不新增 Gate/不改 D90/语法/测试/BOMB must；**D102 校准：产品/平台线（编辑器/Pure/嵌入式/D95/服务器完整栈等）也纳入 1.0**（阶段按 D72/D96；BOMB-01 既有清单不变）；当前主线暂停 B3-R20、修复 AI 待命；详见 19 §4.24。

> **D100（2026-12-22 用户决定：Android native `.so`/JNI/NDK target 彻底取消）**：Android native target/`.so`/`--crate-type cdylib`/`#[jni]`/JNI/NDK/Bionic/Android App 打包验收全部取消；已从设计/规划/清单/当前验收/CI/TODO 移除；**不进 1.0/Gate-L/GL-11/1.x；不新开 Gate/语法；不得恢复/排期/测试/写回 Android `.so`/JNI**；历史记录仅历史；恢复需用户新决定；C ABI/WASM/RZ/VM 不变；D98 `.manpkg` 不是 `.so`；详见语言 19 §4.23。

> **D98/D99（2026-12-22 用户批准：单文件库包 `.manpkg` + 全量验证/模式强制）**：库/驱动/UI 发布 = **单文件 `.manpkg`**（源码/IR + 可选目标静态对象 + manifest/签名/SBOM；不是文件夹/通用 `.so`；静态链接进应用/编辑器/ISO/固件；源码仓不提交构建产物；发 Releases/registry）；**安装/编译/链接强制**：签名/哈希/整包内容（所有模块/依赖，不只样例/被调用函数）/预编译符号/ABI/target/模式/禁用 API/宿主 libc/CRT/动态库；编辑器只是前端，包管理器/编译器/链接器/CI 同规则；**“跑一遍库”只作补充、不是主验证**；**不是 Gate-L/Gate-E must、不新开 Gate、不改语言语法**；当前无 `.manpkg`/验证器/registry；详见语言 19 §4.21/§4.22、14 §3.7.6/§3.7.7、24 §5.7、编辑器 26.11。

> **本仓归属**：本仓 UI 库发布 = `.manpkg`（kind=ui-embedded，supported_modes 仅嵌入式）；静态链接进固件；不是 `.so`；不发宿主库；按 D99 全量验证（嵌入禁 App/系统 UI/host std/宿主 API）；当前只有契约/规划，无实现/包。

> **D97（2026-12-22 用户批准：五模式/目标能力/库使用矩阵 + 负例测试）**：模式隔离不靠自觉/目录；项目 mode 锁定 + 库 `kind`/`supported_modes`/`requires` + 目标 profile（`platform`/`modes`/能力）+ 编译器/包管理器/链接器/编辑器/CI 多层强制；嵌入不得误用应用/系统 UI/Pure App SDK/host std/宿主 OS API；目标能力不足/未知/8-16/模式不匹配 fail-closed；负例 D97-N01..N24（编辑器 26.10）；**不是新 Gate/Gate-L/Gate-E must、不新增第六模式/语法**；实现按 GL-08/GAP-16/GAP-20/GAP-22 + 五模式；当前未实现、不宣称已保证；详见语言 19 §4.20、24 §5.6、26.10/26.7.3、compat README。
>
> **本仓归属**：本仓 UI 库按 `kind=ui-embedded`、`supported_modes` 仅 embedded；不得用于 ISO/app/驱动；当前只记录。

> **D96（2026-12-22 用户批准：一套语言核心 + PC/嵌入式/服务器三平台分层）**：PC/桌面 = Pure+Man-App（Gate-S/P1–P5）；嵌入式 = post-Gate-E + BSP/驱动/UI + D94/D95；服务器 = 1.0 公共基础（GL-11c async/线程/TLS、GL-08 host std、C ABI/Cap/UserPtr 等）+ **完整 GAP-27，D102 校准纳入 1.0**（不进 Gate-L；BOMB 既有清单不变）。**不新增语法/关键字/方言；不把三平台提前到 Gate-L；不改 D72/D90/ED-53/ED-55；不新开 Gate；不把服务器/嵌入式塞进 1.0 核心**；性能/安全/简洁/易用硬约束；详见语言 19 §4.19、17 §5.4、22 GAP-27、24 §5.5。
>
> **本仓归属**：本仓为嵌入式 UI 层；D96 下嵌入式 post-Gate-E 非阻塞，D94/D95 规划；不新增语言/模式；服务器/桌面 UI 不并入；当前只记录。

> **D94（2026-12-22 用户批准：32/64 位多架构兼容，规划）**：主线核心完成后、1.0/BOMB-01 前的 1.0 兼容批次；= 可移植二进制 + **构建期 AOT 翻译官**（MIR→C / MIR→LLVM / 胖二进制）；只做 32/64 位；不默认运行时机器码翻译/VM；目标 = 板卡 profile（不只架构），解析 fail-closed、禁止静默回退；不改语言核心/语法；源码 `compat/portable-aot/`、`compat/fat-binary/`、`compat/portable-vm/`；详见语言 19 §4.17、12 §12.4.4-C、24 §5.4、14 §3.8.6。
>
> **D95（2026-12-22 用户批准：编辑器引导式嵌入式烧录助手，规划）**：probe-first（先只读识别/板卡 profile，禁止烧测试镜像猜架构）→ 容量/保护/备份 → 目标确认后自检 → 编译/擦测试区/烧录/校验；未知/容量不足 fail-closed；无硬件可编译；未知架构胖包（裸机需选板卡）；外部二进制仅高级模式、不保证；**post-Gate-E/嵌入式非阻塞轨道**，非 Gate-L/Gate-E must；编辑器只调 flash service；详见语言 19 §4.18、编辑器 26.4.3/22 ED-61/13 §8.1.1。
>
> **本仓归属**：本仓按 D95 承接嵌入式模式相关 UI（板卡/probe 选择、烧录进度/错误提示等，后续 post-Gate-E）；不写 probe 驱动/烧录算法/BSP；当前只做规划记录。

> **D93（2026-12-22 用户决定：主线优先 + 1.0 兼容最大化 + 兼容隔离/源码分开放）**：本仓库兼容层源码统一放 `compat/<item>/`（**一个兼容项一个顶层目录**），禁止把厂商/板卡/兼容特判混入核心源码；兼容层必须隔离、可选、非 TCB、可卸载、有支持矩阵与真机证据；主线核心完成后、1.0/BOMB-01 前按 D93 集中做 1.0 兼容批次，不推给 1.x；不改核心语义/不加设备特判；总规则见 `Man语言开发/设计文档/19 §4.16`、`Man语言开发/compat/README.md`。

> **许可证（2026-12-21 用户决定）**：本仓库采用 **MIT + NO CLAUDE License（MITNC-1.0；SPDX `LicenseRef-MITNC-1.0`）**，全文见根目录 `LICENSE`：对除 Anthropic, PBC 及其关联方/代表/爬虫/训练评估管线外的所有人保留 MIT 风格权利，并明确排除 Anthropic。**属 source-available，不是 OSI 开源/FSF 自由软件**；此前文档中“MIT/开源”为历史口径，以 `LICENSE` 为准。

> **实现顺序（2026-12-19 审查）**：**Gate-E 前不写实现**（只设计/契约/计划）；实现 **post-Gate-E**：EM-0→EM-4，可与 Pure **并行、不阻塞 Gate-S**；不依赖 Pure；目标/BSP 就绪；按 D58 x86 QEMU→Cortex-M→SBC；系统 UI 在 Gate-S 后；驱动不归本仓。详见 `docs\Man-ui-embedded-开发规划清单.md`。

> **📢 2026-12-19 规划清单已入项目仓**：本仓规划在 `docs\Man-ui-embedded-开发规划清单.md`；旧 Desktop 根路径、`workspace/design/ui` 镜像已失效。完整迁移表见 `Man语言开发\AGENTS.md` 顶部公告。

> 你在这个目录里只写 **Man 嵌入式 UI 库源码**：`C:\Users\20823\Desktop\embedded系统ui库`（GitHub `H-ATK/Man-ui-embedded`）。
> EM-4 计划：`docs/EM-4-sample-acceptance-budget-plan.md`（先读；样例/验收/预算/证据；未实现）。
> EM-3 草案：`docs/EM-3-board-backend-target-contract.md`（先读；板级 backend/BSP/驱动边界/目标；未实现/未冻结 ABI）。
> EM-2 草案：`docs/EM-2-hmi-widget-input-contract.md`（先读；控件/事件/焦点/布局；未实现/未冻结 ABI）。
> EM-1 草案：`docs/EM-1-canvas-displaylist-contract.md`（先读；Canvas/DisplayList/裁剪/文本/图像/脏区；未实现/未冻结 ABI）。
> EM-0 草案：`docs/EM-0-contract.md`（先读；未实现/未冻结 ABI；实现前评审 + Gate-L/目标 BSP）。
> 详细规划：`C:\Users\20823\Desktop\embedded系统ui库\docs\Man-ui-embedded-开发规划清单.md`（先读；EM-0..EM-4、backend/测试/预算/边界）。
> 设计依据：`C:\Users\20823\Desktop\Man编辑器开发\设计文档\26-项目中心与五种开发模式.md`（26.8 驱动/UI 归属、26.8.7 UI 仓库）、`C:\Users\20823\Desktop\Man应用ui库\docs\Man应用ui库-开发规划清单.md`（应用 UI 部分仅作边界参考）；先读本仓库 `README.md`。
> **范围（2026-12-19 用户决定：三个 UI 库）**：应用 UI = `Man-ui-application`（`Man应用ui库`）；系统 UI = `Man-ui-pure-system`（`pure系统ui库`）；**嵌入式 UI = 本仓库**。三者互为独立仓库，不复制源码、不互相依赖、不混放。

## 定位

- **只做嵌入式 UI**：MCU/SBC/HMI 的显示抽象、2D Canvas/DisplayList、基础界面/输入、极简文本/字体；
- **不做**：应用 UI/编辑器 UI、系统 UI/桌面壳/合成器/窗口管理、Pure App SDK/Host API/AppReg、驱动/Host API、Win32/COM；
- 主要消费方：编辑器**嵌入式开发**模式（`kind=ui-embedded`，`supported_modes=["embedded"]`）；**ISO/应用/驱动/库模式不得消费**；
- 驱动开发模式没有 UI；应用模式用 `Man-ui-application`；ISO 模式用 `Man-ui-pure-system`。

## 硬规则

1. **只用 Man 写产品核心与 UI**；Rust/TS/WebView 只允许一次性 prototype，不得进入 UI 核心/发布包；最终 UI 必须 Man。
2. **core 可移植/no_std**：不依赖 OS、文件、线程、窗口句柄；屏幕/触摸/按键/帧缓冲放 BSP/board backend；不隐藏分配/线程/锁；事件循环由调用方驱动。
3. **不复制、不依赖其他 UI 仓**：应用 UI、系统 UI 源码不进本仓库；纯几何/事件/Canvas 如需共享，等 `Man-ui-core` 另行决定（当前未建、不预建）。
4. **不越界到系统/应用/驱动**：不写内核/驱动/BSP 启动/系统服务/Pure Host API；需要板级支持时按嵌入式项目/BSP 边界对接。
5. **格式/接口**：UI core 的 public API、内存/帧预算、输入模型、后端契约先设计再实现；缺语言能力登记到对应设计文档，不用 Rust/脚本绕过。
6. **阶段纪律（D72）**：Gate-L 未过，不写实现；本仓库当前只有文档/骨架；实现随编辑器与嵌入式 target/BSP 支持推进；无版本发布、不宣称可用。
7. **不预建/不靠空壳**：不使用 `Man-ui-library`；不把应用/系统 UI 改名/复制到本仓库；`Man-ui-core` 只在有真实共享需求后另建。
8. **工作环境**：非项目文件放 `C:\Users\20823\Desktop\Man本地文件\`；临时测试脚本/孤儿进程按主 AGENTS 规则收尾（只清自己启动的进程，不按名全局杀）。
9. **GitHub**：SSH 别名 `gh-man-ui-embedded`（deploy key 写权限）；改完只 `git add` 自己文件、提交/推送 `main`；不 force push、不重新 init、不改 remote；不提交产物/缓存/密钥/临时文件。

## 开工前

```powershell
Get-Location   # C:\Users\20823\Desktop\embedded系统ui库
```

- 读 `README.md` 与编辑器设计文档 26 章 26.8/26.8.7；
- 确认 `lanc`/目标工具链与嵌入式目标支持；Gate-L 未过只能写设计/契约，不写实现；
- 记录依赖/边界；不与 `Man应用ui库`、`pure系统ui库` 混改。

## 当前状态

- 仓库初始化（README/AGENTS）；**无实现、无 UI 架构/规划**；
- 待补：嵌入式 UI 规划（显示/Canvas/HMI、后端契约、目标/内存预算、验收）；等用户/路线确定；
- 三 UI 库分工：`Man-ui-application`（app）、`Man-ui-pure-system`（iso）、`Man-ui-embedded`（embedded）。
