## 变更

> 服务接口已更新，后续将停止兼容旧版本，建议尽快升级

### 帧率与进程记录

- 新增呈现延迟（PT）曲线，可在 FrameTime 图中查看
- 呈现延迟可以一定程度反映画面显示延迟，可以配合 SFDrop 观察丢帧与呈现延迟之间的关系
- 这仅是完整触控延迟的一部分，并不代表真实的触控响应速度
- 新增各 CPU 簇的调速器记录（仅 Root）
- 优化帧率与进程记录逻辑，解决少数情况下记录异常

### 实时通知与后台运行

- 移除 App 实时通知对无障碍服务的依赖
- 新增实时通知「兼容模式」，通知停止更新时可尝试开启
- 调整一些内部逻辑
- 不建议开启无障碍叠加层，这会带来额外的性能开销

### 性能调控

- 修复 CPU、GPU 频率和 CPU 调速器锁定失效的问题
- 修复解除锁定后部分节点权限未恢复的问题
- 优化锁定图标，区分已生效和待确认两种状态

### 其他

- 优化采样逻辑，降低开销
- 将「第三方调度」更名为「第三方调度接管」
- 新增官方网站入口，可在「关于」页面访问
- 更新使用手册内容

---

## Changes

> The service API has been updated. Support for older versions will be discontinued. Please update as soon as possible.

### FPS and Process Recording

- Added a presentation latency (PT) curve to the Frametime chart
- Compare PT with SFDrop to see how dropped frames relate to the delay between a frame being ready and appearing on screen
- PT measures only part of total touch latency and cannot indicate overall touch responsiveness on its own
- Added CPU governor tracking for each cluster (Root only)
- Fixed rare issues with FPS and process recording

### Live Notifications and Background Activity

- Removed the accessibility service requirement for live notifications
- Try the new Compatibility mode if the live notification stops updating
- Made minor internal adjustments
- We recommend leaving the Accessibility overlay off because it adds performance overhead

### Performance Tuning

- Fixed cases where CPU and GPU frequency locks or CPU governor locks stopped working
- Fixed an issue that left some system files with incorrect permissions after unlocking
- Updated lock icons to distinguish confirmed locks from those awaiting confirmation

### Other

- Optimized sampling to reduce overhead
- Renamed “Third-party scheduler” to “Third-party scheduler control”
- Added a link to the official website on the About page
- Updated the user manual
