<p align="center">
  <img src="./assets/header.svg" width="100%" alt="Oleg Gaponov: Native macOS utilities and AI-agent systems">
</p>

<p align="center">
  <a href="https://t.me/aidevsecopsbot"><strong>Telegram (@aidevsecopsbot)</strong></a>
  &nbsp;·&nbsp;
  <a href="https://x.com/ViceBuilder"><strong>X (@ViceBuilder)</strong></a>
  &nbsp;·&nbsp;
  <a href="https://www.youtube.com/@SynapseAIBlog"><strong>YouTube (SYNAPSE // AI &amp; Web3)</strong></a>
</p>

---

### Shipped Projects

| Project | Stack | What it does |
| :--- | :--- | :--- |
| **[MyNotch](https://github.com/LookForExcuses/mynotch)**<br><a href="https://mynotch.vercel.app">mynotch.vercel.app</a> | `Swift` `SwiftUI` `AppKit` | Dynamic Island for the MacBook hardware notch: album-tinted sound waveform in iPhone 16 Pro Max style, AirPods &amp; Apple Watch battery levels, Calendar meetings, Pomodoro timer, and a local CLI (`AGENTS.md`) so AI agents can track subscriptions. |
| **[Snowtop](https://github.com/LookForExcuses/snowtop)**<br><a href="https://snowtop-chi.vercel.app">snowtop-chi.vercel.app</a> | `Swift` `AppKit` | Lightweight macOS menu-bar app that renders falling snow settling and piling up along the top edges of open application windows. |
| **[zakupki-agent](https://github.com/LookForExcuses/zakupki-agent)** | `Python` `Telegram` | Local public-procurement research agent: collects tender documents, extracts structured summaries with source citations, and delivers digests to Telegram. |

### Engineering Focus

- **Native macOS Craft:** pure SwiftUI and AppKit binaries (~1.5 MB, zero Electron/WebView overhead) integrating directly with `IOKit`, `EventKit`, `SPBluetoothDataType`, and `Carbon HIToolbox`.
- **Agent-Friendly Software:** designing desktop tools with deterministic local JSON stores, atomic CLI utilities, and `AGENTS.md` contracts so Claude Code, Codex CLI, and Gemini CLI can operate them safely.
- **Pragmatic Quality:** minimal dependencies, clean domain separation, and automated test suites guarding every release.
