# ⚡ System Pulse

[![Infrastructure Uptime](https://img.shields.io/badge/Infrastructure-100.0%25%20Uptime-brightgreen?style=for-the-badge&logo=oracle)]()
[![Market Regime](https://img.shields.io/badge/Market%20Regime-Risk-Off-blue?style=for-the-badge&logo=tradingview)]()
[![Automated Sync](https://img.shields.io/badge/Telemetry-Automated%20GitHub%20Actions-purple?style=for-the-badge&logo=githubactions)]()

> **System Pulse** is an automated dual-engine telemetry dashboard. It monitors 24/7 cloud infrastructure health across Oracle Cloud / APIs and generates daily quantitative market sector momentum & factor scores at market close.

*Last Telemetry Refresh: `2026-12-14 09:38:19 UTC`*

---

## 🛰️ 1. Cloud Infrastructure & Service Health

**Overall Status:** `🟢 Operational` | **Uptime:** `100.0%` | **Avg Latency:** `86.72 ms`

| Monitored Service | Target / Endpoint | Status | Response Time |
| :--- | :--- | :---: | :---: |
| **Oracle Always-Free Production Cluster** | `tcp://cloud-node-01.internal:22` | 🟢 UP | `29.83 ms` *(code: 200)* |
| **GitHub Core API** | `https://api.github.com/zen` | 🟢 UP | `102.13 ms` *(code: 200)* |
| **SEC EDGAR API Gateway** | `https://data.sec.gov/submissions/...` | 🟢 UP | `166.98 ms` *(code: 200)* |
| **PyPI Package Registry** | `https://pypi.org/pypi/requests/json` | 🟢 UP | `47.96 ms` *(code: 200)* |

---

## 📈 2. Daily Market Pulse & Sector Momentum

**Macro Regime:** `Risk-Off (High Volatility / Defensive)` | **VIX Volatility:** `22.77`

### 📊 Major Indices
| Index | Level | 1-Day Change |
| :--- | :---: | :---: |
| **S&P 500** (`^GSPC`) | $7,066.17 | 🟢 `+0.28%` |
| **Nasdaq Composite** (`^IXIC`) | $23,587.96 | 🟢 `+1.09%` |
| **Dow Jones** (`^DJI`) | $48,993.88 | 🔴 `-0.31%` |
| **Russell 2000** (`^RUT`) | $2,646.16 | 🔴 `-0.26%` |
| **CBOE Volatility (VIX)** (`^VIX`) | $22.77 | 🔴 `-2.06%` |
| **US 10-Year Yield** (`^TNX`) | $4.88 | 🔴 `-0.93%` |

### 🏢 Sector Rotation Heatmap
| Sector | ETF Ticker | 1-Day Change | 1-Month Trend |
| :--- | :---: | :---: | :---: |
| **Technology** | `XLK` | 🟢 `+1.21%` | `-10.19%` |
| **Consumer Discretionary** | `XLY` | 🟢 `+0.80%` | `-4.31%` |
| **Industrials** | `XLI` | 🟢 `+0.66%` | `-3.49%` |
| **Real Estate** | `XLRE` | 🟢 `+0.46%` | `-1.78%` |
| **Materials** | `XLB` | 🟢 `+0.22%` | `-4.74%` |
| **Healthcare** | `XLV` | 🔴 `-0.10%` | `-4.46%` |
| **Financials** | `XLF` | 🔴 `-0.66%` | `-6.70%` |
| **Consumer Staples** | `XLP` | 🔴 `-0.70%` | `-1.95%` |
| **Utilities** | `XLU` | 🔴 `-2.50%` | `-4.57%` |
| **Energy** | `XLE` | 🔴 `-4.81%` | `-8.57%` |

### 🎯 Top Momentum & Conviction Factor Rankings
| Ticker | Price | 1-Day % | RSI (14) | 20-DMA Trend | Conviction Score |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **AVGO** | $350.80 | 🟢 `+8.72%` | `66.28` | Bullish (Above 20-DMA) | **99 / 100** |
| **META** | $687.34 | 🟢 `+5.85%` | `80.24` | Bullish (Above 20-DMA) | **94 / 100** |
| **AMD** | $420.28 | 🟢 `+3.15%` | `49.33` | Bearish (Below 20-DMA) | **65 / 100** |
| **NVDA** | $127.53 | 🟢 `+1.56%` | `51.09` | Bearish (Below 20-DMA) | **58 / 100** |
| **AMZN** | $252.39 | 🟢 `+1.00%` | `54.46` | Bearish (Below 20-DMA) | **57 / 100** |
| **LLY** | $1,374.86 | 🟢 `+0.36%` | `55.56` | Bearish (Below 20-DMA) | **54 / 100** |
| **TSLA** | $349.17 | 🟢 `+0.37%` | `51.0` | Bearish (Below 20-DMA) | **52 / 100** |
| **GOOGL** | $268.85 | 🔴 `-1.15%` | `52.12` | Bearish (Below 20-DMA) | **45 / 100** |

---

## ⚙️ Architecture & Automated Execution

- **Cloud Uptime Monitoring:** Executes automated HTTP/TCP probes verifying backend API latency and uptime.
- **Quantitative ML Engine:** Ingests market closing feeds, computing 14-period RSI, moving average trends, and multi-factor ranking signals.
- **Scheduled CI/CD Pipeline:** Powered by GitHub Actions running twice daily on schedule (`13:30 UTC` pre-market & `21:30 UTC` market close).

---

### 👤 Author
**Benjamin Bamisile** ([@benjaminbob21](https://github.com/benjaminbob21))  
Automated SRE & Quantitative Engineering Stack
