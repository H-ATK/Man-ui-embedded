# EM-3 板级 Backend / 目标契约（草案）

> **D95 增补（2026-12-22 用户批准，规划）**：编辑器嵌入式模式将提供**引导式烧录助手**（probe-first 只读识别/板卡 profile → 容量/保护/备份 → 目标确认后自检 → 编译/擦测试区/烧录/校验；未知/容量不足 fail-closed；外部二进制仅高级模式）。本仓只承接相关 UI/交互；不写 probe 驱动/烧录算法/BSP/厂商烧录逻辑；不改变 EM-3 的显示/输入/时间 backend 契约；post-Gate-E、非阻塞，当前只做规划记录。详见语言 19 §4.18、编辑器 26.4.3/22 ED-61/13 §8.1.1。
>
> 仓库：`Man-ui-embedded`（本地 `embedded系统ui库`）
> 状态：**EM-3 设计草案，未实现、未冻结 ABI**；2026-12-19。Gate-L 未过，按 D72 不写代码。
> **顺序（2026-12-19 审查）**：Gate-E 前不写实现；实现后置 Gate-E（post-Gate-E 非阻塞并行轨道，可与 Pure 并行、不阻塞 Gate-S；目标/BSP；不依赖 Pure）；Gate-E 前仍只设计/契约。
> 依据：`docs/EM-0-contract.md`、`docs/EM-1-canvas-displaylist-contract.md`、`docs/EM-2-hmi-widget-input-contract.md`、`C:\Users\20823\Desktop\embedded系统ui库\docs\Man-ui-embedded-开发规划清单.md`、`C:\Users\20823\Desktop\驱动核心库\docs\驱动库-开发规划清单.md`、`Man-driver-embedded`/`common` 规格、编辑器 26.8.3/26.8.7、ED-49/ED-50。
> 范围：只给 `embedded`、`kind=ui-embedded`；**板级 backend/目标契约**；不做桌面/合成器/多窗口/Pure 服务/AppReg；不写驱动/BSP 实现、不写 UI 实现；**目标板卡待定**。

## 1. 目标

- 定清楚 **显示/输入/时间 backend 接口** 与 **BSP/驱动/目标** 的对接方式；
- 让 `Man-ui-embedded` 的 core/widgets 不依赖具体屏幕/触摸/板卡；板级差异集中在 backend/BSP；
- 先 **headless/mock** → **QEMU/可用目标** → **真实 MCU/SBC**；按证据推进；
- 明确 `Man-ui-embedded`（UI）、`Man-driver-embedded`/`common`（驱动）、BSP/board（板级）、嵌入式项目（固件）的职责；
- 为 EM-4 样例/预算/验收提供可测接口。

## 2. 非目标

- 不实现具体显示控制器/触摸/按键驱动（在 `Man-driver-embedded`/`common` 或 BSP）；不写 MMIO/寄存器；
- 不实现 BSP/启动/时钟/pinmux/内存/Flash 布局；不写固件入口/启动代码；
- 不做桌面/多窗口/合成器/GPU/3D/视频/WebView/多屏；不依赖 Pure App SDK/Host API/系统 UI/应用 UI；
- 不做完整输入法/软键盘/无障碍/系统剪贴板；
- 不承诺所有 MCU/SBC/屏幕；不预建 `Man-ui-core`；不建 `Man-ui-library`；
- 不隐藏分配/线程/锁/定时器；不伪造 QEMU/板级/性能证据。

## 3. 职责与边界

| 责任 | 归属 | 说明 |
|---|---|---|
| UI 数据模型/Canvas/DisplayList/控件/输入事件/焦点/布局 | `Man-ui-embedded` | EM-0/1/2；不直接访问硬件 |
| Backend **接口/契约** + headless/mock + 可复用参考 backend | `Man-ui-embedded` | 本文件；mock/headless 必做；QEMU/通用参考 backend 可在此仓 |
| 板级 backend（显示/触摸/按键/编码器/背光/帧缓冲） | 嵌入式项目/BSP/board | 按目标；实现 Display/Input/Time；调用驱动或 BSP 接口 |
| 显示控制器/触摸/按键/Flash 等设备驱动 | `Man-driver-embedded`/`common`（必要时 iso 不参与） | 驱动只做设备；不写 UI/BSP 启动 |
| 启动/时钟/pinmux/内存/Flash 布局/中断/固件 | BSP/board/嵌入式项目 | 驱动/UI 不替代；C/asm 最小边界 |
| 驱动/UI 共享的 hal/core 抽象 | `Man-driver-core`/`common` | 驱动侧；UI 只通过 backend 使用；不直接调用驱动内部 |
| Pure/Pure 应用/系统 UI/应用 UI | 不相关 | 三 UI 仓互不依赖；本仓不进 Pure/ISO/应用 |

