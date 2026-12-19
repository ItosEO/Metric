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

### 其他

- 修复实时功耗读数在切换页面时闪烁的问题
- 优化实时功耗指示器的样式
- 优化刷新率配置 Sheet 样式
- 优化一些细节
- 优化激活页面布局

---

## Changes

> The service API has changed, and support for older versions will be phased out. Please update as soon as possible.

### System Monitor

- System Monitor now shows GPU memory usage and detailed SoC power consumption
- Customize which metrics System Monitor displays under Overlay Manager → Edit

### Frame Rate Recording

- Significantly improved automatic trimming accuracy
- Improved manual trimming and fixed a particularly frustrating bug

### More Features

- Added an “Other” section for checking remaining UFS life, running FSTRIM, adjusting screen brightness, and more
- Added a “Developer tools” section for log dumps, remote debugging, and more
- You can now customize log dump parameters through the graphical interface
- Fixed an issue that prevented switching between overclocked refresh rates on ColorOS
- Fixed a missing loading dialog when opening Developer tools

### User Interface

- Redesigned the icons
- Luminous contour is now off by default
- You can now hide labels on the COUI bottom bar

### Other

- The home screen now shows real-time power consumption
- Refined the look of the real-time power pill
