<p align="center">
  <img src="./docs/logo.png" width="120" height="120" alt="WhiteCat Studio" />
</p>

<h1 align="center">WhiteCat TG Assistant · Commercial Edition</h1>

<p align="center">
  <strong>Industrial-Grade All-in-One Growth Platform for Telegram Lead Generation, Keyword Interception, Outreach Automation & AI Matrix Group Warming</strong>
</p>

<p align="center">
  <a href="https://tg.web3baimao.com/#download"><img alt="Latest Version" src="https://img.shields.io/badge/Download-v7.0.3-D93829?style=for-the-badge"></a>
  <a href="https://tg.web3baimao.com/#download"><img alt="Downloads" src="https://img.shields.io/badge/downloads-310%2B-22a06b?style=for-the-badge"></a>
  <a href="https://baimao.gitbook.io/baimao-docs/"><img alt="GitBook Docs" src="https://img.shields.io/badge/GitBook-Official_Docs-orange?style=for-the-badge&logo=gitbook"></a>
  <img alt="Platform" src="https://img.shields.io/badge/Platform-Windows%20%7C%20macOS%20%7C%20Linux-7c3aed?style=for-the-badge">
</p>

<p align="center">
  <a href="https://baimao.gitbook.io/baimao-docs/"><strong>📖 Official GitBook Manual</strong></a> | <a href="https://t.me/oxbaimao"><strong>💬 Telegram Support (@oxbaimao)</strong></a> | <a href="https://t.me/wchjbot"><strong>📱 Mobile Bot (@wchjbot)</strong></a> | <a href="README.md"><strong>中文版</strong></a>
</p>

---

