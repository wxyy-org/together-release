# Together

Together 是一款运行在 Mac 上的本地项目管理与快捷启动工具：把常用脚本、目录、应用、网页和工作流整理成卡片，一键执行并集中查看日志。

> 本仓库（`wxyy-org/together-release`）是 Together 的官方下载与发行仓库，提供最新安装包与历史版本。源码仓库为私有仓库，暂不公开。

## 功能亮点

- **Groups 卡片式快捷启动**：按项目分组管理按钮卡片，拖拽排序、分区标签、归档与搜索一应俱全；支持内置执行脚本并实时查看日志与退出状态，也可在外部 Terminal / Ghostty 终端运行。
- **丰富的动作类型**：一个按钮可打开网页、文件/文件夹/编辑器、本机应用，执行 Shell 脚本或 HTTP 请求，也可串联多个步骤组成工作流。
- **禅道（Zentao）Bug 工作区**：支持配置多台禅道服务器，按“未解决 / 已解决”查看指派给自己的 Bug 并直达原页面；登录 Token 只保存在内存中，不写入本地数据库。
- **Apps 与 Icons 个性化管理**：自动扫描本机应用，为不同动作类型指定默认打开方式或终端；支持上传自定义 SVG / 图片图标装扮分组与卡片。
- **顺手的细节体验**：中英文界面（默认跟随系统）、深浅色外观与字号调节、卡片与分组拖拽排序、积分（Money）激励统计。

## 系统要求

- **macOS 14.0（Sonoma）或更高版本**
- **Apple Silicon（M 系列芯片，arm64）Mac**

## 下载与安装

1. 在 [Releases 页面](https://github.com/wxyy-org/together-release/releases/latest) 下载最新版本的附件 **`Together.dmg`**（注意不是源码压缩包）。
2. 双击打开 `Together.dmg`。
3. 在弹出的窗口中，把 **`Together.app`** 图标**拖拽到旁边的 `Applications` 文件夹**即可完成安装（本 DMG 为拖拽安装，无需双击安装器）。

## 首次打开提示「无法验证开发者」怎么办？

当前版本使用本机 ad-hoc 签名（本地运行签名），未使用 Apple Developer ID 证书公证，因此首次打开可能出现 Gatekeeper 提示。任选一种方式放行（仅需首次设置一次）：

- **方式一（推荐）**：在 Finder 中打开 `/Applications`，找到 **Together**，**右键 → 打开**，在弹窗中确认“打开”。
- **方式二（终端命令）**：在“终端”中执行以下命令清除隔离属性后再打开：

```bash
xattr -cr "/Applications/Together.app"
```

## 应用内自动与手动更新

Together 内置了更新功能（**Settings → Updates**，默认语言为中文时显示为「设置 → 更新」）：

- **自动检查**：默认开启（可在 Updates 页用开关关闭），App 启动时会检查距离上次检查是否已满 **24 小时**，满 24 小时自动静默查询公开仓最新 Release；发现新版本时会弹出提示框供你选择立即安装或稍后处理。
- **手动检查**：点击 **Check for Updates（检查更新）** 按钮立即查询最新版本。
- **一键安装**：检测到新版本后可查看更新说明并点击 **Install Update（安装更新）**。已安装到 `/Applications` 的版本会在原地替换并自动重启；如果你直接从 DMG 运行未放入可写目录，或目录不可写，会引导你打开 Release 页面手动下载安装。更新前 App 会自动校验下载的 DMG 内嵌版本号与 Release 版本一致。

## 数据存放位置

Together 的分组、卡片、动作配置、执行记录等数据统一保存在本机 SQLite 数据库中：

- 数据库路径：`~/Library/Application Support/Together/data.db`
- 自动备份：数据库结构升级或离线导入前，会自动在同目录生成 `data.db.backup-<UTC 时间戳>` 备份文件（权限 0600）。
- 界面偏好（主题、语言、字号、侧边栏状态等）保存在系统 `UserDefaults` 中；禅道登录 Token 仅保存在内存中，重启后需重新登录。

如需卸载，退出 Together 后删除 `/Applications/Together.app` 即可；如需彻底清理本地数据，再删除 `~/Library/Application Support/Together/` 目录（删除前请确认不再需要历史配置与备份）。
