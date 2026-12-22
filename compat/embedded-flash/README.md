# `compat/embedded-flash/` — D95 嵌入式烧录相关（planned，未实现）

- 归属：embedded系统ui库 —— 嵌入式 UI 相关兼容/工具层（D95 编辑器嵌入式烧录 UI 后续）
- 用户批准：2026-12-22；**post-Gate-E/嵌入式非阻塞轨道**；非 Gate-L/Gate-E must；当前只做规划记录，不写代码。
- D95 硬规则：先只读 probe/板卡 profile 识别；**禁止烧测试镜像猜架构**；未知/多候选/不匹配/容量不足 fail-closed；不得默认覆盖 bootloader/未知区域；外部二进制仅高级模式、不保证；8/16 位不支持、仅 32/64。
- 分层：编辑器只调标准 flash service/CLI；板卡 profile/probe 驱动/烧录算法/BSP 归嵌入式驱动/BSP 仓；UI 只做交互/展示；不写厂商烧录逻辑进 core。
- 详见：语言 19 §4.18、编辑器 26.4.3、22 ED-61、13 §8.1.1、语言 24 §5.4。

- **D97 元数据（planned）**：`supported_modes` 仅 embedded/编辑器嵌入式；`supported_targets` 仅 32/64；`requires` 板卡 profile/probe/容量/BSP；未声明/不满足不启用；不得绕过模式/目标/容量限制；负例见编辑器 26.10 D97-N01..N24。
