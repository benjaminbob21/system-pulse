# ⚡ System Pulse

[![Infrastructure Uptime](https://img.shields.io/badge/Infrastructure-100.0%25%20Uptime-brightgreen?style=for-the-badge&logo=oracle)]()
[![Market Regime](https://img.shields.io/badge/Market%20Regime-Risk-On-blue?style=for-the-badge&logo=tradingview)]()
[![Automated Sync](https://img.shields.io/badge/Telemetry-Automated%20GitHub%20Actions-purple?style=for-the-badge&logo=githubactions)]()

> **System Pulse** is an automated dual-engine telemetry dashboard. It monitors 24/7 cloud infrastructure health across Oracle Cloud / APIs and generates daily quantitative market sector momentum & factor scores at market close.

*Last Telemetry Refresh: `2026-12-24 19:37:49 UTC`*

---

## 🛰️ 1. Cloud Infrastructure & Service Health

**Overall Status:** `🟢 Operational` | **Uptime:** `100.0%` | **Avg Latency:** `103.24 ms`

| Monitored Service | Target / Endpoint | Status | Response Time |
| :--- | :--- | :---: | :---: |
| **Oracle Always-Free Production Cluster** | `tcp://cloud-node-01.internal:22` | 🟢 UP | `58.63 ms` *(code: 200)* |
| **GitHub Core API** | `https://api.github.com/zen` | 🟢 UP | `164.6 ms` *(code: 200)* |
| **SEC EDGAR API Gateway** | `https://data.sec.gov/submissions/...` | 🟢 UP | `158.26 ms` *(code: 200)* |
| **PyPI Package Registry** | `https://pypi.org/pypi/requests/json` | 🟢 UP | `31.47 ms` *(code: 200)* |

---

## 📈 2. Daily Market Pulse & Sector Momentum

**Macro Regime:** `Risk-On (Low Volatility)` | **VIX Volatility:** `14.82`

### 📊 Major Indices
| Index | Level | 1-Day Change |
| :--- | :---: | :---: |
| **S&P 500** (`^GSPC`) | $7,430.93 | 🟢 `+0.71%` |
| **Nasdaq Composite** (`^IXIC`) | $25,187.15 | 🟢 `+0.63%` |
| **Dow Jones** (`^DJI`) | $50,539.15 | 🟢 `+0.86%` |
| **Russell 2000** (`^RUT`) | $2,701.40 | 🟢 `+0.47%` |
| **CBOE Volatility (VIX)** (`^VIX`) | $14.82 | 🔴 `-5.48%` |
| **US 10-Year Yield** (`^TNX`) | $5.03 | 🟢 `+0.04%` |

### 🏢 Sector Rotation Heatmap
| Sector | ETF Ticker | 1-Day Change | 1-Month Trend |
| :--- | :---: | :---: | :---: |
| **Real Estate** | `XLRE` | 🟢 `+1.19%` | `+3.99%` |
| **Financials** | `XLF` | 🟢 `+1.04%` | `-0.34%` |
| **Healthcare** | `XLV` | 🟢 `+0.96%` | `-0.80%` |
| **Energy** | `XLE` | 🟢 `+0.88%` | `+2.62%` |
| **Materials** | `XLB` | 🟢 `+0.85%` | `-2.09%` |
| **Utilities** | `XLU` | 🟢 `+0.78%` | `+1.01%` |
| **Consumer Staples** | `XLP` | 🟢 `+0.72%` | `-2.59%` |
| **Industrials** | `XLI` | 🟢 `+0.65%` | `+4.46%` |
| **Consumer Discretionary** | `XLY` | 🟢 `+0.52%` | `+1.53%` |
| **Technology** | `XLK` | 🟢 `+0.45%` | `+7.72%` |

### 🎯 Top Momentum & Conviction Factor Rankings
| Ticker | Price | 1-Day % | RSI (14) | 20-DMA Trend | Conviction Score |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **META** | $736.89 | 🟢 `+0.91%` | `78.48` | Bullish (Above 20-DMA) | **68 / 100** |
| **AVGO** | $398.38 | 🔴 `-0.32%` | `82.64` | Bullish (Above 20-DMA) | **64 / 100** |
| **AMZN** | $274.21 | 🟢 `+0.35%` | `72.0` | Bullish (Above 20-DMA) | **62 / 100** |
| **MSFT** | $466.63 | 🟢 `+1.40%` | `56.61` | Bullish (Above 20-DMA) | **60 / 100** |
| **GOOGL** | $292.91 | 🟢 `+1.21%` | `56.5` | Bullish (Above 20-DMA) | **59 / 100** |
| **AAPL** | $345.67 | 🟢 `+0.95%` | `49.82` | Bullish (Above 20-DMA) | **54 / 100** |
| **NVDA** | $141.83 | 🟢 `+0.72%` | `52.32` | Bullish (Above 20-DMA) | **54 / 100** |
| **BRK-B** | $587.84 | 🟢 `+0.41%` | `54.55` | Bullish (Above 20-DMA) | **54 / 100** |

---

## ⚙️ Architecture & Automated Execution

- **Cloud Uptime Monitoring:** Executes automated HTTP/TCP probes verifying backend API latency and uptime.
- **Quantitative ML Engine:** Ingests market closing feeds, computing 14-period RSI, moving average trends, and multi-factor ranking signals.
- **Scheduled CI/CD Pipeline:** Powered by GitHub Actions running twice daily on schedule (`13:30 UTC` pre-market & `21:30 UTC` market close).

---

### 👤 Author
**Benjamin Bamisile** ([@benjaminbob21](https://github.com/benjaminbob21))  
Automated SRE & Quantitative Engineering Stack
