## 变更

> 服务接口已更新，后续将停止兼容旧版本，建议尽快升级

### 监视器

- 系统监视器新增 GPU 显存和 SOC 详细功耗监控
- 系统监视器新增自定义显示项（悬浮窗管理器 - 编辑）

### 帧率记录

- 大幅优化记录自动裁切算法效果
- 优化手动裁切逻辑，解决一个很离谱的问题

### 更多功能

- 新增“其他”分组，包含 UFS 寿命查询、FSTRIM、亮度调节等功能
- 新增“开发者工具”分组，包含日志转储、远程调试等功能
- 日志转储支持可视化自定义参数
- 修复 ColorOS 上超频刷新率档位无法正常切换

### UI 界面

- 焕新图标设计
- 调整流光轮廓为默认关闭

### 

- 首页新增实时功耗显示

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

- Process Manager and Process Monitor now show background retention scores on ColorOS 17 or later
- Process Monitor now distinguishes cloned apps from the originals

### Metric Desktop and Shared Records

- Metric Desktop now shows live screen brightness
- Use the FPS legend in Metric Desktop and shared records to switch metrics and view their statistics
- Reduced redundant sampling during frame rate recording

### User Interface

- Improved how the highlight follows your finger on the LiquidGlass bottom bar
- Updated the buttons and icons on the About screen

### Other

- Fixed stale frame rate readings after Task FPS callbacks stopped
- Reduced background resource use after monitoring stops
- Fixed an issue that could disable real-time notifications when the Daemon restarted
