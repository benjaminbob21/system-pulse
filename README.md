# ⚡ System Pulse

[![Infrastructure Uptime](https://img.shields.io/badge/Infrastructure-100.0%25%20Uptime-brightgreen?style=for-the-badge&logo=oracle)]()
[![Market Regime](https://img.shields.io/badge/Market%20Regime-Neutral-blue?style=for-the-badge&logo=tradingview)]()
[![Automated Sync](https://img.shields.io/badge/Telemetry-Automated%20GitHub%20Actions-purple?style=for-the-badge&logo=githubactions)]()

> **System Pulse** is an automated dual-engine telemetry dashboard. It monitors 24/7 cloud infrastructure health across Oracle Cloud / APIs and generates daily quantitative market sector momentum & factor scores at market close.

*Last Telemetry Refresh: `2026-12-17 18:34:39 UTC`*

---

## 🛰️ 1. Cloud Infrastructure & Service Health

**Overall Status:** `🟢 Operational` | **Uptime:** `100.0%` | **Avg Latency:** `159.94 ms`

| Monitored Service | Target / Endpoint | Status | Response Time |
| :--- | :--- | :---: | :---: |
| **Oracle Always-Free Production Cluster** | `tcp://cloud-node-01.internal:22` | 🟢 UP | `88.32 ms` *(code: 200)* |
| **GitHub Core API** | `https://api.github.com/zen` | 🟢 UP | `45.33 ms` *(code: 403)* |
| **SEC EDGAR API Gateway** | `https://data.sec.gov/submissions/...` | 🟢 UP | `476.71 ms` *(code: 200)* |
| **PyPI Package Registry** | `https://pypi.org/pypi/requests/json` | 🟢 UP | `29.42 ms` *(code: 200)* |

---

## 📈 2. Daily Market Pulse & Sector Momentum

**Macro Regime:** `Neutral / Stable` | **VIX Volatility:** `20.5`

### 📊 Major Indices
| Index | Level | 1-Day Change |
| :--- | :---: | :---: |
| **S&P 500** (`^GSPC`) | $7,183.62 | 🟢 `+3.00%` |
| **Nasdaq Composite** (`^IXIC`) | $24,378.27 | 🟢 `+3.97%` |
| **Dow Jones** (`^DJI`) | $48,908.19 | 🟢 `+2.07%` |
| **Russell 2000** (`^RUT`) | $2,664.84 | 🟢 `+2.23%` |
| **CBOE Volatility (VIX)** (`^VIX`) | $20.50 | 🔴 `-13.76%` |
| **US 10-Year Yield** (`^TNX`) | $4.98 | 🟢 `+1.72%` |

### 🏢 Sector Rotation Heatmap
| Sector | ETF Ticker | 1-Day Change | 1-Month Trend |
| :--- | :---: | :---: | :---: |
| **Technology** | `XLK` | 🟢 `+5.24%` | `+0.91%` |
| **Energy** | `XLE` | 🟢 `+2.36%` | `-7.61%` |
| **Industrials** | `XLI` | 🟢 `+2.12%` | `-0.75%` |
| **Financials** | `XLF` | 🟢 `+1.85%` | `-5.11%` |
| **Consumer Discretionary** | `XLY` | 🟢 `+1.72%` | `-1.55%` |
| **Utilities** | `XLU` | 🟢 `+1.25%` | `-2.16%` |
| **Materials** | `XLB` | 🟢 `+0.97%` | `-4.79%` |
| **Real Estate** | `XLRE` | 🟢 `+0.87%` | `+1.26%` |
| **Healthcare** | `XLV` | 🟢 `+0.72%` | `-4.12%` |
| **Consumer Staples** | `XLP` | 🟢 `+0.15%` | `-3.95%` |

### 🎯 Top Momentum & Conviction Factor Rankings
| Ticker | Price | 1-Day % | RSI (14) | 20-DMA Trend | Conviction Score |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **NVDA** | $137.77 | 🟢 `+11.75%` | `41.3` | Bearish (Below 20-DMA) | **99 / 100** |
| **AMD** | $501.20 | 🟢 `+10.29%` | `62.14` | Bullish (Above 20-DMA) | **99 / 100** |
| **AVGO** | $384.69 | 🟢 `+6.66%` | `74.37` | Bullish (Above 20-DMA) | **95 / 100** |
| **META** | $708.97 | 🟢 `+4.58%` | `69.56` | Bullish (Above 20-DMA) | **82 / 100** |
| **GOOGL** | $279.22 | 🟢 `+4.97%` | `52.66` | Bullish (Above 20-DMA) | **76 / 100** |
| **AMZN** | $259.44 | 🟢 `+3.66%` | `55.75` | Bullish (Above 20-DMA) | **71 / 100** |
| **TSLA** | $377.02 | 🟢 `+3.70%` | `41.55` | Bearish (Below 20-DMA) | **64 / 100** |
| **MSFT** | $440.95 | 🟢 `+4.42%` | `32.12` | Bearish (Below 20-DMA) | **63 / 100** |

---

## ⚙️ Architecture & Automated Execution

- **Cloud Uptime Monitoring:** Executes automated HTTP/TCP probes verifying backend API latency and uptime.
- **Quantitative ML Engine:** Ingests market closing feeds, computing 14-period RSI, moving average trends, and multi-factor ranking signals.
- **Scheduled CI/CD Pipeline:** Powered by GitHub Actions running twice daily on schedule (`13:30 UTC` pre-market & `21:30 UTC` market close).

---

### 👤 Author
**Benjamin Bamisile** ([@benjaminbob21](https://github.com/benjaminbob21))  
Automated SRE & Quantitative Engineering Stack
