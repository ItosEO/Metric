## 变更

> 建议更新，近期存在服务接口更新，后续会停止兼容旧版本

### 屏幕亮度

- 新增屏幕亮度监测，支持 ColorOS 和 OriginOS（需 Metric Pro）
- 「负载监视器」更名为「系统监视器」，展开后可查看实时亮度（Nit）
- 帧率记录新增亮度曲线，亮度数据支持备份和导出

### 帧率记录

- 点击 FPS 图例可切换电池温度、延迟、心率和亮度曲线，再次点击可隐藏
- 修复查看不含网络数据的帧率记录时可能闪退的问题
- 修复同时录制帧率和监控线程时，线程负载可能不准确的问题
- 修复同时使用其他性能分析工具时 CPU Cycles 可能偏低的问题

### 上位机

- 上位机和分享页同步支持点击 FPS 图例切换曲线
- 减少录制时重复采集帧率的开销

### UI 界面

- 优化 LiquidGlass 底栏的跟手光效果

### 其他

- 修复 Task FPS 回调中断后仍沿用上一次帧率的问题
- 优化 Daemon 采样逻辑，减少停止监控后的资源占用
- 修复进程重启后「App 实时通知」开关可能自动关闭的问题

---

## Changes

> We recommend updating. Following recent service API changes, support for older versions will be phased out.

### Screen Brightness

- Added screen brightness monitoring on ColorOS and OriginOS (requires Metric Pro)
- Renamed Load Monitor to System Monitor and added live brightness readings in nits to the expanded view
- Added a brightness curve to frame rate records and included brightness data in backups and exports

### Frame Rate Recording

- Tap the FPS legend to switch between battery temperature, ping, heart rate, and brightness, or tap the selected item to hide it
- Fixed a crash when opening records without network data
- Fixed inaccurate thread load readings when recording and monitoring at the same time
- Fixed low CPU Cycles readings when other profiling tools were running

### Metric Desktop

- Added FPS legend controls to Metric Desktop and shared records
- Reduced redundant sampling during frame rate recording

### User Interface

- Improved how the highlight follows your finger on the LiquidGlass bottom bar

### Other

- Fixed stale frame rate readings after Task FPS callbacks stopped
- Reduced background resource use after monitoring stops
- Fixed an issue that could disable real-time notifications when the app restarted
