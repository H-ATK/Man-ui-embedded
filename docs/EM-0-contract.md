# EM-0 契约草案（嵌入式 UI core / backend / headless）

> 仓库：`Man-ui-embedded`（本地 `embedded系统ui库`）
> 状态：**EM-0 设计草案，未实现、未冻结 ABI**；2026-12-19。Gate-L 未过，按 D72 不写代码；实现前需过 Gate-L、目标/BSP 与评审。
> **顺序（2026-12-19 审查）**：Gate-E 前不写实现；实现后置 Gate-E（post-Gate-E 非阻塞并行轨道，可与 Pure 并行、不阻塞 Gate-S；目标/BSP；不依赖 Pure）；Gate-E 前仍只设计/契约。
> 依据：`C:\Users\20823\Desktop\embedded系统ui库\docs\Man-ui-embedded-开发规划清单.md`、编辑器 26 章 26.8.3/26.8.7、ED-49/ED-50、`Man驱动核心库\docs\驱动库-开发规划清单.md`、UI 三仓边界。
> 范围：只给 `embedded` 模式、`kind=ui-embedded`；不做应用 UI/系统 UI/桌面/合成器/Pure 服务/驱动/BSP；不预建 `Man-ui-core`。

## 1. EM-0 目标

- 定义嵌入式 UI **核心数据模型**、**DisplayList/Canvas**、**backend 接口**、**输入/时间/帧循环**、**内存/溢出/错误规则**、**headless/mock 测试契约**；
- 让上层 HMI/控件（EM-1/EM-2）和板级 backend（EM-3）都能在契约上独立开发/测试；
- 无具体控件、无绘图后端实现、无真实板卡；不写代码前可评审的“最小可闭合契约”；
- 可替换：mock/headless 与真实 board backend 用同一接口。

## 2. 非目标

- 不做完整控件库/主题系统/应用框架/窗口管理/合成器/桌面；
- 不做 GPU/3D/视频/WebView/富文本/完整 Unicode shaping；
- 不做 Pure App SDK/Host API/AppReg/权限；不依赖 driver/Pure/系统 UI/应用 UI；
- 不做隐藏分配/线程/锁/异步运行时；不把 BSP 代码写进 UI 仓；
- 不固定像素格式/板卡/字体/输入类型到 core（由 backend/目标配置）。

## 3. 核心数据模型（目标语义）

| 概念 | 语义 | 约束 |
|---|---|---|
| `Point` / `Size` / `Rect` | 坐标/尺寸/矩形；整数坐标（建议 i16/i32，按目标定） | 不溢出；越界/负数明确处理；不做隐式浮点 |
| `Rect` 裁剪 | 与显示/控件区域相交；裁剪后绘制；越界不写坏缓冲 | 不假设无限画布；clip 必显式 |
| `Color` | 目标格式相关颜色/调色板索引（按 backend） | core 不写死 RGB565/RGB888；转换由 backend/目标 |
| `DisplayList` | 有序绘制命令（清屏/填充/描边/线/圆/文本/图像/clip push-pop 等最小集） | 固定/调用方提供容量；溢出显式错误/截断策略需定义，不静默 |
| `Canvas`/`Painter` | 向 DisplayList 或后端记录/绘制命令的目标接口 | 不直接访问硬件；不隐藏分配 |
| `Event` | 触摸/按键/编码器/指针/自定义；时间戳；按下/移动/抬起 | 输入后端产生；队列/去抖可以在 backend/调用方；溢出可见 |
| `Frame` | 一次绘制/呈现的边界；失效/脏区/双缓冲由 backend 承担 | 不要求每帧全屏；不保证垂直同步 |
| `Widget`（EM-2 才实现） | measure/layout/paint/event 生命周期目标 | EM-0 只定接口形状，不实现控件 |
| `TextStyle/Font`（最小） | 位图字体/字符集/度量；测量/绘制文本 | 不做 shaping/复杂排版；字体资源由调用方/backend 提供 |
| `Theme`（最小） | 颜色/间距/字体 token；可选 | 不做桌面主题/皮肤/市场 |

