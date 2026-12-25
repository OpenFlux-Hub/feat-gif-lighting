# OpenFlux GIF Live Lighting Extension

> **OpenFlux Hub** 功能扩展包（Extension SDK v1）— 跨品牌 GIF / 图像实时灯效推流

## 扩展元信息

| 字段 | 值 |
| :--- | :--- |
| 仓库 | `OpenFlux-Hub/feat-gif-lighting` |
| Extension ID | `feat-gif-lighting` |
| 类型 | `feature` |
| SDK API Version | `1` |
| 权限 | `storage`, `blobStorage`, `notify` |
| 依赖能力 | `cap:rgb.live-frame@1` |

## 架构说明

- 纯跨品牌功能扩展，通过 Capability Bus 申请独占灯效流租约并向兼容外设推送实时 RGB 帧。
- 停用或卸载时自动释放租约并恢复外设板载灯光效果，零后台常驻开销。

## 当前状态

> 仓库已完成初始化，待扩展源码与签名包验收后正式推送发布。

## 相关链接

- 主程序底座：[OpenFlux-Hub/openflux-hub](https://github.com/OpenFlux-Hub/openflux-hub)
- 官方扩展索引：[OpenFlux-Hub/extension-registry](https://github.com/OpenFlux-Hub/extension-registry)
- 开源协议：MIT License
