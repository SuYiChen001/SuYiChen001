<h1 align="center">花眠 / HuaMian</h1>

<p align="center">
  <strong>AI トポロジーワークベンチ・マルチモデル中継エコシステム・エージェントワークフロー開発者</strong><br />
  マルチモデル制御をネイティブワークベンチへ統合し、プロンプト設計を再現可能なオープンワークフローと実践ドキュメントへ昇華させます。
</p>

<p align="center">
  <a href="https://github.com/SuYiChen001"><img src="./badges/github-suyichen001.svg" alt="GitHub SuYiChen001" /></a>
  <a href="https://github.com/SuYiChen001?tab=repositories&amp;q=&amp;type=source&amp;language=&amp;sort=stargazers"><img src="./badges/total-stars.svg" alt="Total GitHub stars" /></a>
  <a href="https://github.com/SuYiChen001?tab=followers"><img src="./badges/followers.svg" alt="GitHub followers" /></a>
  <a href="https://github.com/SuYiChen001?tab=repositories"><img src="./badges/public-repos.svg" alt="Public repositories" /></a>
  <a href="https://huamianapi.top/"><img src="./badges/huamian-ja.svg" alt="HuaMian API huamianapi.top" /></a>
  <a href="https://github.com/SuYiChen001/SuYiChen001/commits"><img src="./badges/profile-updated.svg" alt="Profile last updated" /></a>
</p>

<p align="center">
  <a href="./README.md">简体中文</a> · <a href="./README.en.md">English</a> · <strong>日本語</strong><br />
  <a href="#focus--engineering">注力領域</a> ·
  <a href="#selected-projects">主要プロジェクト</a> ·
  <a href="#toolbox">技術スタック</a> ·
  <a href="https://huamianapi.top/">HuaMian API</a> ·
  <a href="#community--relay">コミュニティ</a> ·
  <a href="https://github.com/SuYiChen001?tab=repositories&amp;q=&amp;type=source&amp;language=&amp;sort=stargazers">全リポジトリ（Star 順）</a>
</p>

