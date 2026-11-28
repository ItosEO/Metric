## 变更

> 建议更新，本次存在服务接口更新，后续会停止兼容

### 温度监视器
- 新增 Camera 温度监测

### 悬浮窗
- 调整悬浮窗模糊逻辑，静置一段时间后会关闭模糊以减小开销
- 调整进程监视器为实心，优化分段选择器样式
- 修复开启无障碍叠加层后，更新软件导致悬浮窗无法使用

### 线程分配
- 优化 HyperOS 上的线程分配策略

### UI 界面
- 调整帧率记录列表页底部小白条沉浸逻辑

### 其他
- 优化后台保活策略
- 优化部分页面交互问题
- 修复错误的日志输出等级

---

## Changes

> Update recommended; this release includes service interface updates, and backward compatibility will be discontinued in the future.

### Temperature Monitor
- Added Camera temperature monitoring

### Floating Window
- Adjusted the floating window blur logic; blur will be disabled after being idle for a period of time to reduce overhead
- Changed the process monitor to solid and optimized the segmented selector style
- Fixed an issue where the floating window became unusable after updating the software when the accessibility overlay was enabled

### Thread Allocation
- Optimized the thread allocation strategy on HyperOS

### UI Interface
- Adjusted the immersive logic for the bottom navigation bar on the frame rate record list page

### Other
- Optimized the background keep-alive strategy
- Optimize interaction issues on some pages
- Fixed incorrect log output levels