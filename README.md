<div align="center">

<img src="assets/banner.png" alt="LitVM TCG Oracle" width="100%" />

# ⚡ LitVM TCG Oracle

**On-Chain Price Oracle for 290,313 Trading Card Products**

Built on [LitVM LiteForge](https://litvm.com/) — Litecoin's EVM-Compatible Layer 2

[![GitHub stars](https://img.shields.io/github/stars/sailorpepe/litvm-tcg-oracle?style=flat-square)](https://github.com/sailorpepe/litvm-tcg-oracle/stargazers)
[![License: BSL 1.1](https://img.shields.io/badge/License-BSL_1.1-blue.svg)](LICENSE)
[![Chain](https://img.shields.io/badge/Chain-LitVM_LiteForge_(4441)-00dcff.svg)](https://explorer.testnet.liteforge.zeeve.net)
[![Products](https://img.shields.io/badge/Products-456%2C716-00ff6a.svg)](https://www.the-undesirables.com/litvm)
[![Price Rows](https://img.shields.io/badge/Price_Data-109%2C091%2C006_rows-f472b6.svg)](#-supported-games)
[![Tests](https://img.shields.io/badge/Tests-196_passing-22c55e.svg)](#-testing)

[Live App](https://www.the-undesirables.com/litvm) · [Block Explorer](https://explorer.testnet.liteforge.zeeve.net) · [API Docs](https://www.the-undesirables.com/docs)

</div>

<div align="center">

<img src="assets/demo.gif" alt="LitVM TCG Oracle Demo" width="480" />

*Live demo — [try it yourself →](https://www.the-undesirables.com/litvm)*

</div>

---

## 🔌 Connect over MCP — one URL, no install

```
https://mcp.the-undesirables.com
```

No install, no account, no API key. It speaks streamable HTTP (MCP protocol `2025-06-18`;
legacy SSE also served). Every tool is free right now: pay-per-call is paused.

**Claude Desktop / Perplexity** — add it as a custom remote connector (Perplexity:
Settings → Connectors → + Custom Connector → Remote).

**Cursor / Windsurf / VS Code** — clients that take a URL in config:

```json
{
  "mcpServers": {
    "tcg-oracle": { "url": "https://mcp.the-undesirables.com" }
  }
}
```

Some of the tools: `search_tcg_products`, `graded_asks`, `jp_summary`, `census_summary`,
`loan_terms_preview`, `sports_board`, `oracle_scorecard`. The server lists them all when you connect.

Search is set-aware — `search_tcg_products("Base Set Charizard")` separates Base Set,
Base Set 2, and Shadowless rather than returning every Charizard printing. Every result
carries a `set` field and a `product_id` you can pass straight to the other tools.

---

## 📑 Table of Contents

- [Connect over MCP](#-connect-over-mcp--one-url-no-install)
- [Overview](#-overview)
- [Supported Games](#-supported-games)
- [Architecture](#️-architecture)
- [Smart Contracts](#-smart-contracts)
- [REST API](#-rest-api)
- [AI Grading Methodology](#-ai-grading-methodology)
- [Tech Stack](#️-tech-stack)
- [Project Structure](#-project-structure)
- [Testing](#-testing)
- [Quick Start](#-quick-start)
- [Links](#-links)
- [Stats](#-stats)
- [License & Commercial Use](#-license--commercial-use)

---

## 🔮 Overview

A trustless price oracle for the $50B+ trading card market — verifying 290,313 priced products on-chain using Merkle proofs (of 456,716 indexed), with a TWAP price feed for the top 50 blue-chip cards.

| Feature | Description |
|---------|-------------|
| **📊 Merkle Price Oracle** | 290,313 priced products (of 456,716 indexed) verified via a single on-chain Merkle root. Anyone can prove any price. |
| **💎 Graded 100** | Top 100 graded cards ranked by PSA premium — switchable by grade (PSA 10–5) |
| **⚡ Price Feed (V2)** | Top 50 blue-chip products, 24-period TWAP ring buffer — the hourly updater skips while the USD source is frozen (since 2026-09-07) |
| **🔍 AI Card Grader** | Retired in October 2026. The website takes no new cards. |
| **🔎 eBay Comps** | Real-time active eBay listings via Browse API for price comparison |
| **🌐 Free REST API** | Search, history, eBay comps — free for any app or agent to consume |
| **🤖 Zero Cloud** | Runs on a Mac Mini. No AWS, no OpenAI. Local AI inference via Ollama. |

---

## 📊 Supported Games

| Category | Category ID | Products | Source |
|----------|-------------|----------|--------|
| ⚡ Pokémon | 3 | 100K+ | TCGplayer market price (USD panel; frozen 2026-09-07) |
| 🧙 Magic: The Gathering | 1 | 120K+ | TCGplayer market price (USD panel; frozen 2026-09-07) |
| 🐉 Yu-Gi-Oh! | 2 | 80K+ | TCGplayer market price (USD panel; frozen 2026-09-07) |
| 🏴‍☠️ One Piece | 64 | 15K+ | TCGplayer market price (USD panel; frozen 2026-09-07) |
| ✨ Disney Lorcana | 71 | 5K+ | TCGplayer market price (USD panel; frozen 2026-09-07) |
| ⚔️ Flesh & Blood | 63 | 10K+ | TCGplayer market price (USD panel; frozen 2026-09-07) |
| 🦎 Digimon | 62 | 8K+ | TCGplayer market price (USD panel; frozen 2026-09-07) |
| ⭐ Star Wars Unlimited | 82 | 3K+ | TCGplayer market price (USD panel; frozen 2026-09-07) |
| 🔥 Dragon Ball | 56 | 5K+ | TCGplayer market price (USD panel; frozen 2026-09-07) |
| + 4 more | — | — | TCGplayer market price (USD panel; frozen 2026-09-07) |

**Total: 456,716 products · 109,091,006 price rows · price history from 2025-07-09 to 2026-09-07**

---

## 🏗️ Architecture

```
                           ┌──────────────────────────────────┐
                           │        LitVM LiteForge           │
                           │       Chain ID: 4441             │
                           │                                  │
                           │  ┌────────────────────────────┐  │
                           │  │   MerklePriceOracle        │  │
                           │  │   290,313 priced products  │  │
      ┌──────────────┐     │  │   1 Merkle root / day      │  │
      │  USD panel   │     │  └────────────────────────────┘  │
      │  (TCGPlayer) │     │                                  │
      │ 456,716 items│────▶│  ┌────────────────────────────┐  │
      └──────────────┘     │  │   TCGPriceOracleV2         │  │
             │             │  │   50 blue-chips            │  │
             ▼             │  │   TWAP (frozen since 09-07)│  │
      ┌──────────────┐     │  └────────────────────────────┘  │
      │  Mac Mini    │────▶│                                  │
      │  SQLite DB   │     └──────────────────────────────────┘
      │  109,091,006 │
      │  price rows  │
      │  FastAPI     │────▶  REST API (search, history, eBay)
      │  Ollama      │────▶  AI Card Grading (retired)
      └──────────────┘
             │
             ▼
      ┌──────────────┐     ┌──────────────────┐
      │  eBay Browse │     │  Next.js App     │
      │  API (comps) │     │  (Cloudflare)    │
      └──────────────┘     │  the-undesirables│
                           │  .com/litvm      │
                           └──────────────────┘
```

---

## 📜 Smart Contracts

> Deployed on **LitVM LiteForge Testnet** (Chain ID `4441`)

| Contract | Address | Purpose | Gas Cost |
|----------|---------|---------|----------|
| **MerklePriceOracle** | [`0x20A8...e80E`](https://explorer.testnet.liteforge.zeeve.net/address/0x20A812309AD14aa39B59aE2791972dfe8dDDe80E) | Merkle root for 290,313 prices | ~91K (1 tx/day) |
| **GradedPriceOracle** | [`0x6cca...2f17`](https://explorer.testnet.liteforge.zeeve.net/address/0x6cca6D7727525595D3A5A1197133086507b82f17) | Graded prices Merkle root (PSA 10–5) | ~94K (1 tx/day) |
| **WeatherEdgeOracle** | [`0x9955...6696`](https://explorer.testnet.liteforge.zeeve.net/address/0x9955afC8AE25405ed9FcE66c23fa8E02eB3b6696) | 10-city weather Merkle root (NWS vs Kalshi) | ~91K (1 tx every 15 min) |
| **TCGPriceOracleV2** | [`0x697b...720E`](https://explorer.testnet.liteforge.zeeve.net/address/0x697bF6AE96fb05a47106abd012C39855A16a720E) | Price feed + TWAP, top 50 cards | ~956K (paused, last write 2026-12-12) |
| **TCGPriceOracle (V1)** | [`0xA79C...5771`](https://explorer.testnet.liteforge.zeeve.net/address/0xA79C6b3922949fcaBb518f56f0B6e68Ca7115771) | Original oracle (retired) | — |
| **GradeNotary** | [`0x36C0...B570`](https://explorer.testnet.liteforge.zeeve.net/address/0x36C02dA8a0983159322a80FFE9F24b1acfF8B570) | AI card grading on-chain notary (NFT), retired with card grading | ~90K |
| **GradingEscrow** | [`0xe784...bB82`](https://explorer.testnet.liteforge.zeeve.net/address/0xe784d2AE4171De8f909eb638a60BE03B2341bB82) | Grading payment, retired: please don't send to it, requests are no longer answered | — |
| **TCGOracleToken** | [`0x8D0A...9AD4`](https://explorer.testnet.liteforge.zeeve.net/address/0x8D0AF701d318Be518F9ca6934B8F76Be24029AD4) | TCGO governance token (1M supply) | — |

### MerklePriceOracle — How It Works

The core innovation: instead of writing 290,313 prices on-chain (impossible gas cost), we build a Merkle tree off-chain and push only the **32-byte root** on-chain. Anyone can verify any individual price by requesting a proof from the API.

```
Leaf encoding (double-hash, OpenZeppelin standard):
  keccak256(bytes.concat(keccak256(abi.encode(productId, categoryId, name, marketPrice, lowPrice))))
```

**Verification flow:**
1. User queries the API for a card's price + Merkle proof
2. User submits the proof to `verifyPrice()` on-chain
3. Contract verifies the proof against the current root
4. Returns `true` if the price is authentic

**Security features:**
- `Ownable2Step` — prevents accidental ownership transfer
- `Pausable` — emergency kill switch
- `isRootFresh()` tells whether a root was sent in the last 48 hours. It says nothing about the age of the prices in it: a new root goes up every morning, and its USD prices are from 2026-09-07. Every proof from the API carries its `data_date`.
- Full root history for audit trail
- Double-hash leaf encoding prevents second-preimage attacks

### TCGPriceOracleV2 — Live Feed

Tracks 50 blue-chip products; the hourly updater only pushes when prices change, and the USD source has been frozen since 2026-09-07:

- Batch update in a single transaction (V1 used 5 separate txs)
- 24-period TWAP ring buffer for time-weighted average prices
- All prices in cents (USD × 100) for integer precision
- Events emitted for every update (off-chain indexers)

---

## 🌐 REST API

All endpoints are free and public. The oracle server runs on a Mac Mini behind a Cloudflare tunnel.

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/api/v1/search?query=charizard&game=Pokemon&limit=20` | GET | Search 456,716 products with game filtering |
| `/api/v1/history?product_id=197780` | GET | 30-day price history + stats + snapshot |
| `/api/v1/ebay-comps?query=Charizard+Base+Set&limit=8` | GET | Active eBay listings for price comparison |
| `/api/v1/market?game=Pokemon&limit=10` | GET | **SUSPENDED 2026-09-12** — USD panel frozen; returns `200 {status: suspended}`, not charged |

### Search Response Example

```json
{
  "status": "ok",
  "data": {
    "results": [
      {
        "product_id": 197780,
        "name": "Charizard GX",
        "clean_name": "Charizard GX",
        "category_id": 3,
        "marketPrice": 641.54,
        "lowPrice": 566.50,
        "midPrice": 623.99
      }
    ],
    "total": 20,
    "game_filter": "Pokemon"
  }
}
```

### eBay Comps Response Example

```json
{
  "status": "ok",
  "source": "eBay Browse API",
  "note": "Active listings — not sold items",
  "data": {
    "listings": [
      {
        "title": "Charizard 4/102 Base Set Holo Rare",
        "price": 79.32,
        "currency": "USD",
        "condition": "Ungraded",
        "imageUrl": "https://i.ebayimg.com/...",
        "itemUrl": "https://www.ebay.com/itm/..."
      }
    ],
    "total": 8,
    "median_price": 74.70,
    "low": 42.26,
    "high": 79.32
  }
}
```

---

## 🔍 AI Grading Methodology

> **Retired in October 2026.** The website takes no new cards. This section describes how it worked.

The grader followed **PSA/Beckett standards** using Qwen 2.5 VL 7B (local inference via Ollama):

```
┌─────────────┬──────────────────────────────────────────┐
│  CENTERING  │  Border ratio analysis (55/45 = PSA 10)  │
├─────────────┼──────────────────────────────────────────┤
│  CORNERS    │  Wear, whitening, rounding detection     │
├─────────────┼──────────────────────────────────────────┤
│  EDGES      │  Chipping, whitening, rough cut analysis │
├─────────────┼──────────────────────────────────────────┤
│  SURFACE    │  Scratches, print defects, crease scan   │
└─────────────┴──────────────────────────────────────────┘
```

- Final grade is **capped by the lowest sub-score** (weakest link rule)
- Most cards grade **5–8** — a 10 is virtually impossible
- Conservative by design — matches real-world PSA expectations
- Cost 0.001 zkLTC per grade (free testnet tokens from faucet)
- No answer from the AI means no grade: `scripts/litvm_grader.py` never makes one up

---

## 🛠️ Tech Stack

```
Blockchain       LitVM LiteForge (Litecoin L2, Chain ID 4441)
Smart Contracts  Solidity ^0.8.28 (OpenZeppelin 5.x — Ownable2Step, Pausable, MerkleProof)
AI Model         Qwen 2.5 VL 7B via Ollama (card grading, retired October 2026)
Price Data       TCGplayer market prices, 456,716 products — USD panel FROZEN 2026-09-07; Japanese quotes (378,741 cards on 2026-12-28) refresh daily
eBay Comps       eBay Browse API (OAuth2 Client Credentials)
Database         SQLite (109,091,006 price rows)
Backend          FastAPI + uvicorn (Python 3.10+)
Frontend         Next.js 15 + RainbowKit + wagmi + ethers.js
Image Pipeline   Pillow + pillow-heif (HEIC/WebP/PNG → JPEG)
Testing          Hardhat + Chai (196 tests)
Hosting          Mac Mini (M-series, 16GB) via Cloudflare tunnel
```

---

## 📁 Project Structure

```
litvm-tcg-oracle/
├── assets/
│   └── banner.png
├── contracts/
│   ├── MerklePriceOracle.sol       # Merkle root oracle — verifies 290,313 prices
│   ├── GradedPriceOracle.sol       # Graded prices Merkle oracle — PSA 10–5
│   ├── WeatherEdgeOracle.sol       # Weather derivatives Merkle oracle — 10 US cities
│   ├── TCGPriceOracleV2.sol        # Live feed — top 50 with TWAP ring buffer
│   └── TCGPriceOracle.sol          # V1 oracle (retired, kept for reference)
├── scripts/
│   ├── merkle_builder.py           # Builds Merkle tree from SQLite → pushes root on-chain
│   ├── merkle_deploy.py            # Deploys MerklePriceOracle contract (ABI + bytecode next to it)
│   ├── deploy_v2.py                # Deploys TCGPriceOracleV2 contract
│   ├── litvm_updater_v2.py         # Hourly cron — pushes top 50 prices to V2 (skips while USD frozen)
│   └── litvm_grader.py             # AI grading worker (retired October 2026)
├── test/                           # 196 tests
│   ├── MerklePriceOracle.test.js   # 31: Merkle verification
│   ├── GradedPriceOracle.test.js   # 55: graded prices
│   ├── TCGPriceOracleV2.test.js    # 63: V2 batch update, TWAP, pause
│   ├── SoulPredictionOracle.test.js # 6: soul predictions
│   └── GradeNotary.test.js         # 41: grading notary (retired)
├── artifacts/                      # Hardhat compilation output
├── hardhat.config.js               # LiteForge network config (Chain 4441)
├── package.json
├── .env.example
├── .gitignore
└── LICENSE                         # Business Source License 1.1
```

---

## 🧪 Testing

```bash
# Install dependencies
npm install

# Run Hardhat tests (no network needed — uses local Hardhat EVM)
npx hardhat test
```

**MerklePriceOracle tests** (31 cases):
- Root update, staleness check, history tracking
- Merkle proof verification (valid/invalid/tampered)
- Pause/unpause, ownership transfer (Ownable2Step)
- `computeLeaf()` matches Solidity encoding
- `verifyAndRecord()` emits events

**TCGPriceOracleV2 tests** (63 cases):
- Batch price updates, TWAP ring buffer
- Gas optimization, batch size limits
- Category filtering, product lookups

---

## ⚡ Quick Start

This is a live product — no setup required to use it.

👉 **[Launch the app →](https://www.the-undesirables.com/litvm)**

Browse 456,716 products and compare eBay prices.

### For Developers

```bash
# Clone and install
git clone https://github.com/sailorpepe/litvm-tcg-oracle.git
cd litvm-tcg-oracle
npm install

# Copy environment variables
cp .env.example .env
# Add your deployer private key to .env

# Compile contracts
npx hardhat compile

# Run tests
npx hardhat test

# Deploy to LiteForge
python3 scripts/deploy_v2.py
```

---

## 🔗 Links

| Resource | URL |
|----------|-----|
| **Live App** | [the-undesirables.com/litvm](https://www.the-undesirables.com/litvm) |
| **Block Explorer** | [explorer.testnet.liteforge.zeeve.net](https://explorer.testnet.liteforge.zeeve.net) |
| **Faucet** | [faucet.testnet.liteforge.zeeve.net](https://faucet.testnet.liteforge.zeeve.net) |
| **LitVM** | [litvm.com](https://litvm.com) |
| **MCP Server** | [pypi.org/project/undesirables-mcp-server](https://pypi.org/project/undesirables-mcp-server/) |
| **npm Plugin** | [npmjs.com/package/plugin-undesirables](https://www.npmjs.com/package/plugin-undesirables) |

---

## 📊 Stats

| Metric | Value |
|--------|-------|
| Products tracked | **456,716** across 25+ games |
| Price data rows | **109,091,006** (2025-07-09 to 2026-09-07) |
| On-chain updates | Graded root daily · Japanese + sports panels daily · Weather every 15 minutes · USD Merkle root daily, with prices frozen at 2026-09-07 · V2 TWAP frozen since 2026-09-07 |
| Search latency | **~0.3 s** over the internet, across 456,716 products |
| Infrastructure | 1 Mac Mini (M-series, 16GB) + Cloudflare tunnel |
| Cloud dependency | **Zero** — no AWS, no GCP, no OpenAI |

---

<div align="center">

**Built by [THE UNDESIRABLES LLC](https://www.the-undesirables.com)** · sailorpepe.eth

*290,313 prices. One Merkle root. Zero cloud.*

</div>

## 📝 License & Commercial Use

This project is licensed under the **[Business Source License 1.1 (BUSL-1.1)](LICENSE)**.

We build in public and support the developer ecosystem — but we also protect the infrastructure and IP of **The Undesirables LLC**.

### ✅ What You CAN Do (Free)

- **Personal & Educational Use** — Download, modify, and run locally for learning, research, or personal projects.
- **Non-Competing Applications** — Integrate our packages into your app, provided your app does not offer TCG market intelligence, pricing aggregation, AI card grading, or on-chain price oracle services as its primary function.
- **MCP / Agent Integration** — Connect your AI agent to our tools for non-commercial use.
- **Community Contributions** — Security audits, bug fixes, and PRs are always welcome.

### 🚫 What You CANNOT Do (Use Limitation)

- **Competing Service** — You may not use this code to operate a competing TCG market intelligence, pricing aggregation, AI card grading, or on-chain price oracle service.
- **Commercial Resale** — You may not wrap our API, data pipelines, or AI models into a paid service without a commercial license.
- **Hosted SaaS** — You may not host this software as a service for third parties without written permission.

### 🔓 Open-Source Conversion

On **June 1, 2030** (or 4 years after the first public release of each version), this code automatically converts to the **MIT License** — fully open source, forever.

### 🤝 Commercial Licensing

Building a commercial product? Want guaranteed API access or white-label integration? Contact us:

📧 **oracle@the-undesirables.com** · 🐦 **[@undesirables_ai](https://x.com/undesirables_ai)**

© 2026 The Undesirables LLC

---

<div align="center">

⭐ **If this project helped you, please star this repo** — it helps others find it.

[Report Bug](../../issues) · [Request Feature](../../issues)

</div>

## Data freshness

USD market prices originate from TCGPlayer. **That upstream feed is currently unavailable, so USD prices are frozen at their last good date.** Every price response carries its own `latest_date`, and the oracle root publishes live panel state under `panels` — read that rather than assuming.

A Japanese-print panel refreshes every morning: 24 games, 378,741 cards on 2026-12-28, 174,761 of them carrying **both** an asking price and a dealer buyback bid. Graded comps, sports boards and the proof layer are unaffected.

We claim no rights in any underlying price data and redistribute no provider's dataset.
