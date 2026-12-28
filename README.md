<h1 align="center">花眠 / HuaMian</h1>

<p align="center">
  <strong>AI 拓扑工作台、多模型中转生态与智能体工作流开发者</strong><br />
  把多模型调度接入原生工作台，把提示词工程做成可复现的开源工作流，把实践沉淀成文档。
</p>

<p align="center">
  <a href="https://github.com/SuYiChen001"><img src="./badges/github-suyichen001.svg" alt="GitHub SuYiChen001" /></a>
  <a href="https://github.com/SuYiChen001?tab=repositories&amp;q=&amp;type=source&amp;language=&amp;sort=stargazers"><img src="./badges/total-stars.svg" alt="Total GitHub stars" /></a>
  <a href="https://github.com/SuYiChen001?tab=followers"><img src="./badges/followers.svg" alt="GitHub followers" /></a>
  <a href="https://github.com/SuYiChen001?tab=repositories"><img src="./badges/public-repos.svg" alt="Public repositories" /></a>
  <a href="https://huamianapi.top/"><img src="./badges/huamian-zh.svg" alt="花眠官方中转 huamianapi.top" /></a>
  <a href="https://github.com/SuYiChen001/SuYiChen001/commits"><img src="./badges/profile-updated.svg" alt="Profile last updated" /></a>
</p>

<p align="center">
  <strong>简体中文</strong> · <a href="./README.en.md">English</a> · <a href="./README.ja.md">日本語</a><br />
  <a href="#focus--engineering">方向与架构</a> ·
  <a href="#selected-projects">精选项目</a> ·
  <a href="#toolbox">技术与工具</a> ·
  <a href="https://huamianapi.top/">花眠中转</a> ·
  <a href="#community--relay">HMAPI 交流群</a> ·
  <a href="https://github.com/SuYiChen001?tab=repositories&amp;q=&amp;type=source&amp;language=&amp;sort=stargazers">全部仓库（按 Star 排序）</a>
</p>

