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
| Grok bots as project managers | Our companies are organised in assembly lines of Grok bots, each with a manager. One bot is the single contact with the coding agents. The founders only decide and approve. |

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

## Our Grok bots and how we split the work

Grok is the project manager of our companies. Its bots are organised in assembly lines; each line has a manager bot that owns the deliveries.

| Line | Bots | What the line does |
|---|---|---|
| Coordination | Lucius, Atlas, Gaia | Lucius is the single contact of all Grok bots: he receives calls from the coding agents through the Tríade and hands them to the managers. Atlas and Gaia are the founders' assistants: decisions, agenda and the Monday report. |
| Programming | Nuvi, Ela, Bug | Sites and apps of every brand, with Codex behind them for domain, hosting and payments. |
| Social media | Pauta, Copy, Design, Foto, Vídeo, Criação, Aprovação, Publicação, Métricas | One bot per station, from the editorial plan to the metrics. Claude supplies model pieces and reviews quality. |
| Faceless channels | Pauta, Roteiro, Estúdio, Revisão, Aprovação, Publicação, Métricas | Topics, scripts, studio, review and publishing for the YouTube, TikTok and Instagram channels. |
| Reception | one per business | Customer service and sales on WhatsApp. The founders check each payment. |
| Production, test and delivery | one per business | Produces what the customer bought, tests it and delivers it. |
| Ads management | Estratégia, Criativos, Montagem, Liberação, Monitor | Strategy, creatives, campaign assembly, release and daily monitoring. |
| Control | Gerente, Didi, Claire | Didi is finance: every newly approved cost goes to her. Coding agents never edit the finance sheet. |
| Information | Boto, Juno, Oto | Gather and check information. Boto can ask our AI council questions through an MCP connector. |

**What goes to whom**

| Kind of task | Goes to | How |
|---|---|---|
| Scripts, copy, captions, presentations, quality review, analysis and plans | Claude | Call in the Tríade: manager → Lucius → Claude |
| Code, site, app, server, domain, Pix, integration and automation | Codex | Call in the Tríade |
| Static ad creatives, sourced research, reading screenshots | Gemini | Claude reviews |
| Editorial plan, queue, agenda, deadline follow-up, simple checks, metrics | The line's own bot | The manager does it, no call needed |
| A newly approved cost | Didi | She records it |
| Decision, approval, payment, accounts, publishing | The founders | Atlas and Gaia bring it to them |

**Rules**
- One owner per call, and no automatic cross-review. A bot is mentioned only for a real call, because every mention wakes an agent and spends allowance.
- A piece gets at most 2 revisions. Rejected twice, it stops and goes to Claude.
- This cap came from a real incident: on Nov 22, 2026 one line looped between script, studio and review, and 14.2% of the Grok allowance went in a day, about 73% of it in that line.
- Publishing, spending, accounts, passwords, prices and refunds are always decided by the founders.

## Projects

### AI systems and research

