# ⚡ System Pulse

[![Infrastructure Uptime](https://img.shields.io/badge/Infrastructure-100.0%25%20Uptime-brightgreen?style=for-the-badge&logo=oracle)]()
[![Market Regime](https://img.shields.io/badge/Market%20Regime-Risk-On-blue?style=for-the-badge&logo=tradingview)]()
[![Automated Sync](https://img.shields.io/badge/Telemetry-Automated%20GitHub%20Actions-purple?style=for-the-badge&logo=githubactions)]()

> **System Pulse** is an automated dual-engine telemetry dashboard. It monitors 24/7 cloud infrastructure health across Oracle Cloud / APIs and generates daily quantitative market sector momentum & factor scores at market close.

*Last Telemetry Refresh: `2026-12-30 02:04:56 UTC`*

---

## 🛰️ 1. Cloud Infrastructure & Service Health

**Overall Status:** `🟢 Operational` | **Uptime:** `100.0%` | **Avg Latency:** `59.93 ms`

| Monitored Service | Target / Endpoint | Status | Response Time |
| :--- | :--- | :---: | :---: |
| **Oracle Always-Free Production Cluster** | `tcp://cloud-node-01.internal:22` | 🟢 UP | `68.33 ms` *(code: 200)* |
| **GitHub Core API** | `https://api.github.com/zen` | 🟢 UP | `93.09 ms` *(code: 200)* |
| **SEC EDGAR API Gateway** | `https://data.sec.gov/submissions/...` | 🟢 UP | `68.93 ms` *(code: 200)* |
| **PyPI Package Registry** | `https://pypi.org/pypi/requests/json` | 🟢 UP | `9.38 ms` *(code: 200)* |

---

## 📈 2. Daily Market Pulse & Sector Momentum

**Macro Regime:** `Risk-On (Low Volatility)` | **VIX Volatility:** `0.0`

### 📊 Major Indices
| Index | Level | 1-Day Change |
| :--- | :---: | :---: |
| **S&P 500** (`^GSPC`) | $7,393.40 | 🔴 `-0.34%` |
| **Nasdaq Composite** (`^IXIC`) | $24,936.33 | 🔴 `-0.61%` |
| **Dow Jones** (`^DJI`) | $50,455.94 | 🔴 `-0.05%` |
| **Russell 2000** (`^RUT`) | $2,686.33 | 🔴 `-0.22%` |
| **CBOE Volatility (VIX)** (`^VIX`) | $0.00 | 🟢 `+0.00%` |
| **US 10-Year Yield** (`^TNX`) | $5.06 | 🟢 `+0.56%` |

### 🏢 Sector Rotation Heatmap
| Sector | ETF Ticker | 1-Day Change | 1-Month Trend |
| :--- | :---: | :---: | :---: |
| **Energy** | `XLE` | 🟢 `+0.35%` | `+0.80%` |
| **Consumer Staples** | `XLP` | 🟢 `+0.31%` | `-1.12%` |
| **Materials** | `XLB` | 🟢 `+0.28%` | `-3.01%` |
| **Real Estate** | `XLRE` | 🟢 `+0.02%` | `+4.42%` |
| **Industrials** | `XLI` | 🟢 `+0.00%` | `+1.96%` |
| **Healthcare** | `XLV` | 🔴 `-0.07%` | `-0.67%` |
| **Technology** | `XLK` | 🔴 `-0.13%` | `+3.55%` |
| **Utilities** | `XLU` | 🔴 `-0.14%` | `+0.98%` |
| **Financials** | `XLF` | 🔴 `-0.21%` | `-1.18%` |
| **Consumer Discretionary** | `XLY` | 🔴 `-0.42%` | `-1.25%` |

### 🎯 Top Momentum & Conviction Factor Rankings
| Ticker | Price | 1-Day % | RSI (14) | 20-DMA Trend | Conviction Score |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **AVGO** | $404.12 | 🟢 `+1.44%` | `88.07` | Bullish (Above 20-DMA) | **76 / 100** |
| **AMZN** | $274.04 | 🔴 `-0.06%` | `71.25` | Bullish (Above 20-DMA) | **60 / 100** |
| **AMD** | $484.13 | 🟢 `+0.63%` | `61.24` | Bullish (Above 20-DMA) | **58 / 100** |
| **BRK-B** | $589.19 | 🟢 `+0.23%` | `60.67` | Bullish (Above 20-DMA) | **56 / 100** |
| **META** | $729.11 | 🔴 `-1.06%` | `72.08` | Bullish (Above 20-DMA) | **55 / 100** |
| **NVDA** | $141.85 | 🟢 `+0.01%` | `59.61` | Bullish (Above 20-DMA) | **54 / 100** |
| **JPM** | $311.42 | 🔴 `-0.03%` | `46.49` | Bullish (Above 20-DMA) | **48 / 100** |
| **MSFT** | $463.73 | 🔴 `-0.62%` | `52.15` | Bullish (Above 20-DMA) | **47 / 100** |

---

## ⚙️ Architecture & Automated Execution

- **Cloud Uptime Monitoring:** Executes automated HTTP/TCP probes verifying backend API latency and uptime.
- **Quantitative ML Engine:** Ingests market closing feeds, computing 14-period RSI, moving average trends, and multi-factor ranking signals.
- **Scheduled CI/CD Pipeline:** Powered by GitHub Actions running twice daily on schedule (`13:30 UTC` pre-market & `21:30 UTC` market close).

---

### 👤 Author
**Benjamin Bamisile** ([@benjaminbob21](https://github.com/benjaminbob21))  
Automated SRE & Quantitative Engineering Stack