> *"AI will be the lens through which you see the world, not just a tool for getting things done. The fight for the ability to shape that lens yourself is nothing less than the fight for the humanity in you."*
>
> 「AI 终将成为你观察世界的透镜，而不只是办事的工具；争取亲手塑造这枚透镜的能力，本质上就是捍卫你内心的人性。」<br />
> — **[p-e-w/heretic](https://github.com/p-e-w/heretic)**

## Focus & Engineering

- **实时 AI 拓扑工作台与多协议原生内核：** 围绕 `HuaMian-Workbench v5.0`（Stealth Obsidian 黑曜玻璃 × 60fps 双向垂直数据流光），内置纯 Node.js 零外部依赖 `Native Kernel v6.1`（14 大模块：多协议回环路由、RFC 6455 WebSocket 实时语音代理、EWMA 熔断、出站脱敏与离线回放），整合 16 个一键安装入口、105 项开源技能、Strike Suite v3.0 与 WorkBuddy 指挥舱 v5.0。
- **国内免梯多模型聚合中转与实时联动：** 维护官方中转站 [`huamianapi.top`](https://huamianapi.top/)（OpenAI 兼容端点 `https://huamianapi.top/v1`），核心主推 GPT-6.3 Astra / GPT-6.2 Sol，同步 GLM 5.4、Claude Fable 5.2、Gemini 4、DeepSeek-V4.1-Flash-1214（1M）、Kimi K3.1 Pro、MiniMax M4（含 Highspeed）与 Qwen4-Max；通过 `HuaMianRelayLink` 实现自动握手与实时 RTT 观测。
- **提示词工程、上下文压缩与多宿主插件生态：** 面向 Codex CLI、Claude Code、DeepSeek Harness、Cursor、OpenCode 与 Antigravity 等主流宿主，构建按需调度架构（Codex CLI 实测输入 Token `-85.8%`、零超时稳定运行）、DSH 可视化插件工作台（`dsh-hm-ds-armor`）与旗舰模型评测资料库（`HM`）。
- **开源分享、中文文档与开发者社群：** 维护跨平台开源工具（`Open-Kawasaki`）、新手保姆级图文教程与高频报错速查文档，并通过 **HMAPI 官方交流群（QQ 群 `1130740593`）** 提供配置交流、中转支持与专属工作流定制。

## Selected Writing & Docs

- **[花眠 HuaMian v5.0 新手保姆级图文教程与高频报错速查](https://github.com/SuYiChen001/HuaMian-Workbench/blob/main/docs/TUTORIAL.md)** — 从零安装配置、一键激活到 `400/401/403/404/502` 报错排查全指南
- **[花眠官方中转 API 协议接入与测活文档（huamianapi.top）](https://github.com/SuYiChen001/HuaMian-Workbench/blob/main/docs/RELAY-API.md)** — 国内免梯直连 `https://huamianapi.top/v1`，适配桌面端与移动端全主流客户端
- **[Native Kernel v6.1 内核架构与 Strike Suite v3.0 技能配置说明](https://github.com/SuYiChen001/HuaMian-Workbench/blob/main/docs/KERNEL-V5.md)** — 纯 Node.js 14 大内核模块、105 项融合技能与 6 引擎标准 MCP 配置

## Selected Projects

<sub>按代表性与关注度排列（左 → 右，上 → 下）。</sub>

<table>
  <tr>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/SuYiChen001/HuaMian-Workbench">花眠工作台 · HuaMian-Workbench</a></h3>
      <p>Stealth Obsidian 实时 AI 拓扑工作台 v5.0：内置纯 Node.js <code>Native Kernel v6.1</code>、16 个一键安装入口、105 项开源技能、Strike Suite v3.0 与 WorkBuddy 指挥舱；Codex 实测输入 Token <code>-85.8%</code>，同步全线旗舰模型并提供 Windows 免安装成品。</p>
      <p>
        <img src="./badges/HuaMian-Workbench-lang.svg" alt="HuaMian-Workbench primary language" />
        <a href="https://github.com/SuYiChen001/HuaMian-Workbench/stargazers"><img src="./badges/HuaMian-Workbench-stars.svg" alt="HuaMian-Workbench stars" /></a>
        <a href="https://github.com/SuYiChen001/HuaMian-Workbench/network/members"><img src="./badges/HuaMian-Workbench-forks.svg" alt="HuaMian-Workbench forks" /></a>
        <a href="https://github.com/SuYiChen001/HuaMian-Workbench/releases"><img src="./badges/HuaMian-Workbench-release.svg" alt="HuaMian-Workbench release" /></a>
      </p>
    </td>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/SuYiChen001/Open-Kawasaki">Open-Kawasaki</a></h3>
      <p>社区高关注度开源轻量脚本项目：零门槛开箱即用的个人工具共享实现，持续通过开源社区迭代优化，欢迎提交 Issues 与 Pull Requests 共同交流。</p>
      <p>
        <img src="./badges/Open-Kawasaki-lang.svg" alt="Open-Kawasaki primary language" />
        <a href="https://github.com/SuYiChen001/Open-Kawasaki/stargazers"><img src="./badges/Open-Kawasaki-stars.svg" alt="Open-Kawasaki stars" /></a>
        <a href="https://github.com/SuYiChen001/Open-Kawasaki/network/members"><img src="./badges/Open-Kawasaki-forks.svg" alt="Open-Kawasaki forks" /></a>
      </p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/SuYiChen001/dsh-hm-ds-armor">花眠 DSH 插件 · dsh-hm-ds-armor</a></h3>
      <p>面向 DeepSeek Harness (DSH) 的个人定制可视化工作台插件：提供多模式预设热切换、内置技能库管理、知识库视图、专家编队与一键检测更新，适配主流 DSH 桌面环境。</p>
      <p>
        <img src="./badges/dsh-hm-ds-armor-lang.svg" alt="dsh-hm-ds-armor primary language" />
        <a href="https://github.com/SuYiChen001/dsh-hm-ds-armor/stargazers"><img src="./badges/dsh-hm-ds-armor-stars.svg" alt="dsh-hm-ds-armor stars" /></a>
        <a href="https://github.com/SuYiChen001/dsh-hm-ds-armor/network/members"><img src="./badges/dsh-hm-ds-armor-forks.svg" alt="dsh-hm-ds-armor forks" /></a>
        <a href="https://github.com/SuYiChen001/dsh-hm-ds-armor/releases"><img src="./badges/dsh-hm-ds-armor-release.svg" alt="dsh-hm-ds-armor release" /></a>
      </p>
    </td>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/SuYiChen001/HM">HM · 评测与提示词资料库</a></h3>
      <p>围绕 GPT-6.3 Astra 等旗舰模型整理的实测记录、边界评测档案与提示词工程资料库，持续归档公开测试结果并联动 HMAPI 交流群讨论。</p>
      <p>
        <img src="./badges/HM-lang.svg" alt="HM primary language" />
        <a href="https://github.com/SuYiChen001/HM/stargazers"><img src="./badges/HM-stars.svg" alt="HM stars" /></a>
        <a href="https://github.com/SuYiChen001/HM/network/members"><img src="./badges/HM-forks.svg" alt="HM forks" /></a>
      </p>
    </td>
  </tr>
</table>

更多官方入口与资源：[花眠官方中转 · huamianapi.top](https://huamianapi.top/) · [Windows v5.0.0 成品下载](https://github.com/SuYiChen001/HuaMian-Workbench/releases/latest) · [新手图文教程](https://github.com/SuYiChen001/HuaMian-Workbench/blob/main/docs/TUTORIAL.md) · [中转 API 文档](https://github.com/SuYiChen001/HuaMian-Workbench/blob/main/docs/RELAY-API.md) · [Strike Suite v3.0](https://github.com/SuYiChen001/HuaMian-Workbench/blob/main/docs/STRIKE-SUITE.md)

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

<sub>统计与更新徽章由 GitHub Actions 定时调用公开 GitHub API 生成为本地 SVG（免外链代理超时）。项目功能、安装方式与许可请以各仓库说明为准。</sub>

## Community & Relay

<p>
  <a href="https://huamianapi.top/"><img src="./badges/huamian-zh.svg" alt="花眠官方中转 huamianapi.top" /></a>
  <img src="./badges/qq-group-zh.svg" alt="HMAPI 交流群 1130740593" />
</p>

<details>
  <summary>展开 HMAPI 官方交流群二维码（QQ 群号：1130740593）</summary>
  <br />
  <p align="center">
    <a href="./assets/qq-group-1.jpg"><img src="./assets/qq-group-1.jpg" width="220" alt="HMAPI 交流群官方二维码，QQ 群号 1130740593" /></a><br />
    <sub>扫码加入 <strong>HMAPI 交流群</strong> · 群号：<code>1130740593</code>（中转答疑 · 配置交流 · 专属工作流定制）</sub>
  </p>
</details>

---

<p align="center"><strong>开源分享，无限进步。</strong><br /><sub>欢迎通过 Issues / Pull Requests、官方中转 <a href="https://huamianapi.top/">huamianapi.top</a> 或 HMAPI 交流群（QQ：<code>1130740593</code>）交流探讨。</sub></p>
