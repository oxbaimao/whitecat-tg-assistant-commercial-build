---
icon: robot
---

# 17. 访客机器人

> **一句话结论**：用你自己的 Telegram 机器人，给**访问过你机器人的用户**自动回复带内联按钮的文字或图片消息，并支持阅后即焚与历史访客广播。

![v7.0 访客机器人界面（演示数据）](../.gitbook/assets/visitor_bot.jpg)

左侧导航：**「盯群与运营 → 访客机器人」**。页面左侧为「选定 BOT 配置」，右侧为「BOT 列表」与「运行日志」。

***

## 一、准备机器人 API Token

在 [@BotFather](https://t.me/BotFather) 发送 `/newbot` 创建机器人，获取形如 `123456789:ABCdefGHIjklMNOpqrSTUvwxYZ` 的 Token（详细步骤见 [25. 配置 Telegram 机器人](../di-si-pian-ai-zhu-shou-yu-shou-ji-yao-kong-6.0-xin/25_phone_remote.md)）。建议将**访客获客机器人**与**手机遥控机器人**分开创建，并妥善保管 Token。

***

## 二、配置与运行步骤

1. 点击「添加 BOT」，粘贴 API Token；
2. 选择「回复模式」：**文本模式（Text）** 或 **图片模式（Image）**（支持本地图片或 `file_id`）；
3. 选择文字格式（HTML / Markdown）并编写欢迎或营销文案；
4. 配置 **Inline 按钮**：点击「添加按钮」，填写文字与链接（`https://…` 或 `@用户名`），支持设置并排与上下排序；
5. **安全机制**：可勾选「启用阅后即焚」，设置 N 秒后自动撤回（1～600 秒）；
6. 点击「保存当前配置到列表」，在右侧点击「启动全部 BOT」即可运行。

***

## 三、注意事项

* 受 Telegram 规则限制，机器人只能向主动点过 `Start` 与其对话过的用户发消息；
* 如 Token 疑似泄露，请在 BotFather 发送 `/revoke` 重置。

***

<p align="center"><a href="16_spy_engine.md">⬅️ 上一篇：16. 间谍获客</a> | <a href="18_auto_reply.md">下一篇：18. 私信自动回复 ➡️</a></p>
