## 变更

> 服务接口已更新，后续将停止兼容旧版本，建议尽快升级

### 帧率、进程记录

- 新增对于线程等待时间占比(Wait)、Pcount 记录
- 新增线程滑动选点
- 新增未激活的状态下查看历史记录
- 支持在帧率记录设置切换为帧时间序列的 low 帧算法
- 新增导入和导出记录文件

### 监视器

- 优化系统监视器编辑页
- 新增第三方调度模式快捷切换

### 应用管理

- 新增长按提取 APK Item 或 FAB 可直接一键分享

### 第三方调度管理

- 应用户要求，做了这个功能
- 新增接管第三方调度（如 FAS-RS、Uperf 等）模式切换功能，可自定义应用模式切换
- 感谢 Scene 引领的调度控制接口

### 线程分配

- 优化自适应分配逻辑，更好的识别负载变化
- 限制一些广告 SDK 线程

### UI 界面

- 优化帧率记录设置 Sheet
- 修复实时功耗读数在切换页面时闪烁的问题
- 优化实时功耗指示器的样式
- 优化刷新率配置 Sheet 样式
- 优化一些细节
- 优化激活页面布局

### 其他

- 新增取消订单

---

## Changes

> The service API has changed, and support for older versions will be phased out. Please update as soon as possible.

### FPS and Process Recording

- Record each thread’s CPU wait time percentage (Wait) and scheduling count (Pcount)
- Drag across a thread chart to select a data point
- View your recording history without activating Metric
- In FPS recording settings, you can now choose to calculate FPS lows from frame times
- Import and export recording files

### Monitor

- Improved the system monitor editor
- Added a shortcut for switching third-party scheduler modes

### App Management

- Long-press “Extract APK” or the floating action button to share APKs directly

### Third-Party Scheduler Management

- Added this feature at users’ request
- Metric can now switch modes for third-party schedulers such as FAS-RS and Uperf, with custom settings for each app
- Thanks to Scene for pioneering the scheduler control interface

### Thread Allocation

- Improved adaptive thread allocation to better detect changes in workload
- Restricted some threads used by ad SDKs

### User Interface

- Improved the FPS recording settings sheet
- Fixed an issue that caused real-time power readings to flicker when switching pages
- Refined the appearance of the real-time power indicator
- Refined the layout of the refresh rate settings sheet
- Polished several UI details
- Improved the layout of the activation screen

### Other

- Added a “Cancel payment” button for pending orders
