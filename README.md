# 私人董事会 · Executive Thinking Room — 公开分发与自动更新频道

本仓库仅用于分发 **私人董事会（Executive Thinking Room）** 的 Windows 安装包与自动增量更新补丁（不含源码），使本机应用无需配置 GitHub Token 即可自动检查并拉取增量更新。

## 安装方式（Windows x64）

前往右侧 **[Releases](https://github.com/mmlong818/executive-thinking-room-releases/releases/latest)** 下载：
- **`ExecutiveThinkingRoom-Setup-win-x64.exe`**（推荐）：标准安装向导，免管理员 UAC，自动创建桌面与开始菜单快捷方式，覆盖升级绝不覆盖 `.env` 与 `data\` 本地记忆库。
- **`executive-thinking-room-win-x64.zip`**：免安装便携压缩包。

## 自动增量更新

应用默认连接本公开仓库，日常代码与界面升级仅需自动下载约 **1 MB** 的 `app-patch-win-x64.zip`（SHA-256 校验 + 失败自动回滚），无需任何额外配置。
