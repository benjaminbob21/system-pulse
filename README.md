# ⚡ System Pulse

[![Infrastructure Uptime](https://img.shields.io/badge/Infrastructure-100.0%25%20Uptime-brightgreen?style=for-the-badge&logo=oracle)]()
[![Market Regime](https://img.shields.io/badge/Market%20Regime-Risk-Off-blue?style=for-the-badge&logo=tradingview)]()
[![Automated Sync](https://img.shields.io/badge/Telemetry-Automated%20GitHub%20Actions-purple?style=for-the-badge&logo=githubactions)]()

> **System Pulse** is an automated dual-engine telemetry dashboard. It monitors 24/7 cloud infrastructure health across Oracle Cloud / APIs and generates daily quantitative market sector momentum & factor scores at market close.

*Last Telemetry Refresh: `2026-12-17 01:53:06 UTC`*

---

## 🛰️ 1. Cloud Infrastructure & Service Health

**Overall Status:** `🟢 Operational` | **Uptime:** `100.0%` | **Avg Latency:** `64.25 ms`

| Monitored Service | Target / Endpoint | Status | Response Time |
| :--- | :--- | :---: | :---: |
| **Oracle Always-Free Production Cluster** | `tcp://cloud-node-01.internal:22` | 🟢 UP | `26.25 ms` *(code: 200)* |
| **GitHub Core API** | `https://api.github.com/zen` | 🟢 UP | `73.87 ms` *(code: 200)* |
| **SEC EDGAR API Gateway** | `https://data.sec.gov/submissions/...` | 🟢 UP | `113.85 ms` *(code: 200)* |
| **PyPI Package Registry** | `https://pypi.org/pypi/requests/json` | 🟢 UP | `43.04 ms` *(code: 200)* |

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
| **Real Estate** | `XLRE` | 🔴 `-0.07%` | `-0.18%` |
| **Utilities** | `XLU` | 🔴 `-0.62%` | `-3.52%` |
| **Technology** | `XLK` | 🔴 `-0.78%` | `-6.90%` |
| **Consumer Staples** | `XLP` | 🔴 `-1.29%` | `-3.89%` |
| **Healthcare** | `XLV` | 🔴 `-1.41%` | `-5.05%` |
| **Consumer Discretionary** | `XLY` | 🔴 `-1.53%` | `-2.94%` |
| **Financials** | `XLF` | 🔴 `-1.58%` | `-7.46%` |
| **Industrials** | `XLI` | 🔴 `-1.83%` | `-3.37%` |
| **Materials** | `XLB` | 🔴 `-2.24%` | `-5.59%` |
| **Energy** | `XLE` | 🔴 `-2.26%` | `-10.10%` |

### 🎯 Top Momentum & Conviction Factor Rankings
| Ticker | Price | 1-Day % | RSI (14) | 20-DMA Trend | Conviction Score |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **AVGO** | $349.95 | 🟢 `+0.53%` | `69.49` | Bullish (Above 20-DMA) | **62 / 100** |
| **AMD** | $415.79 | 🟢 `+1.78%` | `50.49` | Bearish (Below 20-DMA) | **59 / 100** |
| **META** | $657.72 | 🔴 `-0.22%` | `67.65` | Bullish (Above 20-DMA) | **57 / 100** |
| **TSLA** | $366.18 | 🟢 `+1.00%` | `43.59` | Bearish (Below 20-DMA) | **51 / 100** |
| **AMZN** | $250.87 | 🔴 `-0.95%` | `48.69` | Bearish (Below 20-DMA) | **44 / 100** |
| **GOOGL** | $262.57 | 🔴 `-1.51%` | `39.2` | Bearish (Below 20-DMA) | **37 / 100** |
| **LLY** | $1,347.48 | 🔴 `-1.16%` | `36.12` | Bearish (Below 20-DMA) | **37 / 100** |
| **BRK-B** | $554.25 | 🔴 `-1.27%` | `28.37` | Bearish (Below 20-DMA) | **32 / 100** |

---

## ⚙️ Architecture & Automated Execution

- **Cloud Uptime Monitoring:** Executes automated HTTP/TCP probes verifying backend API latency and uptime.
- **Quantitative ML Engine:** Ingests market closing feeds, computing 14-period RSI, moving average trends, and multi-factor ranking signals.
- **Scheduled CI/CD Pipeline:** Powered by GitHub Actions running twice daily on schedule (`13:30 UTC` pre-market & `21:30 UTC` market close).

---

### 👤 Author
**Benjamin Bamisile** ([@benjaminbob21](https://github.com/benjaminbob21))  
Automated SRE & Quantitative Engineering Stack
