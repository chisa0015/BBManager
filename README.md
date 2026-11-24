# BB管理调度中心

本私有仓库用于分发 Windows 安装包。

## 1.0.0

此安装包基于原始 1.0.0 对应源码，仅追加「检查更新」按钮。版本号保持 1.0.0；不包含主开发目录中尚未发布的新功能与修复。

在 [Releases](https://github.com/chisa0015/BBManager/releases/latest) 下载 `BBManager-1.0.0-Setup.exe`，并使用 `SHA256.txt` 校验。

仓库为私有，查看和下载需要相应 GitHub 访问权限。检查更新仅查询发布元数据并提供发布页入口；未授权或联网失败时会说明无法确认最新版本。可在启动前设置拥有此仓库 Contents 只读权限的 `BBMANAGER_GITHUB_TOKEN` 环境变量；程序不会保存或内置个人令牌。

安装目录附 AGPL-3.0 许可、第三方许可说明及对应源码 `BBManager-1.0.0-Source.zip`。安装包不包含制作电脑的账号、认证、任务或备份数据。
