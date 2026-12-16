# ⚡ System Pulse

[![Infrastructure Uptime](https://img.shields.io/badge/Infrastructure-100.0%25%20Uptime-brightgreen?style=for-the-badge&logo=oracle)]()
[![Market Regime](https://img.shields.io/badge/Market%20Regime-Risk-Off-blue?style=for-the-badge&logo=tradingview)]()
[![Automated Sync](https://img.shields.io/badge/Telemetry-Automated%20GitHub%20Actions-purple?style=for-the-badge&logo=githubactions)]()

> **System Pulse** is an automated dual-engine telemetry dashboard. It monitors 24/7 cloud infrastructure health across Oracle Cloud / APIs and generates daily quantitative market sector momentum & factor scores at market close.

*Last Telemetry Refresh: `2026-12-16 21:52:45 UTC`*

---

## 🛰️ 1. Cloud Infrastructure & Service Health

**Overall Status:** `🟢 Operational` | **Uptime:** `100.0%` | **Avg Latency:** `56.86 ms`

| Monitored Service | Target / Endpoint | Status | Response Time |
| :--- | :--- | :---: | :---: |
| **Oracle Always-Free Production Cluster** | `tcp://cloud-node-01.internal:22` | 🟢 UP | `7.57 ms` *(code: 200)* |
| **GitHub Core API** | `https://api.github.com/zen` | 🟢 UP | `26.58 ms` *(code: 200)* |
| **SEC EDGAR API Gateway** | `https://data.sec.gov/submissions/...` | 🟢 UP | `156.38 ms` *(code: 200)* |
| **PyPI Package Registry** | `https://pypi.org/pypi/requests/json` | 🟢 UP | `36.89 ms` *(code: 200)* |

---

## 📈 2. Daily Market Pulse & Sector Momentum

**Macro Regime:** `Risk-Off (High Volatility / Defensive)` | **VIX Volatility:** `23.77`

### 📊 Major Indices
| Index | Level | 1-Day Change |
| :--- | :---: | :---: |
| **S&P 500** (`^GSPC`) | $6,974.08 | 🟢 `+1.17%` |
| **Nasdaq Composite** (`^IXIC`) | $23,448.50 | 🟢 `+1.48%` |
| **Dow Jones** (`^DJI`) | $47,916.42 | 🟢 `+0.43%` |
| **Russell 2000** (`^RUT`) | $2,606.77 | 🟢 `+0.82%` |
| **CBOE Volatility (VIX)** (`^VIX`) | $23.77 | 🔴 `-6.42%` |
| **US 10-Year Yield** (`^TNX`) | $4.89 | 🟢 `+1.16%` |

### 🏢 Sector Rotation Heatmap
| Sector | ETF Ticker | 1-Day Change | 1-Month Trend |
| :--- | :---: | :---: | :---: |
| **Technology** | `XLK` | 🟢 `+2.99%` | `-4.12%` |
| **Financials** | `XLF` | 🟢 `+0.68%` | `-6.83%` |
| **Industrials** | `XLI` | 🟢 `+0.58%` | `-2.81%` |
| **Real Estate** | `XLRE` | 🟢 `+0.57%` | `+0.39%` |
| **Energy** | `XLE` | 🟢 `+0.40%` | `-9.74%` |
| **Healthcare** | `XLV` | 🟢 `+0.26%` | `-4.80%` |
| **Utilities** | `XLU` | 🟢 `+0.17%` | `-3.36%` |
| **Materials** | `XLB` | 🔴 `-0.13%` | `-5.70%` |
| **Consumer Staples** | `XLP` | 🔴 `-0.20%` | `-4.09%` |
| **Consumer Discretionary** | `XLY` | 🔴 `-0.29%` | `-3.22%` |

### 🎯 Top Momentum & Conviction Factor Rankings
| Ticker | Price | 1-Day % | RSI (14) | 20-DMA Trend | Conviction Score |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **AMD** | $454.45 | 🟢 `+9.30%` | `58.42` | Bullish (Above 20-DMA) | **99 / 100** |
| **AVGO** | $360.68 | 🟢 `+3.07%` | `72.01` | Bullish (Above 20-DMA) | **76 / 100** |
| **META** | $677.91 | 🟢 `+3.07%` | `67.68` | Bullish (Above 20-DMA) | **74 / 100** |
| **NVDA** | $123.28 | 🟢 `+3.41%` | `27.95` | Bearish (Below 20-DMA) | **56 / 100** |
| **GOOGL** | $266.00 | 🟢 `+1.31%` | `45.27` | Bearish (Below 20-DMA) | **54 / 100** |
| **AMZN** | $250.29 | 🔴 `-0.23%` | `56.26` | Bearish (Below 20-DMA) | **51 / 100** |
| **TSLA** | $363.56 | 🔴 `-0.72%` | `44.18` | Bearish (Below 20-DMA) | **43 / 100** |
| **BRK-B** | $558.17 | 🟢 `+0.71%` | `30.73` | Bearish (Below 20-DMA) | **43 / 100** |

---

## ⚙️ Architecture & Automated Execution

- **Cloud Uptime Monitoring:** Executes automated HTTP/TCP probes verifying backend API latency and uptime.
- **Quantitative ML Engine:** Ingests market closing feeds, computing 14-period RSI, moving average trends, and multi-factor ranking signals.
- **Scheduled CI/CD Pipeline:** Powered by GitHub Actions running twice daily on schedule (`13:30 UTC` pre-market & `21:30 UTC` market close).

---

### 👤 Author
**Benjamin Bamisile** ([@benjaminbob21](https://github.com/benjaminbob21))  
Automated SRE & Quantitative Engineering Stack