> 🚀 **Current Version: v7.0.3** — Tauri v2 + native Go engine for Windows / macOS (Apple Silicon & Intel), Linux MCP-only engine, 67 MCP tools, one-click 3-hour full-feature trial on new devices. See the [v7.0.3 notes](./docs/getting_started/whats_new_7_0_3.md) (Chinese).
> 
> 📱 **Looking for Mobile / Smartphone Client?**
> A dedicated Telegram bot for 24/7 on-the-go marketing is online: **[@wchjbot](https://t.me/wchjbot)** (Click to activate directly inside Telegram — no desktop install needed, generate leads anytime from your phone!).

---

## 📥 Downloads (Official Clean Builds)

Official direct downloads (also on the [official site](https://tg.web3baimao.com/#download)). Please verify the SHA-256 after downloading. Windows ships an **installer** (recommended, in-app updates) and a **portable** build:

| Operating System | Architecture / Devices | Download Package | SHA-256 Checksum |
| :--- | :--- | :--- | :--- |
| **Windows x64** · Installer (recommended) | [WhiteCat-TG-Assistant-7.0.3-Setup.exe](https://license.web3baimao.com/api/v1/update/files/WhiteCat-TG-Assistant-7.0.3-Setup.exe?v=20261203a) | `07cefee1d0a36aa1907653d1018479f7ce8510c29e50d8f09ec39520cf58a3c1` |
| **Windows x64** · Portable | [WhiteCat-TG-Assistant-7.0.3-Windows-x64-Portable.zip](https://license.web3baimao.com/api/v1/update/files/WhiteCat-TG-Assistant-7.0.3-Windows-x64-Portable.zip?v=20261203a) | `0bb37c1b444c56354136b571da87be5bd126f4f156e25b69341fcaecdd22b26b` |
| **macOS Apple Silicon (M1–M4)** · DMG | [WhiteCat-TG-Assistant-7.0.3-macOS-arm64.dmg](https://license.web3baimao.com/api/v1/update/files/WhiteCat-TG-Assistant-7.0.3-macOS-arm64.dmg?v=20261203a) | `cead024f68e2a40eeaf961ad57a8eee218a93b1fb48402adfb92c480532e0b94` |
| **macOS Intel** · DMG | [WhiteCat-TG-Assistant-7.0.3-macOS-x64.dmg](https://license.web3baimao.com/api/v1/update/files/WhiteCat-TG-Assistant-7.0.3-macOS-x64.dmg?v=20261203a) | `505c9bacf765c72fac19346092712bf8bb7a2e795e484ee35425a3a47cdb25cc` |
| **Linux x64** · MCP-only engine (no GUI) | [WhiteCat-TG-Assistant-7.0.3-Linux-x64-Portable.tar.gz](https://license.web3baimao.com/api/v1/update/files/WhiteCat-TG-Assistant-7.0.3-Linux-x64-Portable.tar.gz?v=20261203a) | `dc9af02a68239fced9dffa46b612c15392a3b6998300a120b04968c4182b4da8` |

> 💡 **Quick Launch Tips**:
> - **Windows**: Run `Setup.exe` (or unzip the portable build). If you see "Windows protected your PC", click **More info -> Run anyway** (the app is not code-signed yet; this does not mean it is malware).
> - **macOS**: Drag the app from the DMG into `/Applications` (or unzip the portable build). First launch is blocked by Gatekeeper: on macOS 14 and earlier use **right-click -> Open**; on macOS 15+ use **System Settings -> Privacy & Security -> Open Anyway**.
> - New devices include a free trial (about 3 hours). See the [activation guide](./docs/getting_started/activation_and_trial.md) (Chinese).

---

## 🎯 Core Engine 1: Real-Time Keyword Monitoring × Risk Reputation Verification

Solve the biggest marketing challenge: **"Missed real-time public group inquiries due to chat flooding? Worried about dealing with scammers or dead accounts?"**

The system provides 24/7 autonomous monitoring. When any user in monitored public or private groups mentions your target keywords, the lead is captured in milliseconds with risk-screening protection:

<p align="center">
  <img src="./docs/promo/v6/02_lead_monitor.jpg" alt="Lead monitoring with keyword highlights, blacklist tags and pipeline (demo data)" width="98%" />
</p>

### ✨ Key Features:
1. **0-Second Latency Keyword Interception**: Configure multiple monitoring rules and keyword triggers (e.g., "looking for", "buy", "quote", "exchange", "OTC"). Inquiries pop up instantly.
2. **Local Risk Blacklist Verification**: Cross-references every sender against the built-in risk blacklist database in milliseconds. Senders with suspicious or fraud records are flagged with bold warnings (e.g. `⚠️ [Scam Blacklist] User`).
3. **🛡️ Export Whitelist Only (Filter High-Risk)**: Export captured leads with one click while automatically filtering out high-risk, banned, or blacklisted accounts, leaving only 100% verified prospects.
4. **Escrow / Guarantee Group Membership Probe**: Asynchronously verifies whether unknown senders belong to authoritative escrow/guarantee groups to prevent impersonation scams.
5. **Monitoring Heartbeat Maintenance**: Automatically sustains online active status during message streaming to ensure uninterrupted listening.

---

## 🚀 Core Engine 2: 10K+ Supergroup Member Scraping × Bulk Outreach & DM

Solve the lead acquisition challenge: **"Where do I find massive targeted active prospects? Manual DMing is too slow and triggers account bans?"**

The system delivers a streamlined pipeline combining high-depth prospect discovery with human-like multi-account outreach:

<p align="center">
  <img src="./docs/promo/v6/03_voice_outreach.jpg" alt="Outreach: ring, native voice note and send queue (demo data)" width="98%" />
</p>

### ✨ Key Features:
1. **High-Speed Supergroup Scraping**: Input any public or private group link to scrape thousands of members in seconds. Filters out inactive accounts (> 3 months inactive) and bots to export clean CSV / TXT lead lists.
2. **Recent Active Speaker定向 Extraction**: In addition to member lists, extract users who actually sent messages recently in reverse chronological order for dramatically higher conversion rates.
3. **Dual-Track Outreach (Bulk DM & Group Broadcasting)**: Dispatch campaigns via multi-account pools for parallel 1-on-1 private messaging or scheduled group announcements.
4. **Rich Text Formatting & Media Attachments**: Supports HTML hyperlinks, mixed text and images, video clips, and document attachments, as well as native channel forward broadcasting.
5. **Anti-Ban Architecture**:
   - Random send delays and batch cooldown breaks to mimic human behavioral patterns;
   - Real-time permission probing to detect group mutes, dual-direction restrictions (SpamBlock), and expired sessions;
   - Automated `@SpamBot` appeal integration with precise UTC unban time parsing;
   - Auto-reply engine that responds to customer replies instantly without manual intervention.

---

## 🤖 Core Engine 3: AI Matrix Group Warming × Community Growth & Conversion

Solve community cold-start challenges: **"New groups are lifeless and inactive? Pushy advertising lacks trust and social proof?"**

Powered by our proprietary AI matrix engine, multiple persona accounts automatically collaborate according to industry scenarios to warm up groups, role-play discussions, and guide prospects toward conversion:

<p align="center">
  <img src="./docs/promo/v6/01_account_matrix.jpg" alt="Account matrix online with age-tiered risk control (demo data)" width="98%" />
</p>

### ✨ Key Features:
1. **Community Profile Analysis**: AI models analyze group context and product positioning to generate natural conversational scripts and multi-character role definitions.
2. **Multi-Account Realistic Dialogues & Reactions**: Persona accounts take on roles as industry experts, repeat customers, and inquisitive buyers, maintaining coordinated discussions and Emoji reactions.
3. **Contextual Memory & Live Lead Engagement**: The system retains historical topic context. When a real prospect joins the conversation, AI personas naturally steer inquiries toward closing.
4. **1:1 Millisecond Profile Clone**: Replicate target community or influencer avatars, nicknames, bios, and handles onto matrix accounts with one click.
5. **45 Full-Featured MCP Tools for AI Agents**: Full support for the Anthropic Model Context Protocol. Hand over your growth operations to Claude, Cursor, or Google Antigravity with simple natural language prompts!

---

## 🖼️ v5.0 Real UI Gallery

> Real v5.0 screenshots (4K originals in [`docs/promo/`](./docs/promo)). **All data shown is demo data** and does not represent real business volume.

<table>
  <tr>
    <td width="50%"><img src="./docs/promo/v6/01_account_matrix.jpg" alt="Account matrix" /><br><sub><b>Account matrix</b> · concurrent online accounts, age-tiered risk control</sub></td>
    <td width="50%"><img src="./docs/promo/v6/02_lead_monitor.jpg" alt="Lead monitoring" /><br><sub><b>Lead monitoring</b> · keyword highlights, blacklist check, pipeline</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="./docs/promo/v6/03_voice_outreach.jpg" alt="Outreach" /><br><sub><b>Outreach</b> · ring → native voice note → text</sub></td>
    <td width="50%"><img src="./docs/promo/v6/04_channel_clone.jpg" alt="Channel clone" /><br><sub><b>Channel clone</b> · parallel channels, ad cleanup</sub></td>
  </tr>
</table>

---

## 📚 22 Comprehensive Modules & Official Online Documentation

Beyond the three core engines above, WhiteCat TG Assistant Commercial Edition integrates **22 industrial-grade modules**:

| Category | Deep Commercial Capabilities |
| :--- | :--- |
| **Agents & Automation** | 53 MCP marketing and governance tools (v5.0.1; v5.0.0 has 45), natural language control, one-click agent setup, stdio communication |
| **Account & Core Ops** | Account matrix pooling, self-healing API encryption, SpamBot UTC diagnosis, send permission probes, one-click cleanup |
| **Outreach & Expansion** | 1:1 profile cloning, bulk member force-inviting, automated supergroup & channel creation, channel forward cloning |
| **Anti-Risk & Anti-Ban** | Dynamic captcha solving (Shieldy, Rose, math problems, buttons), bulk reporting, sponsored ad clicker, dynamic proxy pool, Session converter |

---

### 📖 Read the Full 22-Module Field Guide on GitBook

For step-by-step UI guides, parameter tuning tips, and advanced growth playbooks for every single module, visit our official GitBook documentation:

<p align="center">
  <a href="https://baimao.gitbook.io/baimao-docs/">
    <img src="https://img.shields.io/badge/Read_Online-Official_GitBook_Documentation-blue?style=for-the-badge&logo=gitbook" alt="Read Official GitBook Documentation">
  </a>
</p>

👉 **Direct Online Documentation**: **[https://baimao.gitbook.io/baimao-docs/](https://baimao.gitbook.io/baimao-docs/)**

---

## ⚡ One-Click Local AI Agent Setup (MCP Protocol)

To let local AI Agents (Claude Desktop, Cursor, OpenAI Codex, Antigravity, Windsurf) autonomously operate WhiteCat TG Assistant:

1. Extract the release package;
2. Run the bundled script:
   - **Windows**: Double-click `一键配置本机所有AI_Agent.bat`
   - **macOS**: Double-click `一键配置本机所有AI_Agent.command`
3. The script automatically detects installed AI agents, merges the MCP tools (45 in v5.0.0, 52 from v5.0.1) into their configs, and backs up existing settings non-destructively.

---

## 🔒 Privacy, Security & Compliance

- **100% Local Storage**: All Telegram sessions, proxy credentials, and lead databases remain strictly on your local machine. No data is ever uploaded to external servers.
- **Official API Standards**: Built-in standard Telegram API parameters, ready to use out of the box.
- **Compliance**: For legitimate customer support, marketing, and community management only. Users must comply with Telegram Terms of Service and local regulations.

---

## 📬 Contact & Support

- **Telegram Support**: [t.me/oxbaimao](https://t.me/oxbaimao)
- **Mobile Outreach Bot**: [t.me/wchjbot](https://t.me/wchjbot)
- **Official GitBook Manual**: [https://baimao.gitbook.io/baimao-docs/](https://baimao.gitbook.io/baimao-docs/)
- **Releases & Downloads**: [GitHub Releases](https://github.com/oxbaimao/whitecat-tg-assistant-commercial-build/releases)

---

<p align="center">
  <strong>White Cat Studio</strong><br>
  <sub>© 2024–2026 White Cat Studio. All rights reserved.</sub>
</p>
