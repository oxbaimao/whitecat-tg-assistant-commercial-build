---
icon: download
---


# 电脑端下载与安装指南（v7.0）

> **视频教程**：[安装与激活（约 2 分钟，带配音和字幕）](tutorials.md)

> 当前版本：**v7.0.10**（[更新说明](whats_new_7_0_10.md)）。支持 **Windows 10 / 11（64 位）**、**macOS（Apple 芯片 M1–M4 与 Intel）**；**Linux x64 提供 MCP 专版**（无图形界面，供 AI Agent 调用）。
> Windows 提供 **安装版**（推荐，支持软件内一键升级）和 **免安装版**（解压即用）。

---

## 一、官方下载

**请只从官网直链下载**（国内访问更稳，支持断点续传），并核对 SHA-256。也可在 [官网下载区](https://tg.web3baimao.com/#download) 或官方机器人 [@oxbaimaobot](https://t.me/oxbaimaobot) 获取。

| 系统 | 形式 | 官网直链 | SHA-256 |
| :--- | :--- | :--- | :--- |
| **Windows x64** | 安装版 | [Setup.exe](https://license.web3baimao.com/api/v1/update/files/WhiteCat-TG-Assistant-7.0.10-Setup.exe?v=20261208a) | `7d8cfeeff93e4ebd06cc302558e2ca08e150e69508d10a6bb2fc9f1fdbea9b5c` |
| **Windows x64** | 免安装版 | [Portable.zip](https://license.web3baimao.com/api/v1/update/files/WhiteCat-TG-Assistant-7.0.10-Windows-x64-Portable.zip?v=20261208a) | `f8d73807a59b8eea56a2e365f02f1f3957c17ff7caf0a08d45e7ec612aee2bbd` |
| **macOS Apple 芯片（M1–M4）** | dmg | [arm64.dmg](https://license.web3baimao.com/api/v1/update/files/WhiteCat-TG-Assistant-7.0.10-macOS-arm64.dmg?v=20261208a) | `e811ad8511c8f2a30408a93f58cb25276e2defd5f99190fe115ea1e287bf2be4` |
| **macOS Intel** | dmg | [x64.dmg](https://license.web3baimao.com/api/v1/update/files/WhiteCat-TG-Assistant-7.0.10-macOS-x64.dmg?v=20261208a) | `a1a16a42bf154d6190f8df232d95ac6f0b91567c2a0373a6cf8bf3c584a6ebfd` |
| **Linux x64** | MCP 专版 tar.gz | [Linux-x64.tar.gz](https://license.web3baimao.com/api/v1/update/files/WhiteCat-TG-Assistant-7.0.10-Linux-x64-Portable.tar.gz?v=20261208a) | `e03498d0496cd5e8796986e784b4050a92ac8b8662c0f6c408e36dc3f0959954` |

> 校验：Windows 在 PowerShell 执行 `Get-FileHash <文件>`；macOS / Linux 在终端执行 `shasum -a 256 <文件>`，结果应与上表一致。
> 不确定 Mac 芯片？点屏幕左上角苹果菜单 → **关于本机**：显示「芯片 Apple M…」选 arm64，显示「处理器 Intel…」选 x64。

---

## 二、系统要求

- **Windows 10 / 11（64 位）**，需要 Microsoft Edge WebView2 运行库（Windows 11 自带；Windows 10 如提示缺少，安装程序会引导安装）。
- **macOS**：Apple 芯片或 Intel 均可。
- **网络**：必须联网（激活授权、检查更新都需要）。软件通过 Telegram 官方网络工作，如果你所在网络不能直接访问 Telegram，请先准备可用的网络环境，或在软件里给账号配置代理。

---

## 三、Windows

### 方式 A：安装版（推荐）
1. 双击 `WhiteCat-TG-Assistant-7.0.10-Setup.exe`（安装向导支持简体 / 繁体中文）；
2. 如果出现蓝色的「Windows 已保护你的电脑」→ 点 **「更多信息」→「仍要运行」**（见下方说明）；
3. 一路「下一步」，安装完成后从开始菜单或桌面启动「WhiteCat v7」。

安装版默认装在 `%LOCALAPPDATA%\WhiteCat v7`（在资源管理器地址栏粘贴回车即可打开），不需要管理员权限。

### 方式 B：免安装版
1. 把 `…Windows-x64-Portable.zip` 解压到任意位置（建议非系统盘、路径尽量短）；
2. 双击文件夹里的 `WhiteCat v7.exe`；**同目录的 `whitecat-engine.exe` 是核心引擎，不要删除或移走**；
3. 免安装版不能在软件内自动覆盖升级：有新版本时请下载新的压缩包，退出旧版后整体替换文件夹（账号数据不在这个文件夹里，不受影响）。

### 为什么会弹出「Windows 已保护你的电脑」？
软件目前**没有购买微软的代码签名证书**，Windows 会对「还没见过的新软件」做一次提醒，**不代表有病毒**。每个新版本第一次运行时可能再出现一次，做法相同。

### 打开就闪退 / 提示「核心引擎组件缺失或被安全软件拦截」
- 7.0.3 起，程序启动失败会**弹窗说明原因**，并把详细信息写入 `%APPDATA%\WhiteCat\startup_crash.log`（地址栏粘贴回车即可打开所在文件夹），请把这个文件发给客服。
- **被杀毒软件拦截**（360 / 火绒 / Windows 安全中心等）：在杀毒软件的隔离区里「恢复 / 信任」`whitecat-engine.exe`，把安装目录 `%LOCALAPPDATA%\WhiteCat v7` 加入白名单，然后重新运行安装包覆盖安装。
- **提示 WebView2 初始化失败**：安装或修复 Microsoft Edge WebView2 Runtime，并更新显卡驱动（双显卡笔记本请核显、独显驱动都更新），重启电脑后再试。
- 7.0.2 及更早版本在部分 Windows 11 双显卡笔记本上会无提示闪退，**请升级到最新版（7.0.10）**。

---

## 四、macOS

1. 双击下载的 `.dmg`，把 **WhiteCat v7** 拖进「应用程序」；
2. 软件没有做 Apple 公证，第一次打开会被拦：
   - **macOS 15 及更新**：先双击一次（会被拦）→ **系统设置 → 隐私与安全性** → 往下拉 → 点 **「仍要打开」** → 输入开机密码；
   - **macOS 14 及更早**：在「应用程序」里 **右键（或按住 Control 点按）→ 打开 → 打开**。
3. 点了「仍要打开」仍被拦截、提示「已损坏，无法打开」或「Security policy would not allow process」：打开「终端（Terminal）」，粘贴执行下面这一行后再打开：
   `xattr -cr "/Applications/WhiteCat v7.app"`
   **只执行这一行即可，切勿自行对应用重新签名（尤其不要加 `--deep`）**，否则内置引擎的完整性校验会失败、程序将拒绝启动。
4. 7.0.4 起，安装盘里附有一份 **《Mac首次打开必读.txt》**，步骤与上面一致；程序如果因其他原因打不开，会**弹窗用中文说明原因**并记录诊断日志，发给客服即可。

---

## 五、Linux（MCP 专版）

Linux 包是**没有图形界面的加固引擎**，供 Claude / Cursor 等 AI Agent 通过 MCP 调用。解压后按包内 `README.txt` 操作，例如：

```bash
./whitecat-engine --version
./whitecat-engine --agent-setup --license-key <卡密>   # 自检 / 激活
./whitecat-engine --stdio                                # 以 stdio 方式提供 MCP
```

> Linux / 外部 Agent 宿主没有免费体验，需要正式卡密（含尝鲜卡）。

---

## 六、数据放在哪里？卸载会删数据吗？

- 账号 Session、配置等数据只保存在你自己的电脑上，**不上传**：
  - Windows：`%LOCALAPPDATA%\WhiteCat\TG自动获客助手`
  - macOS：`~/Library/Application Support/WhiteCat/TG自动获客助手`
  - Linux：`~/.local/share/whitecat/tg-auto-acquisition`
- 数据目录和安装目录是分开的：**升级软件、卸载软件、删除免安装文件夹，都不会删除账号数据**。想彻底清除请手动删除该文件夹，删之前先备份。
- Session 文件相当于账号登录凭证，请勿发给他人。

---

## 七、软件更新

进入主界面后软件会静默检查更新，顶栏出现金色「发现新版」提示；也可以在「系统设置」里手动点「检查更新」。新版安装包下载后会经过 **数字签名 + SHA-256 双重校验**。

- **Windows 安装版（7.0.3 起）**：点「立即重启完成升级」→ 软件先等后台引擎安全退出 → 自动静默安装新版 → 重新打开。安装失败会弹窗说明原因和安装包位置。
- **Windows 免安装版**：会提示你手动处理（运行安装包，或下载新的压缩包整体替换文件夹），不会自动覆盖。
- **macOS**：会打开新版安装镜像，把新版拖入「应用程序」替换即可。
- ⚠️ **从 7.0.1 / 7.0.2 升级时**：旧版自带的升级程序有缺陷，更新通道现在会下发一个专用的升级引导程序，自动等旧版退出后静默安装并重新打开；**如果升级后重启仍是旧版本，请到官网下载最新安装包手动覆盖安装**（数据不丢）。

---

## 八、下一步

安装好之后请阅读：[**试用、购买与激活（卡密）**](activation_and_trial.md)。

---

<p align="center">
  <a href="architecture.md">⬅️ 上一篇：生态架构</a> | <a href="activation_and_trial.md">下一篇：试用、购买与激活 ➡️</a>
</p>
