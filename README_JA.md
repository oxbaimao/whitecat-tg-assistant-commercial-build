<p align="center">
  <img src="./docs/logo.png" width="120" height="120" alt="WhiteCat Studio" />
</p>

<h1 align="center">WhiteCat TG 自動集客アシスタント · コマーシャル版</h1>

<p align="center">
  <strong>複数アカウント管理・メッセージ配信・リード収集・AIグループ自動育成・MCP AIエージェント完全連携の統合デスクトップシステム</strong>
</p>

<p align="center">
  <a href="https://tg.web3baimao.com/#download"><img alt="Latest Version" src="https://img.shields.io/badge/Download-v7.0.3-D93829?style=for-the-badge"></a>
  <a href="https://tg.web3baimao.com/#download"><img alt="Downloads" src="https://img.shields.io/badge/downloads-310%2B-22a06b?style=for-the-badge"></a>
  <img alt="Platform" src="https://img.shields.io/badge/Platform-Windows%20%7C%20macOS%20%7C%20Linux-7c3aed?style=for-the-badge">
</p>

<p align="center">
  <a href="README_EN.md">English version</a> | <a href="README.md">中文版</a> | <strong>日本語版</strong>
</p>

---

> 🚀 現在のバージョン：**v7.0.3**（Tauri v2 + ネイティブ Go エンジン・Windows / macOS（Apple Silicon・Intel）・Linux は MCP 専用エンジン・MCP 67 ツール）。新しい端末では 3 時間の全機能無料トライアルをワンクリックで受け取れます。詳細は [v7.0.3 リリースノート](./docs/getting_started/whats_new_7_0_3.md)（中国語）。

---

## ⚡ 最速セットアップ：ローカル AI エージェント一括自動設定（拒否トラブル完全回避・100%成功）

### 方法 A（最もおすすめ · ダブルクリックするだけ）：同梱の自動設定スクリプト
リリースパッケージをダウンロードして展開後、**フォルダ内のスクリプトをダブルクリックして実行するだけ**です：
- **Windows ユーザー**：`一键配置本机所有AI_Agent.bat` をダブルクリック
- **macOS ユーザー**：`一键配置本机所有AI_Agent.command` をダブルクリック

> 🚀 **全自動検出と安全マージ**：
> - Python のインストール不要で、PC にインストールされている主要 AI エージェント（**OpenAI Codex、Claude Desktop、Cursor、Google Antigravity、Windsurf、VS Code Cline / Roo-Code**）を自動検出；
> - 既存の設定を自動バックアップしながら、MCP サーバー設定を安全に統合；
> - **「Codex や Claude などのエージェントにプロンプトを送ってもシステム設定の変更を拒否される」問題を完全に回避できます！**

---

### 方法 B（アプリ内設定）：設定画面からワンクリック登録
獲客アシスタント本体をすでに起動している場合：
1. 【**設定**】➔【**🔌 MCP サービスと Agent 設定**】タブを開きます；
2. 【**⚡ ローカルの全 AI エージェントを一括自動検出・設定**】ボタンをクリック；
3. ポップアップで検出結果と設定パスを確認できます。対象エージェントを再起動またはリロードすれば、自動化・コミュニティ統治ツール（v5.0.0 は 45 種類、v5.0.1 から 53 種類）が即座に使用可能になります！

---

### 方法 C（プロンプトによる導入）：エージェントに完全なファイル・ターミナル権限がある場合
ご利用のエージェントがローカルファイルの編集やダウンロードに対応している場合は、以下のプロンプトをそのまま送信することも可能です：

```text
GitHub リポジトリ https://github.com/oxbaimao/whitecat-tg-assistant-commercial-build から最新の Telegram 集客アシスタント商用版 (v5.0) を自動ダウンロード・展開し、現在の MCP サーバー設定にフル権限で登録してください。完了後、利用可能な45種類の集客・コミュニティ統治機能を報告してください。
```

> 💡 **エージェントが自動で行うこと**:
> 1. GitHub Releases よりお使いのOSに最適な最新版を自動取得・展開；
> 2. 現在の AI 環境に MCP 集客サービスを自動登録；
> 3. 準備完了！あとは「ターゲットにメッセージを送信して」「グループ参加認証を自動解除して」「キーワード監視を開始して」と指示するだけです。

---

### 📸 AI エージェント自動配信の実況画面

設定後、AI エージェントに自然言語で指示するだけで、自動でアカウントを切り替えて配信を実行します。

<p align="center">
  <img src="./docs/mcp_agent_demo_v4.png" alt="MCP サービスとエージェント連携画面" width="95%" />
</p>

### 🧩 グループ参加時ロボット認証（Captcha）の自動解除フロー

Bot認証（`@Shieldy`, `@go365_ai_bot`, `@WeGroupRobot` 等）が有効なグループに参加した場合も、システムが即座に算術問題を計算し、インラインボタンを押してミュートを自動解除します。

<p align="center">
  <img src="./docs/mcp_captcha_flow_v4.png" alt="参加認証自動解除シーケンス図" width="95%" />
</p>

---

<details>
<summary><strong>🛠️ 開発者向け：手動 MCP 設定（クリックして展開）</strong></summary>

