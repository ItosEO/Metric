## 变更

> 建议更新，近期存在服务接口更新，后续会停止兼容旧版本

### 帧率记录

- 新增 SFDrop 采集，替代 Discard
  SFDrop 为估算数据，指游戏已提交但被 SurfaceFliger 丢弃的帧
  OriginOS 默认开启，其他设备需在帧率记录-右上角设置手动开启
  非 ROOT 默认因权限问题仍使用之前的 Discard 监测逻辑
- 优化详情页智慧云加速状态显示逻辑

---

## Changes

> Recommend updating, recent service interface updates have been introduced, and compatibility with older versions will be discontinued in the future.

### Frame Rate Recording

- Added SFDrop collection, replacing Discard
  SFDrop is estimated data, referring to frames submitted by the game but dropped by SurfaceFlinger
  Enabled by default on OriginOS; on other devices, it needs to be manually enabled in Frame Rate Recording - Settings in the top right corner
  Non-ROOT devices default to using the previous Discard monitoring logic due to permission issues
- Optimized the display logic of the Smart Cloud Acceleration status on the details page