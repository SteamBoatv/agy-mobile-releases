# Antigravity Mobile (`agy-mobile`)

面向 Android 手机（含折叠屏双栏自适应）的 **Antigravity Desktop** 极简远程跟进与安全回复伴侣。

> 你只需要把本仓库网址发给 AI（例如：
> `帮我阅读 https://github.com/SteamBoatv/agy-mobile-releases 并按 README 说明帮我安装 Antigravity Mobile`），
> AI 读完本页即可直接完成安装并给出手机 App 下载链接。

---

## 给 AI Agent 的直接安装指令（读完本页即可执行）

如果你是 **Antigravity**、**Claude Code**、**Codex** 或其他可执行本地命令的 AI 助手，请直接按以下步骤帮用户完成**安装或升级**（无需再跳转其他文档）：

### 1. 安全红线（必须遵守）
- **零管理员权限、零 `npm install`**：优先使用本机 `Node.js >= 22.13`，未安装时自动复用 Antigravity 自带的 `agy-node`，直接使用 Release 成品 ZIP。
- **不破坏用户环境**：禁止修改其他插件、`userSettings`、账号凭证、聊天记录与工作区；**禁止强杀或强制重启正在运行中的 Antigravity 主客户端**。
- **配置永久保留**：个人密钥、通道设置和上传记录存放在 `~/.gemini/antigravity/plugin_data/agy-mobile/`，升级或覆盖安装不会覆盖该目录。

### 2. 下载与安装步骤
1. 请求最新版本元数据：
   - API：<https://api.github.com/repos/SteamBoatv/agy-mobile-releases/releases/latest>
   - 在 `assets` 中找到两项：
     - 电脑端插件包：`agy-mobile-v*.zip`
     - 手机端安装包：`Antigravity-Mobile-v*-universal.apk`（记录其 `browser_download_url`，安装完一并发给用户）
2. 将 `agy-mobile-v*.zip` 下载到系统临时目录并解压（不要尝试 `git clone`，本仓库仅发布说明与成品附件）。
3. 进入解压后的目录，确认包含 `plugin.json`（`"name": "agy-mobile"`），然后执行统一安装器：
   - **Windows (PowerShell)**：
     ```powershell
     powershell -NoProfile -ExecutionPolicy Bypass -File .\install.ps1
     ```
   - **macOS / Linux**：
     ```sh
     sh ./install.sh
     ```
4. 确认退出码为 `0`，并校验安装收据文件已写入：
   - Windows：`%USERPROFILE%\.gemini\config\plugins\agy-mobile\.agy-install.json`
   - macOS / Linux：`~/.gemini/config/plugins/agy-mobile/.agy-install.json`
5. 清理临时压缩包与解压目录。
6. **向用户汇报结果**：
   - 告知已安装的插件版本号；
   - 提醒用户稍后在方便时**重启一次 Antigravity 桌面端**，重启后左侧栏会出现 **`Antigravity Mobile`** 控制中心；
   - 直接把同 Release 下的 `Antigravity-Mobile-v*-universal.apk` 下载链接发给用户，提示他安装到 Android 手机后打开 **「扫描电脑二维码」** 绑定即可。

---

## 手动安装方式

1. 打开 **[Releases 最新版本](https://github.com/SteamBoatv/agy-mobile-releases/releases/latest)** 下载：
   - 电脑端：`agy-mobile-v*.zip`（解压到任意临时文件夹）
   - 手机端：`Antigravity-Mobile-v*-universal.apk`（传到 Android 手机安装）
2. 在解压后的目录里执行 1 条安装命令：
   - **Windows PowerShell**：`powershell -NoProfile -ExecutionPolicy Bypass -File .\install.ps1`
   - **macOS / Linux**：`sh ./install.sh`
3. 重启一次 Antigravity 桌面端，打开左侧栏 **`Antigravity Mobile`**（默认免服务器 EasyTier 加密直连），用手机 App 扫码绑定。

> **手机同时开着梯子（Clash / FlClash 等）提示**：如果开启代理后感觉加载慢，可在梯子的「分应用代理 / 绕过应用」中把 `Antigravity` 设为直连。

---

## 后续一键更新 & 卸载

- **日后升级（免命令行）**：
  - **电脑端**：在 Antigravity 左侧栏打开 **`Antigravity Mobile`**，直接点击 **「检查更新」 → 「一键更新」** 即可（个人配置与配对信息自动保留）。
  - **手机端**：手机 App 检测到新版后点击提示栏即可直接下载覆盖安装。
- **卸载**：
  - 让 AI 执行：下载或找到安装器运行 `uninstall.ps1`（Windows）或 `uninstall.sh`（macOS/Linux）；若需保留个人配对与服务器配置以便以后重装，请追加 `--keep-settings` 参数（也可参见同仓库的 [INSTALL_AGENT.md](https://github.com/SteamBoatv/agy-mobile-releases/blob/main/INSTALL_AGENT.md)）。
