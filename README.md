# ⚡ System Pulse

[![Infrastructure Uptime](https://img.shields.io/badge/Infrastructure-100.0%25%20Uptime-brightgreen?style=for-the-badge&logo=oracle)]()
[![Market Regime](https://img.shields.io/badge/Market%20Regime-Neutral-blue?style=for-the-badge&logo=tradingview)]()
[![Automated Sync](https://img.shields.io/badge/Telemetry-Automated%20GitHub%20Actions-purple?style=for-the-badge&logo=githubactions)]()

> **System Pulse** is an automated dual-engine telemetry dashboard. It monitors 24/7 cloud infrastructure health across Oracle Cloud / APIs and generates daily quantitative market sector momentum & factor scores at market close.

*Last Telemetry Refresh: `2026-12-02 11:56:14 UTC`*

---

## 🛰️ 1. Cloud Infrastructure & Service Health

**Overall Status:** `🟢 Operational` | **Uptime:** `100.0%` | **Avg Latency:** `35.59 ms`

| Monitored Service | Target / Endpoint | Status | Response Time |
| :--- | :--- | :---: | :---: |
| **Oracle Always-Free Production Cluster** | `tcp://cloud-node-01.internal:22` | 🟢 UP | `7.96 ms` *(code: 200)* |
| **GitHub Core API** | `https://api.github.com/zen` | 🟢 UP | `24.8 ms` *(code: 200)* |
| **SEC EDGAR API Gateway** | `https://data.sec.gov/submissions/...` | 🟢 UP | `86.91 ms` *(code: 200)* |
| **PyPI Package Registry** | `https://pypi.org/pypi/requests/json` | 🟢 UP | `22.69 ms` *(code: 200)* |

---

## 📈 2. Daily Market Pulse & Sector Momentum

**Macro Regime:** `Neutral / Stable` | **VIX Volatility:** `19.61`

### 📊 Major Indices
| Index | Level | 1-Day Change |
| :--- | :---: | :---: |
| **S&P 500** (`^GSPC`) | $7,404.20 | 🟢 `+0.81%` |
| **Nasdaq Composite** (`^IXIC`) | $24,800.05 | 🟢 `+1.31%` |
| **Dow Jones** (`^DJI`) | $50,935.33 | 🟢 `+0.22%` |
| **Russell 2000** (`^RUT`) | $2,766.06 | 🟢 `+0.54%` |
| **CBOE Volatility (VIX)** (`^VIX`) | $19.61 | 🟢 `+1.82%` |
| **US 10-Year Yield** (`^TNX`) | $5.05 | 🟢 `+2.66%` |

### 🏢 Sector Rotation Heatmap
| Sector | ETF Ticker | 1-Day Change | 1-Month Trend |
| :--- | :---: | :---: | :---: |
| **Technology** | `XLK` | 🟢 `+2.28%` | `-4.98%` |
| **Industrials** | `XLI` | 🟢 `+1.84%` | `+0.18%` |
| **Energy** | `XLE` | 🟢 `+1.40%` | `-6.19%` |
| **Consumer Discretionary** | `XLY` | 🟢 `+0.93%` | `+2.75%` |
| **Utilities** | `XLU` | 🟢 `+0.76%` | `+0.50%` |
| **Financials** | `XLF` | 🔴 `-0.05%` | `-1.25%` |
| **Materials** | `XLB` | 🔴 `-0.27%` | `-3.67%` |
| **Real Estate** | `XLRE` | 🔴 `-0.30%` | `-0.18%` |
| **Consumer Staples** | `XLP` | 🔴 `-0.76%` | `-0.34%` |
| **Healthcare** | `XLV` | 🔴 `-1.37%` | `-2.06%` |

### 🎯 Top Momentum & Conviction Factor Rankings
| Ticker | Price | 1-Day % | RSI (14) | 20-DMA Trend | Conviction Score |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **AMD** | $463.70 | 🟢 `+8.40%` | `43.85` | Bearish (Below 20-DMA) | **88 / 100** |
| **AVGO** | $341.86 | 🟢 `+5.41%` | `52.51` | Bullish (Above 20-DMA) | **78 / 100** |
| **TSLA** | $424.46 | 🟢 `+2.59%` | `63.41` | Bullish (Above 20-DMA) | **69 / 100** |
| **META** | $647.97 | 🟢 `+2.29%` | `51.5` | Bullish (Above 20-DMA) | **62 / 100** |
| **GOOGL** | $299.98 | 🟢 `+1.63%` | `56.18` | Bullish (Above 20-DMA) | **61 / 100** |
| **NVDA** | $156.67 | 🟢 `+2.70%` | `44.72` | Bearish (Below 20-DMA) | **60 / 100** |
| **AMZN** | $262.48 | 🟢 `+1.45%` | `45.01` | Bullish (Above 20-DMA) | **54 / 100** |
| **AAPL** | $351.19 | 🔴 `-0.79%` | `53.13` | Bullish (Above 20-DMA) | **47 / 100** |

---

## ⚙️ Architecture & Automated Execution

- **Cloud Uptime Monitoring:** Executes automated HTTP/TCP probes verifying backend API latency and uptime.
- **Quantitative ML Engine:** Ingests market closing feeds, computing 14-period RSI, moving average trends, and multi-factor ranking signals.
- **Scheduled CI/CD Pipeline:** Powered by GitHub Actions running twice daily on schedule (`13:30 UTC` pre-market & `21:30 UTC` market close).

---

### 👤 Author
**Benjamin Bamisile** ([@benjaminbob21](https://github.com/benjaminbob21))  
Automated SRE & Quantitative Engineering Stack