- 坐标/颜色/字体/控件范围按目标裁剪；core 不绑定某个 MCU/SBC；
- 统一错误：`Result`/错误枚举（参数/尺寸/容量/缓冲/backend/输入/不支持/未初始化）；可恢复错误不 panic；不静默丢帧/越界/损坏。

## 4. DisplayList / Canvas 最小集（EM-0）

目标命令集（可裁剪/扩展，不锁定名称/编码）：

- `Clear(color)`；
- `FillRect(rect, color)` / `StrokeRect(rect, width, color)`；
- `Line(a, b, width, color)`；
- `Circle(center, radius, fill/stroke, color)`；
- `Text(pos, text, font/style, color)`；
- `Image`/位图（可选，按目标）；
- `ClipPush(rect)` / `ClipPop`；
- 可选 `PushTransform`（EM-1 后；EM-0 可不做）。

约束：

- DisplayList 容量固定/调用方提供；满 → 明确错误或约定的“截断并报告”；**不静默覆盖/越界**；
- 命令不可引用会失效的临时内存（字符串/图像需明确生命周期/复制策略/由调用方持有）；
- 记录/回放/裁剪语义确定；相同命令序 → 相同像素/摘要（mock/headless 可断言）；
- 不强制立即模式 vs 保留模式；以 DisplayList 为可测试中间层；
- 不保证抗锯齿/浮点精度/半透明合成（按目标/后续）；若做，显式能力/格式。

## 5. Backend 接口（目标）

```text
Display: size, color_format/capabilities, flush(dirty_rects/buffer, mode), wait/complete(可选异步), error
Input:   poll/next event (touch/key/encoder); timestamp; queue overflow error; no hidden thread
Time:    now/ticks; caller-driven; no real-time dependency in mock
```

- 显示：单/双缓冲、部分刷新、脏区、帧完成/失败；像素格式/缓冲由 backend/板级提供；
- 输入：触摸/按键/编码器/GPIO 事件；去抖/队列由 backend 或调用方；溢出可见；
- 时间：虚拟/真实时钟由调用方/backend；UI 不创建隐藏线程/定时器；
- **不直接访问寄存器/MMIO/驱动内部**：backend 由 BSP/board 实现；显示/触摸驱动可来自 `Man-driver-embedded`/common；BSP 负责 pinmux/时钟/帧缓冲；
- backend 错误可见：刷新失败/超时/输入溢出/不支持格式；不静默继续；
- 不要求 DMA/GPU；如用 DMA/异步刷新，由 backend 负责完成/同步；UI 不假设隐藏并发。

## 6. 输入、事件循环与帧循环

- 事件模型：触摸按下/移动/抬起、按键按下/抬起、编码器/方向、可选指针/按钮；每事件带时间/序号；
- 事件队列固定/调用方提供；满时明确错误/丢弃策略（不得静默损坏）；
- 事件与控件：命中/捕获/焦点/长按/滑动等策略由 EM-2 定；EM-0 只定事件结构与传递边界；
- 帧循环：调用方驱动 `poll events → update → build DisplayList → flush`；UI 不创建线程/不阻塞等待；不保证固定 60fps；
- 时间/动画：使用调用方时间；动画由调用方推进；不做隐藏定时器；EM-1 再定动画接口；
- 挂起/恢复：由调用方/后端处理；backend 可报告显示丢失/需要重绘；UI 不假设持久帧缓冲。

## 7. 内存、容量与溢出

- 默认无隐藏分配：core/DisplayList/事件队列使用固定/调用方提供的缓冲；若提供 alloc 使用，必须显式配置/预算（目标待定）；
- 每类容量显式：DisplayList 命令数、clip 栈深度、事件队列长度、文本/图像缓冲；溢出行为明确（错误/截断+报告，不静默）；
- 不假设无限栈/无限递归；不动态扩容（除非显式 allocator/feature）；
- 内存预算：按目标板卡测量 RAM/Flash/栈/帧缓冲；不写死数字；证据绑定目标/命令；
- 无隐藏锁/线程/全局可变；多任务由调用方串行驱动 UI；若使用中断/任务，显式同步。

