---
icon: download
---

# 电脑端下载与安装指南（v7.0.31）

> **视频教程**：[安装与激活（约 2 分钟，带配音和字幕）](tutorials.md)

> 当前版本：**v7.0.31**（[更新说明](../getting_started/whats_new_7_0_31.md)）。支持 **Windows 10 / 11（64 位）**、**macOS（Apple 芯片 M1–M4 与 Intel）**；**Linux x64 提供命令行 / MCP 专版**（无图形界面，供 AI Agent 与服务器脚本调用）。
> Windows 提供 **安装版**（推荐，支持软件内一键升级）和 **免安装版**（解压即用）。

---

## 一、官方下载

**请只从官网直链下载**（支持断点续传），并核对 SHA-256。也可在 [官网下载区](https://tg.web3baimao.com/#download) 或官方机器人 [@oxbaimaobot](https://t.me/oxbaimaobot) 获取。

| 系统 | 形式 | 官网直链 | SHA-256 |
| :--- | :--- | :--- | :--- |
| **Windows x64** | 安装版 | [Setup.exe](https://license.web3baimao.com/api/v1/update/files/WhiteCat-TG-Assistant-7.0.31-Setup.exe?v=20261230a) | `cc8ef559a8e7974cea678bc6da02003ca040a34748c25891ff7f26170865ec5b` |
| **Windows x64** | 免安装版 | [Portable.zip](https://license.web3baimao.com/api/v1/update/files/WhiteCat-TG-Assistant-7.0.31-Windows-x64-Portable.zip?v=20261230a) | `532d060aa37db8e1ff2df7826078729cdf85cb9dda70b80f75a7e291d0d9914c` |
| **macOS Apple 芯片（M1–M4）** | dmg | [arm64.dmg](https://license.web3baimao.com/api/v1/update/files/WhiteCat-TG-Assistant-7.0.31-macOS-arm64.dmg?v=20261230a) | `146367a5ea71f5a272ece400c8f66ce08ec63b358d35611495e6baa96d51e9f2` |
| **macOS Intel** | dmg | [x64.dmg](https://license.web3baimao.com/api/v1/update/files/WhiteCat-TG-Assistant-7.0.31-macOS-x64.dmg?v=20261230a) | `2c567d80e7ce8fb2bc8193e4dc69e1fad3e68bf7ce83239c223eb35795b15a00` |
| **Linux x64** | CLI / MCP 专版 tar.gz | [Linux-x64.tar.gz](https://license.web3baimao.com/api/v1/update/files/WhiteCat-TG-Assistant-7.0.31-Linux-x64-Portable.tar.gz?v=20261230a) | `59122fe69f02c69dcfca0a0dca1d3e186ac3d01d7a80a2f5b69d82dfef78fbf3` |

> 校验：Windows 在 PowerShell 执行 `Get-FileHash <文件>`；macOS / Linux 在终端执行 `shasum -a 256 <文件>`，结果应与上表一致。
> 不确定 Mac 芯片？点屏幕左上角苹果菜单 → **关于本机**：显示「芯片 Apple M…」选 arm64，显示「处理器 Intel…」选 x64。

---

## 二、系统要求

- **Windows 10 / 11（64 位）**，需要 Microsoft Edge WebView2 运行库（Windows 11 自带；Windows 10 如提示缺少，安装程序会引导安装）。
- **macOS**：Apple 芯片或 Intel 均可。
- **Linux x64**：适合部署在服务器 / 容器环境中，通过命令行（`whitecat`）或常驻 MCP 服务（`--serve-mcp`）供 AI Agent 调用。
- **网络**：必须联网（激活授权、检查更新都需要）。如果所在网络不能直接访问 Telegram，请先准备可用网络环境，或在软件「代理管理」中为账号配置代理。

---

## 三、Windows

### 方式 A：安装版（推荐）
1. 双击 `WhiteCat-TG-Assistant-7.0.31-Setup.exe`（安装向导支持简体 / 繁体中文）；
2. 若出现蓝色的「Windows 已保护你的电脑」→ 点 **「更多信息」→「仍要运行」**；
3. 一路「下一步」，安装完成后从开始菜单或桌面启动「WhiteCat v7」。

安装版默认装在 `%LOCALAPPDATA%\WhiteCat v7`，不需要管理员权限。

### 方式 B：免安装版
1. 把 `WhiteCat-TG-Assistant-7.0.31-Windows-x64-Portable.zip` 解压到任意位置（建议非系统盘、路径尽量短）；
2. 双击文件夹里的 `WhiteCat v7.exe`；**同目录的 `whitecat-engine.exe` 是核心引擎，不要删除或移走**；
3. 升级时下载新版压缩包，退出旧版后整体替换文件夹（账号数据在独立数据目录里，不受影响）。

### 遇到启动拦截怎么办？
- 程序启动失败会弹窗说明原因，并把诊断信息写入 `%APPDATA%\WhiteCat\startup_crash.log`，可将此文件发给客服 [@oxbaimao](https://t.me/oxbaimao)。
- 若安全软件误拦了 `whitecat-engine.exe`：在隔离区选择「恢复 / 信任」，将安装目录 `%LOCALAPPDATA%\WhiteCat v7` 加入白名单，然后重新运行安装包覆盖安装。
- 若提示 WebView2 初始化失败：安装或修复 Microsoft Edge WebView2 Runtime 并更新显卡驱动后重启。

---

## 四、macOS

1. 双击下载的 `.dmg`，把 **WhiteCat v7** 拖进「应用程序」；
2. 首次打开若被系统拦截：
   - **macOS 15 及更新**：先双击一次 → **系统设置 → 隐私与安全性** → 往下拉 → 点 **「仍要打开」**；
   - **macOS 14 及更早**：在「应用程序」里 **右键 → 打开 → 打开**。
3. 若仍提示「已损坏，无法打开」，在「终端（Terminal）」执行下面这一行后再打开：
   `xattr -cr "/Applications/WhiteCat v7.app"`
   **请勿自行对应用重新签名（尤其不要加 `--deep`）**，否则内置引擎完整性校验会拒绝启动。

---

## 五、Linux（CLI / MCP 专版）

Linux 包内置无界面加固引擎，提供命令行（`whitecat`）和标准 MCP 服务（`--stdio` / `--serve-mcp`）：

```bash
./whitecat-engine --version
./whitecat-engine --agent-setup --license-key <卡密>   # 自检 / 激活
./whitecat-engine --serve-mcp                            # 启动常驻 MCP 服务（本机 CLI 自动接入）
./whitecat cli call tg_list_accounts --json              # 命令行调用（默认只读）
```

> 外部 AI Agent 与命令行模式需要正式付费卡密。

---

## 六、数据目录与无损升级

- 账号 Session、规则配置等数据全部保存在本机独立目录中，**不会上传**：
  - Windows：`%LOCALAPPDATA%\WhiteCat\TG自动获客助手`
  - macOS：`~/Library/Application Support/WhiteCat/TG自动获客助手`
  - Linux：`~/.local/share/whitecat/tg-auto-acquisition`
- 数据目录与安装目录完全分离：**升级、重装、覆盖安装均保留全部账号、任务与授权**。
- 在桌面端主界面点击顶栏金色 **「发现新版」**（或在「系统设置」点「检查更新」），安装包经 **数字签名 + SHA-256 双重校验** 后自动引导升级。

---

## 七、下一步

安装好之后请阅读：[**试用、购买与激活（卡密 / 收银台）**](activation_and_trial.md)。

---

<p align="center">
  <a href="goals.md">⬅️ 上一篇：按目标找功能</a> | <a href="activation_and_trial.md">下一篇：试用、购买与激活 ➡️</a>
</p>
