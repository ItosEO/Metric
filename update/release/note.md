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
- 修复进入开发者工具页时，加载弹窗丢失

### UI 界面

- 焕新图标设计
- 调整流光轮廓为默认关闭
- 新增 COUI 底栏可关闭标签

### 其他

- 首页新增实时功耗显示
- 优化实时功耗胶囊样式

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
