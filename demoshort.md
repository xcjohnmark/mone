# neatHack 2-Minute Demo Video Script (`mone`)

**Target Duration:** 1 minute 50 seconds (Hard ceiling: 2:00)  
**Total Word Count:** ~260 words (Paced at ~135 WPM for natural speech)  
**Tone:** Confident, fast-paced, professional builder  

---

## Screen Recording Layout
* **Tabs open in Chrome:**
  1. **Web Dashboard:** [mone-agent.vercel.app/agent](https://mone-agent.vercel.app/agent)
  2. **neatlogs Dashboard:** [app.neatlogs.com](https://app.neatlogs.com) (Waterfall & failure traces)
  3. **Entire / GitHub:** [github.com/xcjohnmark/mone](https://github.com/xcjohnmark/mone) (Checkpoints)
  4. **cfo.ai Workspace:** [app.cfo.ai](https://app.cfo.ai) (Financial model)
* **Terminal:** Open at project root with commands ready.

---

## Timeline & Word-for-Word Script

### [0:00 – 0:25] Hook & The Problem (25s · ~55 words)
> **[VISUAL: Show Web Dashboard at `mone-agent.vercel.app/agent` — scrolling active weather signals]**
>
> *"This is **mone** — an autonomous quantitative trading agent that bridges Google DeepMind’s WeatherNext forecasting with prediction markets on Kalshi and Polymarket under a non-custodial BYOK architecture.*
>
> *Weather contracts have exploded in volume, but most participants trade on gut feeling. mone extracts institutional statistical edge from 63-member ensemble weather models to trade mispriced contracts autonomously."*

---

### [0:25 – 0:55] Core Execution: Terminal & Web Dashboard (30s · ~70 words)
> **[VISUAL: Switch to Terminal, run commands cleanly]**
>
> *"In the terminal, a trader has complete non-custodial control. I can inspect WeatherNext’s ensemble probabilities:*
>
> *(Run: `mone forecast Miami`)*
>
> *WeatherNext analyzes 63 members, calculating an 85.7% rain probability and flagging a 32% statistical edge. Now let’s execute:*
>
> *(Run: `mone trade SATX --capital 15 --side YES`)*
>
> *mone verifies our stop-loss guardrails, calculates Kelly sizing, and routes the order to the exchange in milliseconds."*

---

### [0:55 – 1:20] neatlogs Observability & Self-Healing Recovery (25s · ~60 words)
> **[VISUAL: Switch to neatlogs Tab — click open trace waterfall]**
>
> *"Every trading cycle is instrumented end-to-end with **neatlogs**.*
>
> *We trace the full span tree: settlement checks, weather ingestion, edge evaluation, and order placement.*
>
> *(Click Failure Recovery trace):*
> *When Google Cloud GCS resets connection, mone’s self-healing layer catches the error, emits an alert span to neatlogs, automatically fails over to Open-Meteo, and completes the trade with zero downtime."*

---

### [1:20 – 1:40] Entire Checkpoints & The Agent Improved (20s · ~45 words)
> **[VISUAL: Switch to GitHub Repo / Entire Checkpoints tab]**
>
> *"Throughout the build, we used **Entire** for continuous checkpointing and context tracking across every milestone.*
>
> *To prove **'The agent improved'**, we benchmarked sequential vs concurrent execution: unoptimized polling took 12.7 seconds; vectorizing our math slashed latency to 1.8 seconds — an **85.6% speedup** verified by Entire."*

---

### [1:40 – 1:55] cfo.ai Unit Economics & Business Model (15s · ~35 words)
> **[VISUAL: Switch to cfo.ai Tab — show revenue, margins, and runway cards]**
>
> *"Finally, we modeled mone’s business on **cfo.ai**.*
>
> *Because we use non-custodial BYOK, we hold zero user funds. Offering $10 activity passes and $49 Pro tiers yields an **89.8% gross margin** and an **18-month runway** on a $150k budget."*

---

### [1:55 – 2:00] Outro (5s · ~10 words)
> **[VISUAL: Quick cut back to Live Web Dashboard showing 'Agent Active']**
>
> *"mone is open source, live on Vercel, and production ready. Thanks for watching!"*

---

## Timing Cheat-Sheet

| Timestamp | Screen Focus | Key Spoken Point |
| :--- | :--- | :--- |
| **0:00 – 0:25** | Web Dashboard | Problem & Google WeatherNext edge |
| **0:25 – 0:55** | Terminal CLI | `mone forecast` & `mone trade` execution |
| **0:55 – 1:20** | neatlogs Dashboard | Full span waterfall + 503 self-healing failover |
| **1:20 – 1:40** | GitHub / Entire | Checkpoints + 85.6% benchmark speedup |
| **1:40 – 1:55** | cfo.ai Canvas | 89.8% gross margin, $10-$49 pricing, 18mo runway |
| **1:55 – 2:00** | Live Web Dashboard | Outro & link |
