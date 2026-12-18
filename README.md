# ⚡ System Pulse

[![Infrastructure Uptime](https://img.shields.io/badge/Infrastructure-100.0%25%20Uptime-brightgreen?style=for-the-badge&logo=oracle)]()
[![Market Regime](https://img.shields.io/badge/Market%20Regime-Neutral-blue?style=for-the-badge&logo=tradingview)]()
[![Automated Sync](https://img.shields.io/badge/Telemetry-Automated%20GitHub%20Actions-purple?style=for-the-badge&logo=githubactions)]()

> **System Pulse** is an automated dual-engine telemetry dashboard. It monitors 24/7 cloud infrastructure health across Oracle Cloud / APIs and generates daily quantitative market sector momentum & factor scores at market close.

*Last Telemetry Refresh: `2026-12-18 18:16:52 UTC`*

---

## 🛰️ 1. Cloud Infrastructure & Service Health

**Overall Status:** `🟢 Operational` | **Uptime:** `100.0%` | **Avg Latency:** `105.56 ms`

| Monitored Service | Target / Endpoint | Status | Response Time |
| :--- | :--- | :---: | :---: |
| **Oracle Always-Free Production Cluster** | `tcp://cloud-node-01.internal:22` | 🟢 UP | `51.31 ms` *(code: 200)* |
| **GitHub Core API** | `https://api.github.com/zen` | 🟢 UP | `163.15 ms` *(code: 200)* |
| **SEC EDGAR API Gateway** | `https://data.sec.gov/submissions/...` | 🟢 UP | `179.48 ms` *(code: 200)* |
| **PyPI Package Registry** | `https://pypi.org/pypi/requests/json` | 🟢 UP | `28.32 ms` *(code: 200)* |

---

## 📈 2. Daily Market Pulse & Sector Momentum

**Macro Regime:** `Neutral / Stable` | **VIX Volatility:** `18.22`

### 📊 Major Indices
| Index | Level | 1-Day Change |
| :--- | :---: | :---: |
| **S&P 500** (`^GSPC`) | $7,290.44 | 🟢 `+1.30%` |
| **Nasdaq Composite** (`^IXIC`) | $24,761.69 | 🟢 `+1.40%` |
| **Dow Jones** (`^DJI`) | $49,596.10 | 🟢 `+1.27%` |
| **Russell 2000** (`^RUT`) | $2,690.48 | 🟢 `+0.85%` |
| **CBOE Volatility (VIX)** (`^VIX`) | $18.22 | 🔴 `-10.60%` |
| **US 10-Year Yield** (`^TNX`) | $4.98 | 🟢 `+0.16%` |

### 🏢 Sector Rotation Heatmap
| Sector | ETF Ticker | 1-Day Change | 1-Month Trend |
| :--- | :---: | :---: | :---: |
| **Consumer Discretionary** | `XLY` | 🟢 `+2.09%` | `-1.20%` |
| **Energy** | `XLE` | 🟢 `+2.05%` | `-2.28%` |
| **Industrials** | `XLI` | 🟢 `+1.56%` | `+0.94%` |
| **Consumer Staples** | `XLP` | 🟢 `+1.40%` | `-2.12%` |
| **Financials** | `XLF` | 🟢 `+1.32%` | `-2.58%` |
| **Materials** | `XLB` | 🟢 `+1.24%` | `-2.75%` |
| **Technology** | `XLK` | 🟢 `+1.10%` | `+2.13%` |
| **Real Estate** | `XLRE` | 🟢 `+0.75%` | `+2.11%` |
| **Utilities** | `XLU` | 🟢 `+0.56%` | `-1.36%` |
| **Healthcare** | `XLV` | 🟢 `+0.29%` | `-1.58%` |

### 🎯 Top Momentum & Conviction Factor Rankings
| Ticker | Price | 1-Day % | RSI (14) | 20-DMA Trend | Conviction Score |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **META** | $714.11 | 🟢 `+1.46%` | `69.66` | Bullish (Above 20-DMA) | **67 / 100** |
| **AMZN** | $265.85 | 🟢 `+2.47%` | `57.39` | Bullish (Above 20-DMA) | **66 / 100** |
| **TSLA** | $390.27 | 🟢 `+3.79%` | `41.35` | Bullish (Above 20-DMA) | **64 / 100** |
| **AVGO** | $389.95 | 🟢 `+0.23%` | `73.16` | Bullish (Above 20-DMA) | **62 / 100** |
| **AMD** | $512.34 | 🟢 `+1.02%` | `63.06` | Bullish (Above 20-DMA) | **61 / 100** |
| **BRK-B** | $573.92 | 🟢 `+1.29%` | `49.84` | Bullish (Above 20-DMA) | **56 / 100** |
| **AAPL** | $337.32 | 🟢 `+2.61%` | `34.71` | Bearish (Below 20-DMA) | **55 / 100** |
| **MSFT** | $447.83 | 🟢 `+1.96%` | `36.55` | Bearish (Below 20-DMA) | **53 / 100** |

---

## ⚙️ Architecture & Automated Execution

- **Cloud Uptime Monitoring:** Executes automated HTTP/TCP probes verifying backend API latency and uptime.
- **Quantitative ML Engine:** Ingests market closing feeds, computing 14-period RSI, moving average trends, and multi-factor ranking signals.
- **Scheduled CI/CD Pipeline:** Powered by GitHub Actions running twice daily on schedule (`13:30 UTC` pre-market & `21:30 UTC` market close).

---

### 👤 Author
**Benjamin Bamisile** ([@benjaminbob21](https://github.com/benjaminbob21))  
Automated SRE & Quantitative Engineering Stack
