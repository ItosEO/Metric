## 变更

> 服务接口已更新，后续将停止兼容旧版本，建议尽快升级

### 分区管理

- 新增分区管理功能
- 支持提取、刷写和擦除分区
- 同时支持物理与逻辑分区(vendor_dlkm 等)
- 支持 AK3 内核刷入

### 帧率记录

- 修复云备份时部分数据丢失

### 监视器

- 系统监视器支持单独勾选 CPU Cycles 和 IPC

### UI 界面

- 焕新图标设计
- 优化大屏设备上弹窗与 Sheet 的样式
- 优化一些 Sheet 的样式
- 调整悬浮窗控制面板始终启用背景模糊

### 其他

- 适配 SM8850P 芯片型号映射
- 修复小概率场景下前台应用获取失败

---

## Changes

> The service API has been updated. Support for older versions will be discontinued. Please update as soon as possible.

### Partition Management

- Added partition management
- Added support for extracting, flashing, and erasing partitions
- Added support for physical and logical partitions (such as vendor_dlkm)
- Added support for flashing AK3 kernels

### FPS Recording

- Fixed partial data loss during cloud backup

### Monitor

- You can now select CPU Cycles and IPC separately in the System Monitor

### User Interface

- Refreshed the icon design
- Improved the style of dialogs and sheets on large-screen devices
- Improved the style of some sheets
- Kept background blur enabled for the floating-window control panel

### Other

- Added the SM8850P chip model mapping
- Fixed foreground app detection failures in rare scenarios
