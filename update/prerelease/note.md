## 变更

> 此版本为预览版，如遇问题请及时通过 TG、邮件、QQ 等方式联系作者反馈

### 帧率记录
- 新增基于 BLE 心率广播的心率记录
- 修复超长时间记录可能出现应用异常崩溃

### 线程分配
- 新增基于 eBPF 的线程分配增强
- 修复 Oiface 状态检测异常

### 性能调控
- 新增 CPUSET、 CPU/GPU 频率、调速器 锁定及开机自启动

### UI 界面
- 优化主题设置页面的一些逻辑
- 调整一些图标

### 其他
- 优化日志输出，减少不必要的日志打印

---

## Changes

> This is a preview version. If you encounter any issues, please contact the author via TG, email, QQ, etc. to provide feedback.

### Frame Rate Recording
- Fixed potential application crashes during extremely long recording sessions

### Thread Allocation
- Added eBPF-based thread allocation enhancement
- Fixed abnormal Oiface status detection

### Performance Tuning
- Added CPUSET, CPU/GPU frequency, governor locking, and auto-start on boot

### UI Interface
- Optimized some logic on the theme settings page

### Others
- Optimized log output to reduce unnecessary log printing