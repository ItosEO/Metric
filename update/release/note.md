## 变更

> 建议更新，近期存在服务接口更新，后续会停止兼容旧版本

### 帧率记录

- 重构网络记录
```
将「记录延迟」拆分为独立开关 
Root 模式改为基于 eBPF 的被动采集，无需经过 VPN，应该不会被腾讯误封
Shell 模式默认免 VPN 直接记录游戏上下行流量，仅在开启「记录延迟」时启用 VPN
优化网络详情图表显示
```
- 新增过滤 Network 图表
- 新增 ColorOS 记录智慧云加速状态
- 优化图表过滤选择弹窗样式
- 调整 ADFR 为 ExTouch

### 更多功能

- 新增强开智慧云加速（更多功能 - ColorOS 专属），OPPO 这个智慧云加速其实还可以，然后现在就是能把它当做一个正常的加速器用

### 悬浮窗

- 调整悬浮窗比例调节 Sheet 为 COUI-Kit 实现

### UI 界面

- 替换部分图标样式

---

## Changes

> Recommend updating. There have been recent service interface updates, and compatibility with older versions will be discontinued in the future.

### Frame Rate Recording

- Refactored network recording
```
Split "Record Latency" into an independent toggle.
Change Root mode to eBPF-based passive collection, which does not need to go through a VPN and should not be mistakenly blocked by Tencent.
Shell mode records game upstream and downstream traffic directly without a VPN by default, and enables VPN only when "Record Latency" is turned on to optimize the network.
Details charts display.
```
- Added filtering to the Network chart
- Added ColorOS recording of the smart cloud acceleration status
- Optimized the style of the chart filter selection popup
- Adjusted ADFR to ExTouch

### More Features

- Added the option to force-enable Smart Cloud Acceleration (More Features - ColorOS exclusive). OPPO's Smart Cloud Acceleration is actually pretty decent, and now it can be used as a normal accelerator.

### Floating Window

- Adjust the floating window ratio adjustment Sheet to be implemented with COUI-Kit

### UI Interface

- Replace some icon styles