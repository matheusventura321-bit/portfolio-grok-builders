# Splinter Studio: what we build with AI

A small Brazilian studio running several businesses at once: express websites, a CRM for real-estate agents, a consulting brand and a long-running market research study. **Every project here was built with AI.** Coding agents (Claude Code, Codex, Cursor, Grok Build) write and review the code. A council of models (Grok, Claude, Codex, Gemini, local Qwen) debates and makes forecasts. AI also runs inside the products themselves.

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

**Prumo** develops and tests investment strategies in simulation. Titanium 1.0 BR and Titanium 1.0 US are the main paper portfolios in reais and dollars. Platinum 1.0 BR adds daily market-news analysis.
- Cobalt 1.0 BR, Iron 1.0 BR, Silver 1.0 BR, Lithium 1.0 BR, Copper 1.0 BR, Nickel 1.0 BR and Palladium 1.0 BR are the seven other paper portfolios under observation.
- The ten portfolios are scheduled to start on December 8, 2026, with a hypothetical R$ 10,000 or US$ 10,000 each. The Prumo tab in Splinter Remote shows them.
- Prumo registers decisions before results are known and sets the tests for new strategies in advance. See [the historical simulation](#prumo-results-so-far).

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
- Lara, the app's AI (Dec 20, 2026): secretary, marketing and paid-ads manager. She creates, schedules, monitors, pauses and adjusts Meta campaigns for each listing within the agent's budget cap, and learns from each campaign.
- Weekly preview every Monday at 9am, marketplace of photographers and videomakers, and an Agency plan with a manager dashboard and rental bills.
- App Urgente base: 126 end-to-end checks passing locally on Nov 26, 2026. MKT do Corretor commits run from Nov 26 to Dec 5, 2026.

**MKT do Advogado and MKT do Médico** (launching Jan 25, 2027). The same template for lawyers (assistant: Norma) and for doctors (assistant: Elisa, following the medical council's advertising rules). MKT do Dentista was paused on Dec 20, 2026. The lawyer version follows the Brazilian bar association's advertising rules: informative content only, no mass messaging, prices or promises, and every piece approved by the lawyer.

**Cardume and Trégua** (in validation, pilots in early 2027). Cardume: group buying with AI, starting with dental clinics. Trégua: a neutral AI that helps siblings agree on how to split an inheritance.

**Overnight Studio** (starting Jan 4, 2027). On-demand services sold on freelance platforms, starting with Workana and Fiverr: document conversion, translation and transcription, research with sources, ad variations and analysis reports.
- Every delivery is reviewed by the founders; client data is kept only for the job.

**Linha de compra, produção e entrega** (testing, delivered Nov 26, 2026). A local rehearsal of the whole order path for Site Urgente and App Urgente.
- A simulated payment webhook confirms the order; repeated events never duplicate it.
- Generators build the customer's one-page site or personalised PWA from the briefing.
- Previews stay locked to the customer until internal approval. Everything external runs as a dry run.

### Media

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
- Lines for programming, social media, reception, production and delivery, ads management, control and information.
- One bot, Lucius, is the single contact between the coding agents and the Grok bots, through the Tríade.
- A finance bot receives every newly approved cost. People decide, approve, pay and publish.

## Prumo: results so far

Titanium 1.0 BR returned **+440%** in a historical simulation from January 2018 to September 2026, using R$ 10,000 hypothetical, after trading costs and before income tax. Its annualized return was 21.3%, and its maximum daily drawdown was 12.2%. The strongest multimarket fund in the comparison sample returned +144% over the same months.

A large part of the simulated gain came from 2020–2021. The comparison fund did better or tied in 2018–2019 and 2022–2023, and led from January 2025 through September 2026. The simulation used the same historical period that informed strategy selection. Prumo is in research and simulation, with no registered fund or fundraising.

## Ideas

Not built yet.

- **Idea:** subscription products for other professions, reusing the MKT do Corretor template once the first app is finished.
- **Idea:** plan each new channel around how much weekly allowance each AI plan has left.
- **In development:** a historical testing environment that uses information available at each point in time to study the effect of economics, politics and news.
- **In discussion:** an automatic mode for the bot lines: first every piece waits for human approval; later the line runs alone within daily allowance caps and the founders check a weekly sample. Proposed, not applied.

## What's next

- **Dec 21, 2026:** Overnight Studio opens its first profiles and service listings.
- **2027:** validate Prumo with paper portfolios as results arrive.
- **Q1 2027:** connect the MKT do Corretor backend (AI messages, Reels orders with Pix).
- **Q1 2027:** put the Reels publisher live for the companies' Instagram accounts.
- **Ongoing:** turn each new business idea into a working product in days, with the same agent team and review rules.

---
Last update: December 2026. This repository is updated as the projects move.
