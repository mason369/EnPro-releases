# EnPro Releases

EnPro 更新发布仓库。

## 说明

此仓库用于分发 EnPro 的更新包，由 CI/CD 自动维护。

- **update.json** — 增量更新清单（版本号、SHA256、文件列表）
- **delta_*.zip** — 增量更新包（仅包含变更文件）
- **EnPro_*_Windows_x64.zip** — 完整安装包

## 如何使用

应用内置自动更新检查，无需手动操作。也可在 [Releases](https://github.com/mason369/EnPro-releases/releases) 页面手动下载。

## 关于 EnPro

EnPro 是企业级网络设备自动化巡检与管理平台，支持 SSH/SNMP 采集、QA 巡检、性能分析、设备升级等功能。仅支持 Windows x64。
