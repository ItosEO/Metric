## 变更

> 服务接口已更新，后续将停止兼容旧版本，建议尽快升级

### NPU 监测

- 新增 NPU 监测，支持部分高通和联发科设备
- 高通支持 HMX、HVX、CDSP 负载及 HMX、CDSP 频率监测
- 联发科支持 MDLA、MVPU 频率监测
- 支持在系统监视器、帧率记录和进程记录中查看
- 帧率记录默认关闭 NPU 采集，开启后可能增加功耗

### 帧率与进程记录

- 帧率记录支持在自动过滤结果的基础上继续手动裁切
- 新增帧率记录详情页图表显示设置记忆功能
- 优化手动裁切的时间轴缩放交互体验
- 大幅优化「暗区突围」的自动过滤效果
- 修复精确采样开启时帧率记录未完整记录硬件指标
- 优化图表滑动选点、指示线跟随和柱状图吸附效果

### 监视器

- 新增迷你监视器自定义显示项目、拖动排序及背景透明度调节功能
- 新增迷你监视器功耗与温度显示选项，支持同时或交替显示
- Shell 模式下系统监视器默认关闭 DDR 频率显示

### 其他

- 在「更多功能 → 其他」中新增触控采样率测试
- 优化上位机连接页顶栏按钮的背景模糊效果
- 统一部分页面底部控件的间距和安全区留白

---

## Changes

> The service API has been updated. Support for older versions will be discontinued. Please update as soon as possible.

### NPU Monitoring

- Added NPU monitoring on select Qualcomm and MediaTek devices
- On Qualcomm devices, you can monitor HMX, HVX, and CDSP usage and track HMX and CDSP frequencies
- On MediaTek devices, you can track MDLA and MVPU frequencies
- View NPU activity in the System Monitor, FPS recordings, and process recordings
- NPU sampling is off by default for FPS recordings. Enabling it may increase power consumption

### FPS and Process Recording

- You can now manually trim FPS recordings after applying the auto filter
- The FPS recording details screen now remembers which charts you choose to display
- Improved timeline zoom gestures when trimming recordings manually
- Significantly improved automatic filtering for Arena Breakout
- Fixed an issue that caused FPS recordings to miss hardware samples when Precise sampling was enabled
- Improved how the chart cursor follows your finger, selects data points, and snaps to bars

### Monitors

- You can now choose what the Mini Monitor shows, drag groups to reorder them, and adjust background transparency
- The Mini Monitor can now show power and temperature together or alternate between them
- The System Monitor now hides DDR frequency by default in Shell mode

### Other

- Added a touch sampling rate test under More Features → Other
- Improved the background blur behind the top bar buttons on the Desktop Connection screen
- Made spacing and safe area padding more consistent for bottom controls across several screens