- **UI 不直接读 MMIO/寄存器**；backend 通过驱动/ BSP 接口取得显示/输入能力；
- **驱动不含 UI**；**BSP 不含 UI core**；**UI 仓不含 BSP/驱动实现**；板级 backend 可在项目/BSP，通用参考 backend 可在 UI 仓；
- 目标硬件/屏幕/触摸方案变更只改 backend/BSP，不改 core/widgets/EM-1/EM-2 契约（除非能力变化）。

## 4. Backend 接口（EM-3 主契约）

> 目标形态；名称/参数/结构未冻结；必须覆盖以下语义。

### 4.1 Display

**能力（caps）**

- 分辨率/逻辑尺寸；像素格式/颜色深度（RGB565/RGB888/单色/调色板）；旋转/镜像（按支持）；行对齐/stride；
- 单/双缓冲/多缓冲；整帧/脏区/部分刷新；DMA/异步 flush（按支持）；背光/电源（按支持）； 
- 不支持的能力必须显式（返回错误/能力 false）；UI 不假设所有屏幕支持部分刷新/双缓冲/DMA。

**接口语义（逻辑）**

- `init(config) -> Result<caps>`：配置分辨率/格式/缓冲；失败返回；不隐藏分配；缓冲由 backend/调用方提供；
- `acquire_buffer`/`get_buffer`（目标）：前台/后台/绘制缓冲；所有权/可写期/可显示期明确；禁止写正在显示/正在 DMA 的缓冲；无隐藏锁；
- `flush(rects|full)`：提交脏区/整帧；返回完成/错误/忙；异步完成通过 `complete/poll/callback` 显式；调用方驱动等待/超时；UI 不隐式等待；
- `wait/complete`：超时/错误可见；不允许无限阻塞；不创建隐藏线程；
- `set_backlight/power`（可选）：按能力；不静默失败；
- 生命周期：init → 运行 → suspend/resume → deinit；挂起后需重绘/重配缓冲；错误后恢复策略显式；
- **错误**：初始化失败/格式不支持/缓冲忙/刷新超时/总线错误/设备移除/挂起中；不得静默丢帧/写坏缓冲；
- 像素格式转换/调色板/旋转由 backend 负责（或声明由 core 转换但需明确）；不假设 UI core 知道硬件格式。

**缓冲/内存规则**

- 帧缓冲/绘制缓冲通常由 backend/BSP 提供；UI 不持有巨大静态帧缓冲；双缓冲/部分刷新按目标；
- 缓冲所有权/生命周期显式；flush 期间调用方不得复用；异步完成前不得释放；
- 无隐藏拷贝/同步；DMA/cache/同步需求由 backend 处理并文档化；
- 溢出/容量/对齐/stride 错误显式；对齐要求由 caps 声明。

### 4.2 Input

**能力（caps）**

- 触摸（单点；多点后置/按支持）、物理按键、方向/确认/返回、编码器、GPIO 事件（按目标）；校准/坐标变换（按目标）；去抖/时间戳（backend/调用方）。

**接口语义（逻辑）**

- `poll/read`：非阻塞取事件（或调用方驱动队列）；返回事件/空/错误；不创建隐藏输入线程；
- 事件：类型、坐标（如触摸）、键值/编码器增量、按下/抬起/移动/取消、时间戳/序号； 
- 命中/坐标：backend 负责屏幕坐标/旋转/校准；UI 只处理逻辑坐标；
- 队列：固定/调用方提供；溢出显式（错误/丢旧并报告，策略明确）；不静默丢；
- 去抖/长按/双击/滑动：不强制在 backend；可由调用方/EM-2/后续实现；若 backend 做，需可配置/可观测；
- 中断/轮询：backend 可用驱动 IRQ/轮询；不隐藏线程；ISR 不直接调 UI（事件入队/标志，由主循环取）；
- 错误：设备失败/校准失败/队列满/不支持；不静默返回假事件；
- 生命周期：init/calibrate/suspend/resume/deinit；输入设备移除/错误可见。

### 4.3 Time