```json
{
  "mcpServers": {
    "whitecat-tg-assistant": {
      "command": "python",
      "args": [
        "<アプリ展開パス>/run_mcp_server.py",
        "--stdio",
        "--allow-writes",
        "--connect-accounts"
      ],
      "env": {
        "PYTHONIOENCODING": "utf-8",
        "PYTHONDONTWRITEBYTECODE": "1"
      }
    }
  }
}
```
</details>

---

## 🎬 デモ動画

### 個別ダイレクトメッセージ＆リッチテキスト

https://github.com/user-attachments/assets/d2d45e1f-58b2-499d-973b-a31c802ab19f

### AI グループ自動育成＆グループ一斉配信

https://github.com/user-attachments/assets/da417416-df93-4988-9e72-e530873dd4b2

---

## 📥 ダウンロード

公式サイトの直リンク（[公式ダウンロードページ](https://tg.web3baimao.com/#download)）からお使いの OS に合ったパッケージをダウンロードし、SHA-256 を確認してください。

| OS | 対象デバイス | ダウンロード | SHA-256 チェックサム |
| :--- | :--- | :--- | :--- |
| **Windows x64** · インストーラー（推奨） | [WhiteCat-TG-Assistant-7.0.3-Setup.exe](https://license.web3baimao.com/api/v1/update/files/WhiteCat-TG-Assistant-7.0.3-Setup.exe?v=20261203a) | `07cefee1d0a36aa1907653d1018479f7ce8510c29e50d8f09ec39520cf58a3c1` |
| **Windows x64** · ポータブル | [WhiteCat-TG-Assistant-7.0.3-Windows-x64-Portable.zip](https://license.web3baimao.com/api/v1/update/files/WhiteCat-TG-Assistant-7.0.3-Windows-x64-Portable.zip?v=20261203a) | `0bb37c1b444c56354136b571da87be5bd126f4f156e25b69341fcaecdd22b26b` |
| **macOS Apple Silicon（M1–M4）** · DMG | [WhiteCat-TG-Assistant-7.0.3-macOS-arm64.dmg](https://license.web3baimao.com/api/v1/update/files/WhiteCat-TG-Assistant-7.0.3-macOS-arm64.dmg?v=20261203a) | `cead024f68e2a40eeaf961ad57a8eee218a93b1fb48402adfb92c480532e0b94` |
| **macOS Intel** · DMG | [WhiteCat-TG-Assistant-7.0.3-macOS-x64.dmg](https://license.web3baimao.com/api/v1/update/files/WhiteCat-TG-Assistant-7.0.3-macOS-x64.dmg?v=20261203a) | `505c9bacf765c72fac19346092712bf8bb7a2e795e484ee35425a3a47cdb25cc` |
| **Linux x64** · MCP 専用エンジン（GUI なし） | [WhiteCat-TG-Assistant-7.0.3-Linux-x64-Portable.tar.gz](https://license.web3baimao.com/api/v1/update/files/WhiteCat-TG-Assistant-7.0.3-Linux-x64-Portable.tar.gz?v=20261203a) | `dc9af02a68239fced9dffa46b612c15392a3b6998300a120b04968c4182b4da8` |

---

## 🌟 v4.1 主なアップデート内容

1. **MCP ツール 53 種類（v5.0.1 から。v5.0.0 は 45 種類）**:
   - メッセージ配信、グループ一斉送信、アクティブメンバー抽出、強制招待、チャンネル作成、自動返信エンジン、AIグループ活性化、チャンネル複製、キーワード監視、リスクブラックリスト管理、プロキシプール、セッション変換など業務を100%完全制御。
   - `一键配置本机所有AI_Agent.bat` またはアプリ内ワンクリックで OpenAI Codex、Claude Desktop、Cursor、Google Antigravity、Windsurf、VS Code Roo-Code に即時登録可能。
2. **商談信用検証＆ホワイトリスト安全抽出（業界初）**:
   - キーワード監視で「ホワイトリストのみ抽出（高リスク除外）」を新搭載。ミリ秒単位でブラックリストと照合し、悪質ユーザーや詐欺師を自動除外。
3. **API クレデンシャルの自動修復と暗号化**:
   - 商用版専用の Telegram API 設定を内包し、PC 移行時の未設定エラーを完全解消。端末指紋の変化を検知して自動修復・再暗号化。
4. **指定保証グループメンバー即時判定**:
   - 未知の送信者が指定グループの正規メンバーかを非同期検証し、なりすまし詐欺を防止。
5. **グループ参加ロボット認証（Captcha）の自動解除**:
   - Shieldy、MissRose、GroupHelp、Go365、WeGroupRobot の算術問題や Deep-Link 認証を完全自動化。
6. **発信権限プローブと無効アカウントの隔離アーカイブ**:
   - 送信権限を診断し、制限されたセッションを `session_quarantine/` へ安全退避。
7. **SpamBot 制限状態と正確な解除日時（UTC）の解析**:
   - `@SpamBot` の対話全文から解除日時を構造化抽出。
8. **監視アカウントのオンラインハートビート維持**:
   - 定期的なアクティブ更新により意図しない切断を防止。

---

## 📬 お問い合わせ

- **公式 Telegram サポート**: [t.me/oxbaimao](https://t.me/oxbaimao)
- **不具合・要望**: [GitHub Issues](https://github.com/oxbaimao/whitecat-tg-assistant-commercial-build/issues)

---

<p align="center">
  <strong>White Cat Studio</strong><br>
  <sub>© 2024–2026 White Cat Studio. All rights reserved.</sub>
</p>