> *"AI will be the lens through which you see the world, not just a tool for getting things done. The fight for the ability to shape that lens yourself is nothing less than the fight for the humanity in you."*<br />
> — **[p-e-w/heretic](https://github.com/p-e-w/heretic)**

## Focus & Engineering

- **リアルタイム AI トポロジーワークベンチ & マルチプロトコルカーネル：** `HuaMian-Workbench v5.0`（Stealth Obsidian ダークグラス UI × 60fps 双方向データストリーム背景）を中心に、外部依存ゼロの純 Node.js `Native Kernel v6.1`（14 コアモジュール：マルチプロトコル制御、RFC 6455 WebSocket 音声プロキシ、EWMA サーキットブレーカー、送信マスキング）、16 種のワンクリック導入、105 種のオープンソーススキル、Strike Suite v3.0、WorkBuddy Cockpit v5.0 を統合。
- **マルチモデル API 中継とリアルタイム連携：** OpenAI 互換エンドポイント [`huamianapi.top`](https://huamianapi.top/)（`https://huamianapi.top/v1`）を運用。GPT-6.3 Astra / GPT-6.2 Sol を主軸に、GLM 5.4、Claude Fable 5.2、Gemini 4、DeepSeek-V4.1-Flash-1214 (1M)、Kimi K3.1 Pro、MiniMax M4（Highspeed 含む）、Qwen4-Max を同期し、`HuaMianRelayLink` による自動ハンドシェイクと RTT 計測を提供。
- **プロンプト設計・トークン圧縮・ホスト拡張エコシステム：** Codex CLI、Claude Code、DeepSeek Harness、Cursor、OpenCode、Antigravity 向けにオンデマンド実行設計（Codex CLI 実測入力トークン `-85.8%`）、DSH ビジュアルプラグイン（`dsh-hm-ds-armor`）、主要モデル評価アーカイブ（`HM`）を構築。
- **オープンソース共有とコミュニティ：** 実用スクリプト（`Open-Kawasaki`）、導入・トラブルシューティングガイドを整備し、**HMAPI 公式 QQ グループ（`1130740593`）**にて技術交流とサポートを提供。

## Selected Writing & Docs

- **[HuaMian v5.0 導入ガイド & エラー解決リファレンス](https://github.com/SuYiChen001/HuaMian-Workbench/blob/main/docs/TUTORIAL.md)** — インストールから `400/401/403/404/502` 対処までの実践ガイド
- **[HuaMian API 中継プロトコル & 疎通確認ドキュメント](https://github.com/SuYiChen001/HuaMian-Workbench/blob/main/docs/RELAY-API.md)** — `https://huamianapi.top/v1` の各種クライアント設定手順
- **[Native Kernel v6.1 アーキテクチャ & Strike Suite v3.0 解説](https://github.com/SuYiChen001/HuaMian-Workbench/blob/main/docs/KERNEL-V5.md)** — 純 Node.js 14 モジュール構成と 105 スキル・MCP 設定

## Selected Projects

<sub>代表プロジェクト一覧（左 → 右、上 → 下）。</sub>

<table>
  <tr>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/SuYiChen001/HuaMian-Workbench">HuaMian-Workbench v5.0</a></h3>
      <p>Stealth Obsidian リアルタイム AI トポロジーワークベンチ。純 Node.js <code>Native Kernel v6.1</code>、16 種のワンクリック導入、105 種のスキル、Strike Suite v3.0、WorkBuddy Cockpit を搭載し、Codex 入力トークン <code>-85.8%</code> を実測。Windows ポータブル版も公開中。</p>
      <p>
        <img src="./badges/HuaMian-Workbench-lang.svg" alt="HuaMian-Workbench primary language" />
        <a href="https://github.com/SuYiChen001/HuaMian-Workbench/stargazers"><img src="./badges/HuaMian-Workbench-stars.svg" alt="HuaMian-Workbench stars" /></a>
        <a href="https://github.com/SuYiChen001/HuaMian-Workbench/network/members"><img src="./badges/HuaMian-Workbench-forks.svg" alt="HuaMian-Workbench forks" /></a>
        <a href="https://github.com/SuYiChen001/HuaMian-Workbench/releases"><img src="./badges/HuaMian-Workbench-release.svg" alt="HuaMian-Workbench release" /></a>
      </p>
    </td>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/SuYiChen001/Open-Kawasaki">Open-Kawasaki</a></h3>
      <p>コミュニティで高い関心を集める軽量オープンソーススクリプト。手軽に試せる設計で、Issues や PR を通じて継続的に改善しています。</p>
      <p>
        <img src="./badges/Open-Kawasaki-lang.svg" alt="Open-Kawasaki primary language" />
        <a href="https://github.com/SuYiChen001/Open-Kawasaki/stargazers"><img src="./badges/Open-Kawasaki-stars.svg" alt="Open-Kawasaki stars" /></a>
        <a href="https://github.com/SuYiChen001/Open-Kawasaki/network/members"><img src="./badges/Open-Kawasaki-forks.svg" alt="Open-Kawasaki forks" /></a>
      </p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/SuYiChen001/dsh-hm-ds-armor">dsh-hm-ds-armor</a></h3>
      <p>DeepSeek Harness (DSH) 向けカスタムビジュアルワークベンチプラグイン。プリセットの即時切替、スキル・ナレッジ管理、エキスパート編成ビュー、ワンクリック更新確認を搭載。</p>
      <p>
        <img src="./badges/dsh-hm-ds-armor-lang.svg" alt="dsh-hm-ds-armor primary language" />
        <a href="https://github.com/SuYiChen001/dsh-hm-ds-armor/stargazers"><img src="./badges/dsh-hm-ds-armor-stars.svg" alt="dsh-hm-ds-armor stars" /></a>
        <a href="https://github.com/SuYiChen001/dsh-hm-ds-armor/network/members"><img src="./badges/dsh-hm-ds-armor-forks.svg" alt="dsh-hm-ds-armor forks" /></a>
        <a href="https://github.com/SuYiChen001/dsh-hm-ds-armor/releases"><img src="./badges/dsh-hm-ds-armor-release.svg" alt="dsh-hm-ds-armor release" /></a>
      </p>
    </td>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/SuYiChen001/HM">HM · モデル評価・プロンプト資料庫</a></h3>
      <p>GPT-6.3 Astra をはじめとする主要モデルの評価ログ、プロンプト設計メモ、マルチターン検証記録を整理したアーカイブ。</p>
      <p>
        <img src="./badges/HM-lang.svg" alt="HM primary language" />
        <a href="https://github.com/SuYiChen001/HM/stargazers"><img src="./badges/HM-stars.svg" alt="HM stars" /></a>
        <a href="https://github.com/SuYiChen001/HM/network/members"><img src="./badges/HM-forks.svg" alt="HM forks" /></a>
      </p>
    </td>
  </tr>
</table>

関連リンク：[HuaMian API · huamianapi.top](https://huamianapi.top/) · [Windows v5.0.0 ダウンロード](https://github.com/SuYiChen001/HuaMian-Workbench/releases/latest) · [導入チュートリアル](https://github.com/SuYiChen001/HuaMian-Workbench/blob/main/docs/TUTORIAL.md) · [API 接続ガイド](https://github.com/SuYiChen001/HuaMian-Workbench/blob/main/docs/RELAY-API.md) · [Strike Suite v3.0](https://github.com/SuYiChen001/HuaMian-Workbench/blob/main/docs/STRIKE-SUITE.md)

## Toolbox

<p>
  <img src="./badges/tech-javascript.svg" alt="JavaScript" />
  <img src="./badges/tech-typescript.svg" alt="TypeScript" />
  <img src="./badges/tech-python.svg" alt="Python" />
  <img src="./badges/tech-nodejs.svg" alt="Node.js" />
  <img src="./badges/tech-electron.svg" alt="Electron" />
  <img src="./badges/tech-sqlite.svg" alt="SQLite" />
</p>

<p>
  <img src="./badges/tech-gpt6.svg" alt="GPT-6.3 Astra and Sol" />
  <img src="./badges/tech-dsh.svg" alt="DeepSeek Harness" />
  <img src="./badges/tech-claude-codex.svg" alt="Claude Code and Codex" />
  <img src="./badges/tech-antigravity.svg" alt="Google Antigravity" />
  <img src="./badges/tech-mcp.svg" alt="Model Context Protocol" />
  <img src="./badges/tech-openai-api.svg" alt="OpenAI Compatible API" />
  <img src="./badges/tech-git.svg" alt="Git" />
  <img src="./badges/tech-github.svg" alt="GitHub" />
</p>

## Repository Snapshot

<p>
  <a href="https://github.com/SuYiChen001/HuaMian-Workbench/commits"><img src="./badges/HuaMian-Workbench-commit.svg" alt="HuaMian-Workbench latest commit" /></a>
  <a href="https://github.com/SuYiChen001/Open-Kawasaki/commits"><img src="./badges/Open-Kawasaki-commit.svg" alt="Open-Kawasaki latest commit" /></a>
  <a href="https://github.com/SuYiChen001/dsh-hm-ds-armor/commits"><img src="./badges/dsh-hm-ds-armor-commit.svg" alt="dsh-hm-ds-armor latest commit" /></a>
  <a href="https://github.com/SuYiChen001/HM/commits"><img src="./badges/HM-commit.svg" alt="HM latest commit" /></a>
</p>

<sub>統計・更新バッジは GitHub Actions が公開 GitHub API を定期取得してローカル SVG として生成しています（外部プロキシによるタイムアウトを回避）。各プロジェクトの詳細は個別リポジトリをご参照ください。</sub>

## Community & Relay

<p>
  <a href="https://huamianapi.top/"><img src="./badges/huamian-ja.svg" alt="HuaMian API huamianapi.top" /></a>
  <img src="./badges/qq-group-en.svg" alt="HMAPI QQ Group 1130740593" />
</p>

<details>
  <summary>HMAPI 公式 QQ グループ QR コードを表示（グループ番号：1130740593）</summary>
  <br />
  <p align="center">
    <a href="./assets/qq-group-1.jpg"><img src="./assets/qq-group-1.jpg" width="220" alt="HMAPI 公式 QQ グループ QR コード 1130740593" /></a><br />
    <sub>スキャンして参加 · <strong>HMAPI コミュニティ</strong> · QQ グループ：<code>1130740593</code></sub>
  </p>
</details>

---

<p align="center"><strong>オープンソースで共有し、無限に前進する。</strong><br /><sub>Issues / Pull Requests、<a href="https://huamianapi.top/">huamianapi.top</a>、または HMAPI QQ グループ（<code>1130740593</code>）にてお気軽にご連絡ください。</sub></p>
