## 变更

> 服务接口已更新，后续将停止兼容旧版本，建议尽快升级

### 屏幕亮度

- 新增屏幕亮度监测，支持 ColorOS 和 OriginOS（需 Metric Pro）
- 「负载监视器」更名为「系统监视器」，展开后可查看实时亮度（Nit）
- 帧率记录新增亮度曲线，亮度数据支持备份和导出

### 帧率记录

- 点击 FPS 图例可切换电池温度、延迟、心率和亮度曲线，再次点击可隐藏
- FPS 图例下方显示所选曲线的最大值、最小值和平均值
- 修复查看不含网络数据的帧率记录时可能闪退的问题
- 修复同时录制帧率和监控线程时，线程负载可能不准确的问题
- 修复同时使用其他性能分析工具时 CPU Cycles 可能偏低的问题

### 进程管理

- 新增进程管理和进程监视器查看 ColorOS 记忆后台评分（C17 及以上）
- 新增进程监视器区分应用分身

### 上位机与分享页

- 上位机支持显示实时亮度
- 上位机和分享页可点击 FPS 图例切换曲线并查看统计值
- 减少录制时重复采集帧率的开销

### 界面

- 优化 LiquidGlass 底栏的跟手光效果
- 更新「关于」页面的按钮和图标样式

### 其他

- 修复 Task FPS 回调中断后仍沿用上一次帧率的问题
- 优化 Daemon 采样逻辑，减少停止监控后的资源占用
- 修复服务重启后「App 实时通知」开关可能自动关闭的问题

---

## Changes

> Please update soon as we phase out support for older versions following service API changes.

### Screen Brightness

- Added screen brightness monitoring on ColorOS and OriginOS (requires Metric Pro)
- Renamed Load Monitor to System Monitor and added live brightness readings in nits to the expanded view
- Added a brightness curve to frame rate records and included brightness data in backups and exports

### Frame Rate Recording

- Tap the FPS legend to switch between battery temperature, ping, heart rate, and brightness, or tap the selected item to hide it
- The maximum, minimum, and average for the selected metric now appear below the FPS legend
- Fixed a crash when opening records without network data
- Fixed inaccurate thread load readings when recording and monitoring at the same time
- Fixed low CPU Cycles readings when other profiling tools were running

### Process Manager

- View ColorOS background retention scores in Process Manager and Process Monitor on Android 17 or later
- Added a guide explaining blended predictions and base AppCare scores
- Process Monitor now distinguishes cloned apps and shows six full rows of processes

### Metric Desktop and Shared Records

- See live brightness on the desktop overview and track brightness trends in Live Monitor
- Use the FPS legend in Metric Desktop and shared records to switch metrics and view their statistics
- Reduced redundant sampling during frame rate recording

### User Interface

- Improved how the highlight follows your finger on the LiquidGlass bottom bar
- Updated the buttons and icons on the About screen

### Other

- Fixed stale frame rate readings after Task FPS callbacks stopped
- Reduced background resource use after monitoring stops
- Fixed an issue that could disable real-time notifications when the Daemon restarted
