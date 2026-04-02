## blockforecasthq

Solo founder. Building at the intersection of onchain data and autonomous AI.

Started with a Solana trading terminal. Iterated three times. Now building autonomous prediction markets. Each version absorbed everything the last one taught — the data pipelines, the execution infrastructure, the risk scoring — and pushed it further.

---

### The Journey

**BlockForecast started as a Solana trading problem.**

Solana mints 20,000 tokens a day. 95% are scams. The first version was a risk intelligence terminal — a 12-point scoring engine called the Omniverse Matrix that analyzed every new token for rug indicators: mint authority, liquidity drain patterns, whale concentration, wash trading, developer dumps. Tokens got bucketed: Live, Watchlist, or Graveyard.

V2 made it real-time. Live market ticker, 2-second polling across all components, a gainers leaderboard, and an automatic BirdEye → BitQuery fallback so the terminal never went dark.

V3 was a full rebuild in Next.js — faster, server-side, with a Kafka protobuf stream for sub-second token detection and Jito MEV-protected execution bundles so entries couldn't be front-run.

By V3 it was clear the infrastructure was strong enough to do something harder.

**V4 is the pivot: autonomous prediction markets.**

Take everything learned building three versions of a high-frequency trading terminal — the data ingestion, the execution engine, the risk scoring — and apply it to a fundamentally different problem: can you remove humans from the prediction market resolution loop entirely?

The answer is the AI oracle: 7 independent agents from 7 providers, running in parallel, never seeing each other's answers, reaching consensus in ~12 seconds. No human touches the outcome.

---

### Projects

| Repo | What it is |
|------|-----------|
| [oracle-launcher-bags](https://github.com/gr8estman/oracle-launcher-bags) | Bridge: BlockForecast oracle consensus → Bags.fm token launch on Solana. Bags Hackathon submission. |
| [blockforecast-v4](https://github.com/gr8estman/blockforecast-v4) | Prediction market platform docs — hybrid LSMR/CLOB engine, 7-agent AI oracle, MetamorphosisEngine. |
| [blockforecast-v3](https://github.com/gr8estman/blockforecast-v3) | Solana terminal V3 — Next.js, Kafka sniper, Jito MEV bundles, rug analysis suite. |
| [blockforecast-v2](https://github.com/gr8estman/blockforecast-v2) | Solana terminal V2 — real-time dashboard, 2s live polling, BirdEye/BitQuery fallback. |
| [BlockForecast](https://github.com/gr8estman/BlockForecast) | Solana terminal V1 — 12-Point Omniverse Matrix, Ghost Mode paper trading, DeepChain forensics. |

---

### Stack

**Trading / Execution** — Solana web3.js · Jupiter API · Jito bundles · pump.fun · Kafka protobuf stream  
**Data** — BirdEye · BitQuery · Helius RPC · DexScreener · D3.js  
**Backend** — TypeScript · Express · Fastify · PostgreSQL · SQLite · WebSocket  
**Frontend** — Next.js 16 · React 19 · Vite · Tailwind v4  
**AI** — Gemini · DeepSeek · Anthropic · OpenAI · Perplexity · Groq — multi-agent orchestration  
**Onchain** — Solidity · UUPS proxies · Base L2 · ERC-7201  

---

### By the numbers

Built entirely solo. Zero external funding. 100+ organic followers pre-launch. 1M+ views on the intro video.

---

[blockforecast.io](https://blockforecast.io) · [@blockforecasthq](https://x.com/blockforecasthq)
