## 变更

> 此版本为预览版，如遇问题请及时通过 TG、邮件、QQ 等方式联系作者反馈

### 帧率记录

- 新增实时心率监测，支持通知栏和帧率悬浮窗
- 新增心率记录，可在 FPS 卡片查看心率记录数据

### 线程分配

- 优化关键线程选择策略，减少不必要的切换
- 修复切出游戏、更换关键线程或关闭实时调度后，原线程仍可能保留实时优先级的问题
- 修复游戏库中 8 个已有预设的游戏未标绿的问题
- 修复首次自动识别游戏可能覆盖手动选择的问题

### 性能调控

- 优化调速器参数页面，更加直观

---

## Changes

> Preview build. Please report issues via Telegram, email, or QQ.

### Frame Rate Recording

- Added real-time heart rate monitoring, with support for notifications and a frame rate floating window
- Added heart rate records; heart rate record data can be viewed in the FPS card

### Thread Allocation

- Reduced unnecessary switches between key threads.
- Leaving a game, changing key threads, or disabling real-time scheduling now restores the original thread priority.
- Fixed missing green preset indicators for 8 games in the library.
- Initial game detection now preserves manual selections.

### Performance Tuning

- Optimized the governor parameter page to make it more intuitive.