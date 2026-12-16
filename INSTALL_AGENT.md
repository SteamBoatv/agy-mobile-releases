# Antigravity Mobile Agent 安装 / 更新 / 卸载指引

本文档供 Antigravity、Claude Code、Codex 等可执行本地命令的 AI Agent 阅读并自动执行安装、更新与卸载。

## 核心原则

1. **零管理员权限、零 `npm install`**：优先使用本机 `Node.js >= 22.13`，未安装时自动复用 Antigravity 客户端自带的 `agy-node`，直接使用 Release ZIP 中的预构建产物。
2. **禁止破坏用户环境**：绝不修改其他插件、`userSettings`、账号凭证、聊天记录与工作区；绝不强杀正在运行中的 Antigravity 主客户端。
3. **升级不丢配置**：所有个人密钥、自定义云服务器地址、上传历史均独立保存在 `~/.gemini/antigravity/plugin_data/agy-mobile/`，安装或覆盖升级不会覆盖该目录。

---

## 一、安装或更新电脑端插件

1. 从官方成品发布页获取最新 Release 资产信息：
   - API：`https://api.github.com/repos/SteamBoatv/agy-mobile-releases/releases/latest`
   - 页面：`https://github.com/SteamBoatv/agy-mobile-releases/releases/latest`
   - 下载其中的电脑端插件包 `agy-mobile-v*.zip` 到系统临时目录并解压。
   - 核对解压目录内存在 `plugin.json`（`"name": "agy-mobile"`）与 `install.ps1` / `install.sh`。
2. 调用统一安装入口：
   - **Windows (PowerShell)**：
     ```powershell
     powershell -NoProfile -ExecutionPolicy Bypass -File .\install.ps1
     ```
   - **macOS / Linux**：
     ```sh
     sh ./install.sh
     ```
3. 检查退出码为 `0`，并核对安装收据已写入：
   - Windows：`%USERPROFILE%\.gemini\config\plugins\agy-mobile\.agy-install.json`
   - macOS / Linux：`~/.gemini/config/plugins/agy-mobile/.agy-install.json`
4. 清理临时压缩包与解压目录，向用户报告已安装版本号，并**温和提醒用户稍后重启一次 Antigravity 桌面端**；重启后左侧栏会出现 **`Antigravity Mobile`** 控制中心，可扫码绑定 Android 手机（手机需安装同 Release 下的 `Antigravity-Mobile-v*-universal.apk`）。

---

## 二、卸载电脑端插件

1. 在已安装或解压目录中运行统一卸载脚本：
   - **彻底卸载（移除插件与全部数据）**：
     - Windows：`powershell -NoProfile -ExecutionPolicy Bypass -File .\uninstall.ps1`
     - macOS / Linux：`sh ./uninstall.sh`
   - **仅卸载插件但保留个人配对与服务器设置**：追加 `--keep-settings`
   - 如找不到原解压目录，可先查看 `%USERPROFILE%\.gemini\config\plugins\agy-mobile\scripts\uninstall.mjs`（macOS/Linux 在 `~/.gemini/config/plugins/agy-mobile/scripts/uninstall.mjs`）并在临时目录中用 Node 调用它，传入 `--keep-settings`（如需保留配置）。
2. 向用户确认卸载结果；如有被客户端占用的残留目录，提示重启 Antigravity 后删除即可。
