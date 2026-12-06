## 变更

> 建议更新，近期存在服务接口更新，后续会停止兼容旧版本

### 帧率记录

- 新增基于 BLE 心率广播的心率记录（功能-帧率记录-右上角）
- 新增帧率悬浮窗与通知支持显示实时心率数据
- 修复超长时间记录可能出现应用异常崩溃

### 线程分配

- 新增基于 eBPF 的线程分配增强
- 修复 Oiface 状态检测异常
- 优化关键线程选择策略，减少不必要的切换
- 修复切出游戏、更换关键线程或关闭实时调度后，原线程仍可能保留实时优先级的问题
- 修复游戏库中 8 个已有预设的游戏未标绿的问题
- 修复首次自动识别游戏可能覆盖手动选择的问题

### 性能调控

- 新增 CPUSET、 CPU/GPU 频率、调速器 锁定及开机自启动

### UI 界面

- 优化主题设置页面的一些逻辑
- 调整一些图标

### 其他

- 优化日志输出，减少不必要的日志打印

---

## Changes

> Recommend updating. There have been recent service interface updates, and compatibility with older versions will be discontinued in the future.

### Frame Rate Recording

- Added heart rate recording based on BLE heart rate broadcast (Features - Frame Rate Recording - top right corner)
- Added support for the frame rate floating window and notifications to display real-time heart rate data
- Fixed a crash that could occur during very long recordings.

### Thread Allocation

- Added eBPF support for thread allocation.
- Fixed Oiface status detection.
- Reduced unnecessary switches between key threads.
- Leaving a game, changing key threads, or disabling real-time scheduling now restores the original thread priority.
- Fixed missing green preset indicators for 8 games in the library.
- Initial game detection now preserves manual selections.

### Performance Tuning

- Added locking and apply-on-boot support for cpusets, CPU/GPU frequencies, and governors.

### UI

- Improved theme settings behavior.
- Updated several icons.

### Other

- Reduced unnecessary logging.