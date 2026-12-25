# ⚡ System Pulse

[![Infrastructure Uptime](https://img.shields.io/badge/Infrastructure-100.0%25%20Uptime-brightgreen?style=for-the-badge&logo=oracle)]()
[![Market Regime](https://img.shields.io/badge/Market%20Regime-Risk-On-blue?style=for-the-badge&logo=tradingview)]()
[![Automated Sync](https://img.shields.io/badge/Telemetry-Automated%20GitHub%20Actions-purple?style=for-the-badge&logo=githubactions)]()

> **System Pulse** is an automated dual-engine telemetry dashboard. It monitors 24/7 cloud infrastructure health across Oracle Cloud / APIs and generates daily quantitative market sector momentum & factor scores at market close.

*Last Telemetry Refresh: `2026-12-25 01:36:31 UTC`*

---

## 🛰️ 1. Cloud Infrastructure & Service Health

**Overall Status:** `🟢 Operational` | **Uptime:** `100.0%` | **Avg Latency:** `77.87 ms`

| Monitored Service | Target / Endpoint | Status | Response Time |
| :--- | :--- | :---: | :---: |
| **Oracle Always-Free Production Cluster** | `tcp://cloud-node-01.internal:22` | 🟢 UP | `33.86 ms` *(code: 200)* |
| **GitHub Core API** | `https://api.github.com/zen` | 🟢 UP | `117.88 ms` *(code: 200)* |
| **SEC EDGAR API Gateway** | `https://data.sec.gov/submissions/...` | 🟢 UP | `105.68 ms` *(code: 200)* |
| **PyPI Package Registry** | `https://pypi.org/pypi/requests/json` | 🟢 UP | `54.06 ms` *(code: 200)* |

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
| **US 10-Year Yield** (`^TNX`) | $5.03 | 🟢 `+0.00%` |

### 🏢 Sector Rotation Heatmap
| Sector | ETF Ticker | 1-Day Change | 1-Month Trend |
| :--- | :---: | :---: | :---: |
| **Industrials** | `XLI` | 🟢 `+1.28%` | `+3.79%` |
| **Technology** | `XLK` | 🟢 `+1.26%` | `+7.24%` |
| **Real Estate** | `XLRE` | 🟢 `+0.90%` | `+2.77%` |
| **Materials** | `XLB` | 🟢 `+0.86%` | `-2.92%` |
| **Healthcare** | `XLV` | 🟢 `+0.68%` | `-1.74%` |
| **Utilities** | `XLU` | 🟢 `+0.60%` | `+0.22%` |
| **Financials** | `XLF` | 🟢 `+0.49%` | `-1.37%` |
| **Consumer Staples** | `XLP` | 🟢 `+0.47%` | `-3.29%` |
| **Consumer Discretionary** | `XLY` | 🟢 `+0.26%` | `+1.00%` |
| **Energy** | `XLE` | 🟢 `+0.15%` | `+1.73%` |

### 🎯 Top Momentum & Conviction Factor Rankings
| Ticker | Price | 1-Day % | RSI (14) | 20-DMA Trend | Conviction Score |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **AVGO** | $399.65 | 🟢 `+2.75%` | `68.63` | Bullish (Above 20-DMA) | **73 / 100** |
| **NVDA** | $140.81 | 🟢 `+4.36%` | `43.56` | Bullish (Above 20-DMA) | **68 / 100** |
| **META** | $730.22 | 🔴 `-0.25%` | `76.99` | Bullish (Above 20-DMA) | **62 / 100** |
| **AMD** | $487.62 | 🟢 `+2.52%` | `49.53` | Bullish (Above 20-DMA) | **62 / 100** |
| **AMZN** | $273.24 | 🟢 `+0.15%` | `65.05` | Bullish (Above 20-DMA) | **58 / 100** |
| **BRK-B** | $585.42 | 🟢 `+0.21%` | `57.84` | Bullish (Above 20-DMA) | **54 / 100** |
| **MSFT** | $460.21 | 🟢 `+0.28%` | `47.47` | Bullish (Above 20-DMA) | **50 / 100** |
| **AAPL** | $342.43 | 🟢 `+0.26%` | `45.86` | Bearish (Below 20-DMA) | **49 / 100** |

---

## ⚙️ Architecture & Automated Execution

- **Cloud Uptime Monitoring:** Executes automated HTTP/TCP probes verifying backend API latency and uptime.
- **Quantitative ML Engine:** Ingests market closing feeds, computing 14-period RSI, moving average trends, and multi-factor ranking signals.
- **Scheduled CI/CD Pipeline:** Powered by GitHub Actions running twice daily on schedule (`13:30 UTC` pre-market & `21:30 UTC` market close).

---

### 👤 Author
**Benjamin Bamisile** ([@benjaminbob21](https://github.com/benjaminbob21))  
Automated SRE & Quantitative Engineering Stack
