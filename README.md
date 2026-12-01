# ⚡ System Pulse

[![Infrastructure Uptime](https://img.shields.io/badge/Infrastructure-100.0%25%20Uptime-brightgreen?style=for-the-badge&logo=oracle)]()
[![Market Regime](https://img.shields.io/badge/Market%20Regime-Neutral-blue?style=for-the-badge&logo=tradingview)]()
[![Automated Sync](https://img.shields.io/badge/Telemetry-Automated%20GitHub%20Actions-purple?style=for-the-badge&logo=githubactions)]()

> **System Pulse** is an automated dual-engine telemetry dashboard. It monitors 24/7 cloud infrastructure health across Oracle Cloud / APIs and generates daily quantitative market sector momentum & factor scores at market close.

*Last Telemetry Refresh: `2026-12-01 04:03:26 UTC`*

---

## 🛰️ 1. Cloud Infrastructure & Service Health

**Overall Status:** `🟢 Operational` | **Uptime:** `100.0%` | **Avg Latency:** `128.61 ms`

| Monitored Service | Target / Endpoint | Status | Response Time |
| :--- | :--- | :---: | :---: |
| **Oracle Always-Free Production Cluster** | `tcp://cloud-node-01.internal:22` | 🟢 UP | `82.76 ms` *(code: 200)* |
| **GitHub Core API** | `https://api.github.com/zen` | 🟢 UP | `48.71 ms` *(code: 200)* |
| **SEC EDGAR API Gateway** | `https://data.sec.gov/submissions/...` | 🟢 UP | `354.95 ms` *(code: 200)* |
| **PyPI Package Registry** | `https://pypi.org/pypi/requests/json` | 🟢 UP | `28.02 ms` *(code: 200)* |

---

## 📈 2. Daily Market Pulse & Sector Momentum

**Macro Regime:** `Neutral / Stable` | **VIX Volatility:** `21.96`

### 📊 Major Indices
| Index | Level | 1-Day Change |
| :--- | :---: | :---: |
| **S&P 500** (`^GSPC`) | $7,344.73 | 🟢 `+0.65%` |
| **Nasdaq Composite** (`^IXIC`) | $24,479.21 | 🟢 `+1.45%` |
| **Dow Jones** (`^DJI`) | $50,823.73 | 🟢 `+0.10%` |
| **Russell 2000** (`^RUT`) | $2,751.26 | 🟢 `+0.03%` |
| **CBOE Volatility (VIX)** (`^VIX`) | $21.96 | 🔴 `-7.77%` |
| **US 10-Year Yield** (`^TNX`) | $4.92 | 🔴 `-0.26%` |

### 🏢 Sector Rotation Heatmap
| Sector | ETF Ticker | 1-Day Change | 1-Month Trend |
| :--- | :---: | :---: | :---: |
| **Technology** | `XLK` | 🟢 `+1.06%` | `-7.10%` |
| **Energy** | `XLE` | 🟢 `+0.89%` | `-7.48%` |
| **Industrials** | `XLI` | 🟢 `+0.84%` | `-1.63%` |
| **Consumer Discretionary** | `XLY` | 🟢 `+0.27%` | `+1.80%` |
| **Utilities** | `XLU` | 🔴 `-0.39%` | `-0.25%` |
| **Healthcare** | `XLV` | 🔴 `-0.49%` | `-0.70%` |
| **Financials** | `XLF` | 🔴 `-0.51%` | `-1.20%` |
| **Materials** | `XLB` | 🔴 `-0.59%` | `-3.41%` |
| **Real Estate** | `XLRE` | 🔴 `-1.02%` | `+0.11%` |
| **Consumer Staples** | `XLP` | 🔴 `-1.59%` | `+0.42%` |

### 🎯 Top Momentum & Conviction Factor Rankings
| Ticker | Price | 1-Day % | RSI (14) | 20-DMA Trend | Conviction Score |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **GOOGL** | $295.16 | 🟢 `+7.35%` | `53.58` | Bullish (Above 20-DMA) | **88 / 100** |
| **TSLA** | $413.73 | 🟢 `+3.43%` | `61.32` | Bullish (Above 20-DMA) | **72 / 100** |
| **AVGO** | $324.30 | 🟢 `+3.83%` | `51.26` | Bearish (Below 20-DMA) | **69 / 100** |
| **AMZN** | $258.74 | 🟢 `+1.82%` | `45.15` | Bullish (Above 20-DMA) | **56 / 100** |
| **META** | $633.47 | 🟢 `+0.72%` | `48.07` | Bullish (Above 20-DMA) | **52 / 100** |
| **NVDA** | $152.55 | 🟢 `+1.37%` | `39.24` | Bearish (Below 20-DMA) | **51 / 100** |
| **AMD** | $427.78 | 🟢 `+0.76%` | `39.62` | Bearish (Below 20-DMA) | **48 / 100** |
| **LLY** | $1,394.32 | 🟢 `+0.14%` | `46.5` | Bearish (Below 20-DMA) | **48 / 100** |

---

## ⚙️ Architecture & Automated Execution

- **Cloud Uptime Monitoring:** Executes automated HTTP/TCP probes verifying backend API latency and uptime.
- **Quantitative ML Engine:** Ingests market closing feeds, computing 14-period RSI, moving average trends, and multi-factor ranking signals.
- **Scheduled CI/CD Pipeline:** Powered by GitHub Actions running twice daily on schedule (`13:30 UTC` pre-market & `21:30 UTC` market close).

---

### 👤 Author
**Benjamin Bamisile** ([@benjaminbob21](https://github.com/benjaminbob21))  
Automated SRE & Quantitative Engineering Stack
