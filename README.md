# ⚡ System Pulse

[![Infrastructure Uptime](https://img.shields.io/badge/Infrastructure-100.0%25%20Uptime-brightgreen?style=for-the-badge&logo=oracle)]()
[![Market Regime](https://img.shields.io/badge/Market%20Regime-Risk-On-blue?style=for-the-badge&logo=tradingview)]()
[![Automated Sync](https://img.shields.io/badge/Telemetry-Automated%20GitHub%20Actions-purple?style=for-the-badge&logo=githubactions)]()

> **System Pulse** is an automated dual-engine telemetry dashboard. It monitors 24/7 cloud infrastructure health across Oracle Cloud / APIs and generates daily quantitative market sector momentum & factor scores at market close.

*Last Telemetry Refresh: `2026-12-31 20:38:38 UTC`*

---

## 🛰️ 1. Cloud Infrastructure & Service Health

**Overall Status:** `🟢 Operational` | **Uptime:** `100.0%` | **Avg Latency:** `17.38 ms`

| Monitored Service | Target / Endpoint | Status | Response Time |
| :--- | :--- | :---: | :---: |
| **Oracle Always-Free Production Cluster** | `tcp://cloud-node-01.internal:22` | 🟢 UP | `3.28 ms` *(code: 200)* |
| **GitHub Core API** | `https://api.github.com/zen` | 🟢 UP | `14.05 ms` *(code: 200)* |
| **SEC EDGAR API Gateway** | `https://data.sec.gov/submissions/...` | 🟢 UP | `42.43 ms` *(code: 200)* |
| **PyPI Package Registry** | `https://pypi.org/pypi/requests/json` | 🟢 UP | `9.74 ms` *(code: 200)* |

---

## 📈 2. Daily Market Pulse & Sector Momentum

**Macro Regime:** `Risk-On (Low Volatility)` | **VIX Volatility:** `0.0`

### 📊 Major Indices
| Index | Level | 1-Day Change |
| :--- | :---: | :---: |
| **S&P 500** (`^GSPC`) | $7,262.23 | 🔴 `-0.94%` |
| **Nasdaq Composite** (`^IXIC`) | $24,480.88 | 🔴 `-1.01%` |
| **Dow Jones** (`^DJI`) | $49,494.76 | 🔴 `-0.94%` |
| **Russell 2000** (`^RUT`) | $2,619.18 | 🔴 `-0.98%` |
| **CBOE Volatility (VIX)** (`^VIX`) | $0.00 | 🟢 `+0.00%` |
| **US 10-Year Yield** (`^TNX`) | $5.20 | 🟢 `+2.85%` |

### 🏢 Sector Rotation Heatmap
| Sector | ETF Ticker | 1-Day Change | 1-Month Trend |
| :--- | :---: | :---: | :---: |
| **Energy** | `XLE` | 🟢 `+0.06%` | `+1.45%` |
| **Consumer Staples** | `XLP` | 🔴 `-0.27%` | `-2.70%` |
| **Materials** | `XLB` | 🔴 `-0.33%` | `-4.76%` |
| **Consumer Discretionary** | `XLY` | 🔴 `-0.58%` | `-2.51%` |
| **Healthcare** | `XLV` | 🔴 `-0.72%` | `-1.74%` |
| **Financials** | `XLF` | 🔴 `-0.89%` | `-3.03%` |
| **Utilities** | `XLU` | 🔴 `-0.95%` | `-1.42%` |
| **Technology** | `XLK` | 🔴 `-1.28%` | `+0.94%` |
| **Real Estate** | `XLRE` | 🔴 `-1.32%` | `+1.01%` |
| **Industrials** | `XLI` | 🔴 `-1.51%` | `-0.63%` |

### 🎯 Top Momentum & Conviction Factor Rankings
| Ticker | Price | 1-Day % | RSI (14) | 20-DMA Trend | Conviction Score |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **TSLA** | $391.90 | 🟢 `+1.13%` | `80.4` | Bullish (Above 20-DMA) | **70 / 100** |
| **AMZN** | $269.93 | 🔴 `-0.70%` | `78.99` | Bullish (Above 20-DMA) | **60 / 100** |
| **BRK-B** | $586.72 | 🔴 `-0.78%` | `72.12` | Bullish (Above 20-DMA) | **57 / 100** |
| **AVGO** | $388.12 | 🔴 `-1.41%` | `75.87` | Bullish (Above 20-DMA) | **55 / 100** |
| **META** | $698.90 | 🔴 `-0.89%` | `63.32` | Bullish (Above 20-DMA) | **52 / 100** |
| **GOOGL** | $280.73 | 🔴 `-0.47%` | `58.19` | Bearish (Below 20-DMA) | **51 / 100** |
| **MSFT** | $457.21 | 🔴 `-1.07%` | `60.58` | Bullish (Above 20-DMA) | **49 / 100** |
| **NVDA** | $134.77 | 🔴 `-1.39%` | `58.68` | Bullish (Above 20-DMA) | **47 / 100** |

---

## ⚙️ Architecture & Automated Execution

- **Cloud Uptime Monitoring:** Executes automated HTTP/TCP probes verifying backend API latency and uptime.
- **Quantitative ML Engine:** Ingests market closing feeds, computing 14-period RSI, moving average trends, and multi-factor ranking signals.
- **Scheduled CI/CD Pipeline:** Powered by GitHub Actions running twice daily on schedule (`13:30 UTC` pre-market & `21:30 UTC` market close).

---

### 👤 Author
**Benjamin Bamisile** ([@benjaminbob21](https://github.com/benjaminbob21))  
Automated SRE & Quantitative Engineering Stack
