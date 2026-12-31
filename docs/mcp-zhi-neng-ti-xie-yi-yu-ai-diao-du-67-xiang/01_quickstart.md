---
icon: plug
---

# MCP 智能体协议与命令行接入（74 项工具）

> **核心定位**：通过 **Model Context Protocol (MCP)** 与 **命令行（CLI）**，把 WhiteCat v7.0.31 的全部核心能力开放给 **GrokBot、Muse、GPT / Codex、Claude、Cursor、Windsurf、Gemini CLI、Antigravity** 等各类主流 AI 智能体。
> 当前版本提供 **74 项工具**（含 `tg_pin_message` 置顶工具、`tg_license_billing` 收银台、`tg_bot_qa_session` 机器人验收、`tg_benefits` 福利中心等），完整清单见 [74 项 MCP 工具参考](03_tools_reference.md)。

---

## 一、桌面端与 AI 共用同一引擎（零冲突）

- **桌面端开着时**：本机 AI 助手（`--stdio`）与命令行（`cli`）默认自动接入桌面端正在运行的同一个引擎，账号在线状态和任务进度实时一致，**不抢号、不掉线**；
- **关闭 AI 助手不影响桌面端**：需要单独运行时可加 `--standalone`；
- **无桌面服务器（Linux）**：可先启动常驻服务 `./whitecat-engine --serve-mcp`，再让本机命令行或远程 `--endpoint` 接入；
- **安全默认**：MCP 与 CLI 默认以**只读模式**运行（查看 / 扫描 / 预览可用），真实发信 / 加群 / 改资料等写操作需显式放开（CLI 加 `--allow-writes`，预览工具需传 `dry_run=false`）。
- **默认打码保护**：失败、占用与代理报错输出中的手机号与代理账密默认打码；排查时可加 `--verbose` 查看原文。

---

## 二、方案 A：软件内一键配置本机所有 Agent（推荐）

1. 打开桌面客户端 → **系统设置 → Agent 接入 / MCP 服务**；
2. 点击 **「一键自动扫描并配置本机所有 Agent」**；
3. 自动以安全合并方式写入配置并备份原有文件，重启对应 Agent 即可直接调用 74 项工具。

---

## 三、方案 B：命令行（CLI）直接调用

无需配置 MCP 宿主，终端即可直接调度所有能力：

```bash
# 查看账号列表（JSON 输出）
./whitecat-engine cli call tg_list_accounts --json

# 传参数调用（预览模式，默认只读）
./whitecat-engine cli call tg_pin_message --args '{"chat":"@your_channel","message_id":12,"dry_run":true}'

# 连接指定常驻服务
./whitecat-engine cli --endpoint http://127.0.0.1:8765 call tg_list_accounts --json

# 执行真实写入操作（需明确放开）
./whitecat-engine cli --allow-writes call tg_pin_message --args '{"chat":"@your_channel","message_id":12,"dry_run":false}'
```

> Linux 包自带 `whitecat` 命令；Windows 与 macOS 使用引擎的 `cli` 子命令。外部 AI Agent 与 CLI 模式需要正式付费卡密。

---

<p align="center">
  <a href="../SUMMARY.md">⬅️ 返回文档目录</a> | <a href="03_tools_reference.md">74 项 MCP 工具参考 ➡️</a> | <a href="02_prompts.md">提示词库</a>
</p>