- `now/tick` 单调时间/频率/回绕；调用方/backend 提供；测试虚拟时间；
- 超时/帧预算使用；UI/backend 不依赖真实墙钟做隐式行为；
- 时间源精度/漂移/回绕显式；不得隐藏定时器线程；回调由调用方/IRQ 驱动。

### 4.4 Backend 组合与初始化

```text
BSP/board init（启动/时钟/pinmux/内存/驱动就绪）
  → 构造 backend（Display/Input/Time）
  → UI init（EM-0/1/2）
  → 调用方帧循环：poll input → dispatch → update → paint → flush
  → suspend/resume/deinit（按生命周期）
```

- 初始化顺序：BSP/驱动先就绪（显示/触摸/按键/时钟），再 init UI/backend；失败显式；
- 禁止循环依赖（UI 不得要求 backend 先调 UI；驱动不得依赖 UI）；
- 目标无 OS/无线程时：单循环/调用方调度；有 IRQ：短 ISR 入队/标志；不隐藏调度；
- 无 MMU/有限 RAM：固定缓冲、无隐藏分配；栈/递归上限显式。

## 5. 目标与硬件选择（待用户/路线图确认）

**原则**：先 headless/mock（EM-0/1/2 测试）→ QEMU/可用参考目标 → 一个真实 MCU/SBC 目标；不铺全硬件；先验证最小闭环（显示+输入+UI 控件+帧预算）。

**候选维度（不锁定型号）**

- MCU 类：Cortex-M + SPI/I2C/并口屏 + 触摸/按键/编码器；无 MMU/有限 RAM/Flash；裸机/RTOS?（当前无 OS；按 Man 目标）；
- SBC 类：有显示/触摸/帧缓冲、较多内存；仍按嵌入式/无桌面 UI；不变成 Pure 桌面；
- QEMU/参考：用于可重复自动化/CI（显示/输入模拟）；不等同真机证据；
- 显示：RGB565/RGB888/单色/调色板；分辨率/刷新/内存取舍；
- 输入：触摸/按键/编码器；校准/去抖/中断/轮询；
- 首批目标由用户/嵌入式路线/BSP 支持决定（EMB-OQ-01）；本文件不预设型号。

**目标能力矩阵（后续填写）**

| 目标 | CPU/架构 | 屏幕/分辨率/格式 | 缓冲/刷新 | 输入 | 驱动就绪 | UI 后端 | 证据 |
|---|---|---|---|---|---|---|---|
| headless/mock | host/QEMU? | 内存模拟 | 整帧/可注入 | 注入 | 不需要 | mock | 自动测试 |
| QEMU/参考 | 待定 | 待定 | 待定 | 待定 | 待定 | 参考 backend | QEMU 日志 |
| 真实 MCU/SBC | 待定 | 待定 | 待定 | 待定 | `Man-driver-embedded`/common | 板级 backend | 板级日志/测量 |

## 6. BSP/驱动/UI 接口约束

- **驱动**：显示控制器/触摸/按键驱动在 `Man-driver-embedded`/`common`（按需）；提供设备能力/配置/IRQ/DMA；不提供 UI/控件/窗口；
- **BSP/board**：启动/时钟/pinmux/内存/显存/背光/屏幕时序/触摸电气/按键/编码器；实现板级 backend 或提供驱动配置；不写 UI 控件/DisplayList；
- **UI backend**：用驱动/BSP 接口完成显示/输入/时间；不直接 MMIO；不复制驱动源码；不把 BSP 代码放进 UI core；
- **UI core/widgets**：只用 backend 接口，不依赖具体屏/触摸/驱动/BSP；所有坐标/颜色/事件经过契约；
- **共享**：`Man-driver-core`/common 的 HAL/能力可被 backend/驱动使用；UI 不依赖驱动内部结构；若 backend 直接经 BSP 而非驱动，需显式记录原因/边界；
- 目标不支持的能力（双缓冲/部分刷新/DMA/触摸校准/编码器）由 caps 声明；UI/应用按能力降级或报错，不静默假装支持。

## 7. 错误、性能与资源