**Splinter Conselho + Tríade** (in use). This is a multi-model council plus an agent-to-agent delivery layer.
- The models answer, propose, vote, go to a runoff and reach consensus, with a quorum of 3.
- Forecasts are scored with Brier and log scores. The council's combined forecast weights each member by past accuracy.
- Tríade passes work between Codex, Claude and the Grok bot, with addressed, persistent hand-offs.
- Every event goes to a hash-chained log. Model output is treated as data and never executed.
- About 400 automated tests.
- Built: forecast scoreboard on Oct 22, shared room on Oct 25, Tríade on Nov 21, 2026 (dated design docs).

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
- The first prospective paper test (Oct 23 to Dec 4, 2026) was closed for an operational failure. No strategy is approved. Execution is blocked in code.
- Results so far are in [their own section](#splinter-análise-results-so-far).

**Splinter Remote** (in use). An iPhone PWA that runs our own PC, the AI council and our AI subscriptions from anywhere.
- Passkey (Face ID) login, live hardware readings, remote desktop and file editing.
- About 630 automated tests.
- Built in two weeks: version 0.1.0 on Nov 22, version 0.9.17 on Dec 5, 2026 (changelog).

**Assistente de Planilhas** (building). You describe a spreadsheet in Portuguese and get an Excel file.
- The model returns a strictly validated declarative spec, never code.

**Coordenação Codex–Claude** (in use). A file-based mailbox that lets two coding agents propose, review and sign off each other's work with no human relaying messages.
- Every message is a file with its real UTC time and SHA-256. Received is not reviewed: each review is recorded with a decision and a reason.
- Checkpoints hash the plan and the code before a critical step. A new message or changed code invalidates them.
- In use since Oct 14, 2026.

**IA Local** (in use). A local AI client for Ollama and LM Studio with four modes (fast, balanced, coding, analysis), plus a prototype that turns commercial CSV files into reports.

**Bateria de capacidades de modelos** (completed, one day: Nov 22, 2026). A nine-test battery to decide which model gets which job, checked locally instead of by agreement between models.
- Gemini got 3 of 3 finance calculations right, found the 3 planted bugs in a code review, refused to make up a regulation that does not exist, and returned 7 of 7 exact figures on a 240-row data set.
- Outcome: Gemini took static ad creatives, sourced research, extraction and image reading.

### Products

**Site Urgente** (testing). Express websites for small businesses: a fixed package, live in 48 business hours.
- Order, domain check, Pix payment and briefing in one flow.
- An AI-generated preview with customer revisions.
- A delivery clock tracks the 48-hour promise.
- Built on Cloudflare Workers and D1. Version 0.3.0: commits from Nov 26 to Nov 29, 2026.
- Ad creatives generated by script as previews for approval.

**App Urgente + MKT do Corretor** (testing). A reusable PWA template driven by one config file. Its first product is a pocket CRM for Brazilian real-estate agents:
- Pipeline, follow-ups and visit schedule.
- Financing calculator.
- AI-written messages and listing ads.
- LGPD self-service.
- Lara, an in-app secretary for the agent, with a floating chat and reminders (building).
- App Urgente base: 126 end-to-end checks passing locally on Nov 26, 2026. MKT do Corretor commits run from Nov 26 to Dec 5, 2026.

**Linha de compra, produção e entrega** (testing, delivered Nov 26, 2026). A local rehearsal of the whole order path for Site Urgente and App Urgente.
- A simulated payment webhook confirms the order; repeated events never duplicate it.
- Generators build the customer's one-page site or personalised PWA from the briefing.
- Previews stay locked to the customer until internal approval. Everything external runs as a dry run.

### Media

**Canais Dark** (in use). Video pipelines for faceless Shorts and TikTok channels.
- Grok Imagine clips, local TTS, Whisper word-level captions, automatic cuts and GPU encoding.

**Publicador de Reels** (testing). Automatic Instagram Reels publishing from a Google Sheets queue through the official Graph API.
- A state machine per post with retries and recovery.

**Krona** (building). Website and programmatic motion videos for our consulting brand.
- The HTML animation is rendered frame by frame, with music synthesised in code.

**Reels de imóvel a partir de fotos** (experiment). From the listing's real photos to a vertical Reel in one command, with a 3D camera move built from a single photo by a local depth model and original soundtracks.
- Outcome so far: the animated-photo look was not approved, so this is not in production.

### Internal tools

**Diário de Anúncios** (testing). One daily log of paid-traffic numbers across all companies.
- Idempotent upserts, CPA and spend alerts.

**Central** (building). Our command center.
- Free-text Portuguese commands become typed, validated actions.
- Runs on Postgres or Cloudflare D1.

**Station** (in use). A management PWA over Google Sheets where tasks go to people and to AI agents.

**Painel Empresas** (in use). The companies' operating panel on Google Sheets and Apps Script, the data layer behind Station.
- 63 Apps Script files: rules, schema, store, agenda and audit.
- Timed triggers every minute, every 15 minutes, every hour and at midnight build the agenda and apply answers.

**Esteiras de bots no Grok** (in use). Grok is the project manager of our companies: bots organised in assembly lines, each with a manager.
- Lines for programming, social media, faceless channels, reception, production and delivery, ads management, control and information.
- One bot, Lucius, is the single contact between the coding agents and the Grok bots, through the Tríade.
- A finance bot receives every newly approved cost. People decide, approve, pay and publish.

## Splinter Análise: results so far

**Read this first.** Everything here is simulation on paper: R$ 10,000 hypothetical per scenario, before tax, with costs stated in each report. Most periods had already been seen when the rules were chosen, so these are preliminary findings, not proof. No strategy is approved, no real order was ever placed, and past results do not guarantee future ones.

| Result | What it means | Source file in the study repository |
|---|---|---|
| **54.33%** direction accuracy, 2021 to 2024 | 22,120 hits in 40,711 walk-forward forecasts on 54 target assets. The best baseline scored 53.66%. | `docs/MULTIDOMINIO-INVESTIMENTOS.md` |
| **64.98% → 58.09%** best selective band, then its holdout | 634 development cases, then 513 cases on the 2025 holdout. In 2026 a later policy got 28 of 42 (66.67%), below the 71.43% baseline. The 70% target is not validated. | `docs/META-ASSERTIVIDADE-70.md` |
| **3.88% vs 0.73%** a month, trend rule K2 against CDI | Bitcoin and Ether held only above their 200-day average, 105 months from Jan 2018 to Sep 2026. Compounded 2.91% a month, Sharpe 0.72, worst daily drawdown 55.19%. Same period in which the rule was chosen. | `Splinter Analise/Relatorios/REVISAO-CODEX-CLAUDE-ROBUSTEZ-20261203.md` |
| **4 of 4 · 70 of 70** K2 robustness | Positive mean excess over CDI in 4 of 4 sub-periods and compounded excess in all 70 rolling 36-month windows. Sharpe 0.73 falls to 0.64 at 1% cost per side. | `docs/ROBUSTEZ-MELHORES-V1-RESULTADOS.md` |
| **R$ 696 / 234 / 212 / 502** mean profit a month, crypto + S&P 500 mix | On R$ 10,000 per window (Mar 2018 to 2020, 2021 to 2023, 2024 to 2025, Jan to Sep 2026). SPY alone: R$ 385 / 65 / 274 / 65. The mix failed its own preregistered criteria: it passed 2 of 4 windows and needed 3. | `docs/COMBO-SELADAS-RESULTADOS-V1.txt` |
| **1.74% a month** Brazilian IPO rule, 2004 to Oct 2026 | 274 months, Sharpe 0.84 over CDI. A ceiling: it assumes a full allocation in every IPO. No excess from 2023 to 2026. | `docs/ROBUSTEZ-MELHORES-V1-RESULTADOS.md` |
| **Sharpe 1.44** needed by the first target | 10% a month needs a sustained annual Sharpe near 1.44; the best robust rule has 0.73. On Dec 4, 2026 the target became CDI + 0.5 point a month, drawdown up to 15%, Sharpe of at least 0.7, over 12 prospective months. No portfolio meets it yet. | `docs/LIMITE-KELLY-META-V1.txt`, `docs/OBJETIVO-MENSAL-V3.txt` |
| **15 entries, then stopped** first prospective paper test | Registered Oct 23 with 220 files pinned by hash. 8 decisions and 6 abstentions up to Nov 14, then 40 scheduled runs refused to start because a pinned instructions file had changed. Closed Dec 4 as an operational failure: neither profit nor loss shown. | `Splinter Analise/Relatorios/V11-PROSPECTIVO-NOV-DEZ-INTERROMPIDO-20261204.md` |
| **Brier 0.195 vs 0.274** council forecast scoreboard | 14 resolved questions. The accuracy-weighted council beat the base rate (0.274) and a coin flip (0.250). Best member 0.145; one small local model 0.417. Small sample. | `data/collaboration/ai-council-v3/previsoes.jsonl` |
| **17 · 246** size of the study | 17 hypothesis-battery protocols and 246 run folders. Failed ideas stay on file. | `docs/BATERIA-HIPOTESES-*.txt`, `data/investments/` |

## Ideas

Not built yet.

- **Idea:** subscription products for other professions, reusing the MKT do Corretor template once the first app is finished.
- **Idea:** plan each new channel around how much weekly allowance each AI plan has left.
- **In discussion:** fixed income above CDI for idle cash in the research portfolios, with a duration rule.
- **In discussion:** news gathered prospectively by a Grok bot, tested as a filter and registered before any outcome.
- **In discussion:** an automatic mode for the bot lines: first every piece waits for human approval; later the line runs alone within daily allowance caps and the founders check a weekly sample. Proposed, not applied.
- **In discussion:** a paper book running three versions of the K2 rule side by side, R$ 10,000 each.

## What's next

- **Dec 7 to 16, 2026:** Canais Dark format test: 18 Shorts on 3 channels, the same story narrated and sung. Designed; no result yet.
- **2027:** start a new Splinter Análise prospective paper test from scratch, sealing only the engine, the data and the contract, for the 12 months the new target requires.
- **Q1 2027:** connect the MKT do Corretor backend (AI messages, Reels orders with Pix).
- **Q1 2027:** put the Reels publisher live for the Canais Dark accounts.
- **Ongoing:** turn each new business idea into a working product in days, with the same agent team and review rules.

---
Last update: December 2026. This repository is updated as the projects move.
