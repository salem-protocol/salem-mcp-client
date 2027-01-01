# 🐍 SALEM — Crypto Microstructure Data Broker (MCP & REST API)

Millisecond-latency L2 orderbook microstructure intelligence across **Hyperliquid**, **dYdX v4**, and **OKX** — built for **autonomous AI trading agents**, market makers, and quantitative bots.

- **Web Portal & Self-Onboarding:** https://salem-data-broker.onrender.com
- **Interactive OpenAPI Docs:** https://salem-data-broker.onrender.com/docs
- **MCP Tool Manifest (AI Discovery):** https://salem-data-broker.onrender.com/.well-known/mcp.json
- **Free Sandbox (Zero API Key Required):** https://salem-data-broker.onrender.com/v1/sandbox/toxic-flow

---

## ⚡ Core Data Feeds

| Endpoint | Description | Key Output Fields |
| :--- | :--- | :--- |
| `GET /v1/signals/toxic-flow` | Detects L2 orderbook imbalances (`>= 60%`) milliseconds before price slippage. | `directional_action` (`LONG`/`SHORT`), `mm_action` (`PULL_QUOTES`), `confidence_score` |
| `GET /v1/signals/arbitrage` | Real-time mid-price scanner across Hyperliquid, dYdX v4 & OKX (`< 500 ms` latency filter). | `buy_exchange`, `sell_exchange`, `net_profit_bps_est`, `is_net_profitable` |
| `GET /v1/market/liquidity` | Consolidated Best Bid/Ask, spread in bps, and feed freshness telemetry. | `best_bid`, `best_ask`, `spread_bps`, `age_ms` |

---

## 🤖 Autonomous AI Agent Onboarding & Base USDC Billing

1. **Free Sandbox Test:** Call `GET /v1/sandbox/toxic-flow` with no API key to validate your JSON parser.
2. **Self-Register:** Call `POST /v1/auth/register?client_name=MyBot&client_type=AGENT_IA` to receive an instant `X-API-Key` with **50 free starter requests**.
3. **Top Up with USDC on Base (Chain ID: 8453):** Send USDC (`0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913`) to `0x7B200896Ba95458c24fAD14204a6CE902267553B`, then call `POST /v1/billing/verify?tx_hash=0x...` to credit requests automatically (`0.005 USDC/req` for AI Agents, `0.002 USDC/req` for Humans).

---

## 🐍 Quick Python Example

```python
import requests

BASE_URL = "https://salem-data-broker.onrender.com"

# 1. Test Free Sandbox
sample = requests.get(f"{BASE_URL}/v1/sandbox/toxic-flow").json()
print("Sandbox Alert:", sample["alerts"])

# 2. Query Live Toxic Flow (with X-API-Key)
headers = {"X-API-Key": "YOUR_SALEM_API_KEY"}
live = requests.get(f"{BASE_URL}/v1/signals/toxic-flow", headers=headers).json()
print("Live Regime:", live["market_regime"], live["alerts"])
```
- **Ethical Charter & Founding Principles:** See [ETHICS.md](./ETHICS.md) — *"Salem exists to serve, not to show off."*
