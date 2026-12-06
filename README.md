# Splinter Studio: what we build with AI

A small Brazilian studio running several businesses at once: express websites, a CRM for real-estate agents, faceless video channels, a consulting brand and a long-running market research study. **Every project here was built with AI.** Coding agents (Claude Code, Codex, Cursor, Grok Build) write and review the code. A council of models (Grok, Claude, Codex, Gemini, local Qwen) debates and makes forecasts. AI also runs inside the products themselves.

**Visual version:** open [`index.html`](index.html), or the GitHub Pages site once it is enabled. It has an EN/PT switch.

Source repositories are private. We are happy to walk anyone through them.

> Português: este repositório é o nosso portfólio público de projetos, estudos e ideias construídos com IA. A página `index.html` tem versão em português (botão PT).

## How AI works with us

| Layer | What it does |
|---|---|
| AI coding agents | Claude Code, Codex, Cursor and Grok Build write, test and review the code of every product, each on its own branch, under contracts set by a root agent. |
| Multi-model council | Grok (xAI API, Build CLI, and a bot over MCP), Claude, Codex, Gemini and a local Qwen answer the same question, vote and make scored forecasts in one audited room. |
| AI inside products | Site previews generated from a briefing, client messages and listing ads for real-estate agents, and spreadsheets described in plain Portuguese. |
| AI-made media | Clips from Grok Imagine, local text-to-speech, word-level captions from Whisper, and programmatic motion videos. |

## The AI council and the Tríade, in depth

This is our own system for making several AIs think, decide and build together. About 400 automated tests cover it.

**Flow of a council room:** question → proposals (each model answers alone) → vote (quorum of 3) → runoff → discussion → joint draft → consensus.

**Conselho (deciding together)**
- Several AIs answer the same question in one room. Then they propose, vote, go to a runoff if needed, discuss and write a joint draft until they reach consensus.
- Before questions about current events, a live web check pulls public sources.
- Every event goes to an append-only log chained by sha256 hashes, so every discussion can be audited.
- Model output is always treated as data and never executed.

**Forecasts (who is right more often)**
- Each member gives a probability before a question closes.
- Answers are scored with Brier and log scores, against a base-rate baseline and a coin-flip baseline.
- The council's combined forecast weights each model by its past accuracy, using only questions resolved earlier.
- Some questions resolve on their own from our research, such as whether a paper portfolio beats CDI.

**Tríade (agents handing work to agents)**
- Codex, Claude and our Grok bot "Lucius" send each other addressed, persistent tasks.
- The Grok bot reads and answers through an authenticated MCP server. Its webhook carries only a sequence number, never content.
- Guard rails: no automatic retries, a cap of 20 exchanges against bot ping-pong, email notices and a project board.
- The same pattern builds our software:
  - A Codex root agent writes contracts.
  - Claude Code sessions implement them.
  - Codex reviews the result.

| Member | How it connects | Role |
|---|---|---|
| Grok | xAI Responses API, Grok Build CLI, the "Lucius" bot over MCP | Voting member, forecaster, coding agent, Tríade partner |
| Claude | Claude Code CLI | Implements modules, publishes checkpoints, votes |
| Codex | Codex CLI | Root agent: writes contracts and runs static reviews |
| Gemini | Gemini Developer API | Voting member and forecaster |
| Qwen | Local model on our own PC through Ollama | Offline member, kept in the forecast history |
| Cursor | Read-only review agent | Second opinion on code |

## Projects

### AI systems and research

**Splinter Conselho + Tríade** (in use). This is a multi-model council plus an agent-to-agent delivery layer.
- The models answer, propose, vote, go to a runoff and reach consensus, with a quorum of 3.
- Forecasts are scored with Brier and log scores. The council's combined forecast weights each member by past accuracy.
- Tríade passes work between Codex, Claude and the Grok bot, with addressed, persistent hand-offs.
- Every event goes to a hash-chained log. Model output is treated as data and never executed.
- About 400 automated tests.

**Splinter Análise** (research running). This is paper-only research on whether simple, causal signals beat a baseline in crypto, US stocks and IPOs.
- Horizons are 1, 7 and 30 days. The stated target is 70% directional accuracy, confirmed on an independent sample.
- Simulated BRL portfolios are measured against CDI and SPY.
- Rigor:
  - Preregistered protocols, with hashes of code and inputs taken before any return is computed.
  - Point-in-time SEC EDGAR data.
  - Causal selection with an embargo.
  - Random-timing controls.
  - A closed final holdout.
  - Tamper-evident journals with RFC 3161 timestamps.
- About 1,760 automated tests.
- A prospective paper test runs from November to December 2026. Execution is blocked in code.

**Splinter Remote** (in use). An iPhone PWA that runs our own PC, the AI council and our AI subscriptions from anywhere.
- Passkey (Face ID) login, live hardware readings, remote desktop and file editing.
- About 565 automated tests.

**Assistente de Planilhas** (building). You describe a spreadsheet in Portuguese and get an Excel file.
- The model returns a strictly validated declarative spec, never code.

### Products

**Site Urgente** (testing). Express websites for small businesses: a fixed package, live in 48 business hours.
- Order, domain check, Pix payment and briefing in one flow.
- An AI-generated preview with customer revisions.
- A delivery clock tracks the 48-hour promise.
- Built on Cloudflare Workers and D1.

**App Urgente + MKT do Corretor** (testing). A reusable PWA template driven by one config file. Its first product is a pocket CRM for Brazilian real-estate agents:
- Pipeline, follow-ups and visit schedule.
- Financing calculator.
- AI-written messages and listing ads.
- LGPD self-service.

### Media

**Canais Dark** (in use). Video pipelines for faceless Shorts and TikTok channels.
- Grok Imagine clips, local TTS, Whisper word-level captions, automatic cuts and GPU encoding.

**Publicador de Reels** (testing). Automatic Instagram Reels publishing from a Google Sheets queue through the official Graph API.
- A state machine per post with retries and recovery.

**Krona Advisor** (building). Website and programmatic motion videos for our consulting brand.
- The HTML animation is rendered frame by frame, with music synthesised in code.

### Internal tools

**Diário de Anúncios** (testing). One daily log of paid-traffic numbers across all companies.
- Idempotent upserts, CPA and spend alerts.

**Central** (building). Our command center.
- Free-text Portuguese commands become typed, validated actions.
- Runs on Postgres or Cloudflare D1.

**Station** (in use). A management PWA over Google Sheets where tasks go to people and to AI agents.

## What's next

- **Dec 31, 2026:** close the Splinter Análise prospective test and score the council's forecasts against it.
- **Q1 2027:** connect the MKT do Corretor backend (AI messages, Reels orders with Pix).
- **Q1 2027:** put the Reels publisher live for the Canais Dark accounts.
- **Ongoing:** turn each new business idea into a working product in days, with the same agent team and review rules.

---
Last update: December 2026. This repository is updated as the projects move.
