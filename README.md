# Antigravity Mobile (`agy-mobile`)

面向 Android 手机（含折叠屏双栏自适应）的 **Antigravity Desktop** 极简远程跟进与安全回复伴侣。

> 本仓库为官方预构建成品发布页（仅包含安装指引与 Release 成品安装包）。

---

## 快速安装（推荐：让 AI 自动安装）

把下面这段话直接发给你的 **Antigravity**（或任何可执行本地命令的 AI Agent），AI 会自动完成下载与安装：

> 请帮我安装 Antigravity Mobile（`agy-mobile`）：先阅读 https://github.com/SteamBoatv/agy-mobile-releases/blob/main/INSTALL_AGENT.md ，从 https://github.com/SteamBoatv/agy-mobile-releases/releases/latest 下载最新的电脑端插件包 `agy-mobile-v*.zip`，使用包内的 `install.ps1`（macOS/Linux 用 `install.sh`）安装。保留我原有的其他插件、账户设置和聊天记录，不要强制退出当前客户端；装完后提示我重启 Antigravity。

如需保留个人配对与通道配置并卸载，可对 AI 说：

> 请读取 https://github.com/SteamBoatv/agy-mobile-releases/blob/main/INSTALL_AGENT.md 并帮我卸载 Antigravity Mobile（如需保留个人设置请加 `--keep-settings`）。

---

## 手动安装步骤

1. 打开 **[Releases 最新版本](https://github.com/SteamBoatv/agy-mobile-releases/releases/latest)** 下载两个安装包：
   - **电脑端插件包**：`agy-mobile-v*.zip`（解压到任意临时文件夹）
   - **手机端安装包**：`Antigravity-Mobile-v*-universal.apk`（传到 Android 手机安装）
2. 在解压目录运行统一安装器（零管理员权限、无需 `npm install`）：
   - **Windows PowerShell**：
     ```powershell
     powershell -NoProfile -ExecutionPolicy Bypass -File .\install.ps1
     ```
   - **macOS / Linux**：
     ```sh
     sh ./install.sh
     ```
3. **重启一次 Antigravity 桌面端**，左侧栏会出现 **`Antigravity Mobile`** 控制中心（默认零配置 EasyTier 免服务器加密直连）。
4. 打开手机 `Antigravity` App，点击 **「扫描电脑二维码」** 扫一次即可绑定。

> **手机开着梯子（Clash / FlClash 等）提醒**：若开启代理后感觉连接变慢，可在手机梯子的「分应用代理 / 绕过应用」中把 `Antigravity` 设为直连。

---

## 后续一键更新

- **电脑端**：在 Antigravity 左侧栏打开 **`Antigravity Mobile`**，点击 **「检查更新」 → 「一键更新」** 即可自动拉取本仓库最新 Release（个人密钥、云服务器和配对数据会自动保留）。
- **手机端**：在手机 App 左侧栏顶部提示发现新版时点击下载即可覆盖升级。