- **错误**：初始化/格式/缓冲/刷新超时/总线/输入失败/队列满/时间回绕/校准失败/挂起恢复失败；可恢复错误返回；不 panic 吞错；不静默丢帧/假事件；
- **性能/预算**：帧时间/刷新时间/输入延迟/内存/栈/Flash/CPU；按目标测量；不写死数字；证据绑定板卡/固件/命令；
- **帧循环**：单循环、无隐藏线程；异步 flush/DMA 完成显式等待/超时；不能阻塞 ISR/主循环无限；
- **资源**：帧缓冲/绘制缓冲/事件队列/文本/图像缓冲固定/调用方提供；无隐藏分配；溢出显式；
- **挂起/恢复/错误**：显示丢失需重绘；输入/显示错误上报；恢复后重新初始化/缓冲失效处理显式；
- **安全**：UI 不授予权限/不访问受保护资源；driver/BSP 边界按各自 AGENTS；应用/系统 UI 不在此；unsafe 只在 backend/BSP 底层并审计。

## 8. 测试与 EM-3 验收

**测试层**

- L0 headless/mock：Display/Input/Time mock；缓冲/flush/脏区/超时/错误/输入注入；全部 core/widgets 可测；
- L1 QEMU/参考：显示/输入模拟/参考 backend；帧循环/刷新/输入/挂起；可重复自动化；
- L2 板级：选定 MCU/SBC；显示/触摸/按键/编码器；帧时间/内存/栈/Flash；按需、不默认破坏性；
- 负例：格式不支持/缓冲忙/刷新超时/输入溢出/设备失败/校准失败/挂起恢复失败；不静默/不崩；
- 证据：命令/日志/测量/目标配置；QEMU 不等于真机；mock 不等于板级；不伪造。

**EM-3 验收（目标）**

- Display/Input/Time backend 接口/能力/缓冲/刷新/错误/生命周期契约完整；
- headless/mock + 参考/QEMU 至少一目标可跑；真实 MCU/SBC 按选定目标（可后置 EM-4/EM-3+）；
- UI core/widgets 不依赖具体目标；backend 不含 UI 控件；驱动/BSP 边界清楚；
- 无隐藏分配/线程/锁/定时器；无应用/系统 UI/Pure 依赖；不复制 app/system UI；
- 内存/帧时间预算有测量/证据（按目标）；无证据不宣称；
- 通过评审后再实现；实现前 Gate-L/目标/BSP 就绪。

## 9. 开放问题

| ID | 问题 | 当前口径 |
|---|---|---|
| `EM3-OQ-01` | 首批 MCU/SBC/屏幕/触摸/按键/编码器 | 用户/路线/BSP 定；先 mock→QEMU/参考→一真实目标 |
| `EM3-OQ-02` | 像素格式/颜色深度/旋转/对齐/stride | caps 声明；backend 转换；首目标定 |
| `EM3-OQ-03` | 单/双/多缓冲、部分刷新、帧缓冲内存 | 按目标/内存预算；caps 声明；不隐藏拷贝 |
| `EM3-OQ-04` | 异步 flush/DMA/cache 同步模型 | backend 显式完成/超时；无隐藏线程；按目标 |
| `EM3-OQ-05` | 触摸校准/去抖/输入队列/事件时间戳 | backend/调用方明确；固定容量/溢出显式 |
| `EM3-OQ-06` | 显示/触摸/按键驱动由 `Man-driver-embedded` 还是 BSP 提供 | 优先驱动库/能力；无驱动时 BSP 显式边界；不直接 MMIO |
| `EM3-OQ-07` | QEMU/参考 backend 的覆盖/证据等级 | 参考/QEMU 做自动化；真机另测；不混证据 |
| `EM3-OQ-08` | 无 OS 裸机 vs 小 RTOS/任务 | 当前无 OS；单循环/IRQ；不隐藏调度；按目标 |
| `EM3-OQ-09` | 实时/帧率/CPU 预算 | 按目标测量；不写死；EM-4 验收 |
| `EM3-OQ-10` | 与 `Man-ui-core`/应用/系统 UI 的共享 | 当前不建/不共享；只纯 core 候选；不复制 |

## 10. 下一步

1. 评审 EM-3 草案（用户/嵌入式/驱动/BSP/UI）；
2. 选定首批目标（MCU/SBC/QEMU）+ 显示/输入；填目标能力矩阵；
3. 写 backend 接口 v1 + headless/mock + 参考/QEMU backend 规格（不写真实驱动/BSP）；
4. 与 `Man-driver-embedded`/common 对齐显示/触摸/按键驱动接口；BSP 提供启动/时钟/pinmux/显存；
5. Gate-L/目标具备后实现 EM-3 + EM-4（样例/预算/验收）；不先做桌面/合成器/多窗口。

> 本文件是 EM-3 设计草案，不改变 D72，不构成实现/ABI 承诺；目标型号/证据在评审/路线后定。