## 8. 文本、字体、图像（最小）

- 位图字体/点阵字符先行；字符集按目标（ASCII/拉丁/必要 CJK 子集可选）；不做复杂 shaping/双向文本；
- 文本测量/裁剪/绘制；溢出/不支持字符显式策略（替换/错误/跳过并报告）——不静默乱码；
- 字体资源由调用方/backend 提供，不嵌入巨大字体；可裁剪；
- 图像：位图/图标可选；格式/颜色/生命周期明确；不做通用解码库（PNG/JPEG 后置/按目标）。

## 9. Headless / mock 测试（EM-0 验收基础）

- `MockDisplay`：内存帧缓冲/固定容量；按格式写入；记录 flush；返回摘要/像素断言；可注入刷新失败/超时；
- `MockInput`：注入触摸/按键/编码器事件序列；队列溢出；时间戳；
- `MockTime`：虚拟时间；手动推进；
- `Headless`：不连接真实屏幕/驱动；可产生帧摘要/文本/日志；
- 确定性：无真实时间/线程/随机；相同输入 → 相同命令/摘要；测试结束清理；
- 测试用例：空 DisplayList、裁剪/越界、溢出、清屏/填充/线/文本、事件序列、backend 错误、刷新失败、内存上限；不伪造真实板级结果。

## 10. EM-0 验收标准（草案）

- 上述数据模型/命令集/backend/输入/时间/内存/溢出/错误/headless 契约完整；
- 能用 headless/mock 描述并断言至少：绘制命令、裁剪、事件、溢出、backend 失败、刷新；
- 无 UI 应用/系统/驱动/Pure 依赖；无隐藏分配/线程；无 BSP 代码；
- 不实现完整控件/图形后端/板级；EM-1/EM-2/EM-3 可在本契约上继续；
- 评审通过后进入实现；实现前仍须过 Gate-L 与目标/BSP 确认。

## 11. 开放问题

| ID | 问题 | 当前倾向 |
|---|---|---|
| `EMB-OQ-01` | 首选目标 MCU/SBC/显示/触摸 | 路线/BSP 定；EM-0 不绑定 |
| `EMB-OQ-02` | 固定缓冲 vs 调用方 allocator | 固定/调用方优先；alloc 显式/预算 |
| `EMB-OQ-03` | 像素格式/颜色深度/双缓冲/脏区 | backend/目标定；core 抽象 |
| `EMB-OQ-04` | 字体/Unicode/CJK 范围 | 位图/最小集先行；CJK/shaping 后置 |
| `EMB-OQ-05` | 是否做保留模式 vs 立即模式 | 以 DisplayList 为中间；控件/后端可各有 |
| `EMB-OQ-06` | 是否共享纯 `Man-ui-core` | 当前不建；只纯几何/Canvas 候选；不共享策略/控件/合成器 |
| `EMB-OQ-07` | 图像/图标解码范围 | 位图先行；PNG/JPEG 后置/按目标 |
| `EMB-OQ-08` | 主题/样式最小集 | EM-2 前定；不做桌面主题 |
| `EMB-OQ-09` | 后端异步刷新/DMA 的建模 | 由 backend 负责；UI 不隐藏并发；EM-3 细定 |
| `EMB-OQ-10` | 无 MMU 目标下地址/栈/防越界约束 | 只用安全子集/固定缓冲；后端边界审计 |

## 12. 下一步

1. 评审本 EM-0 草案（用户/嵌入式/驱动/UI）；
2. 定 core 数据模型/命令编码/backend 接口/错误/容量/overflow 细节，落 EM-0 最终契约；
3. 写 headless/mock 夹具与最小 contract tests（不实现控件/真实后端）；
4. 与嵌入式目标/BSP 对齐显示/输入/帧缓冲/DMA 接口（EM-3）；
5. Gate-L/目标具备后再实现 EM-1/EM-2；不先做桌面/合成器/多窗口，不复制应用/系统 UI。

> 本文件是 EM-0 设计草案，不改变 D72，不构成实现承诺；具体名称/ABI/格式以后续评审版为准。
