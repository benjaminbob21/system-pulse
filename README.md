# ⚡ System Pulse

[![Infrastructure Uptime](https://img.shields.io/badge/Infrastructure-100.0%25%20Uptime-brightgreen?style=for-the-badge&logo=oracle)]()
[![Market Regime](https://img.shields.io/badge/Market%20Regime-Neutral-blue?style=for-the-badge&logo=tradingview)]()
[![Automated Sync](https://img.shields.io/badge/Telemetry-Automated%20GitHub%20Actions-purple?style=for-the-badge&logo=githubactions)]()

> **System Pulse** is an automated dual-engine telemetry dashboard. It monitors 24/7 cloud infrastructure health across Oracle Cloud / APIs and generates daily quantitative market sector momentum & factor scores at market close.

*Last Telemetry Refresh: `2026-12-18 00:54:52 UTC`*

---

## 🛰️ 1. Cloud Infrastructure & Service Health

**Overall Status:** `🟢 Operational` | **Uptime:** `100.0%` | **Avg Latency:** `33.52 ms`

| Monitored Service | Target / Endpoint | Status | Response Time |
| :--- | :--- | :---: | :---: |
| **Oracle Always-Free Production Cluster** | `tcp://cloud-node-01.internal:22` | 🟢 UP | `7.67 ms` *(code: 200)* |
| **GitHub Core API** | `https://api.github.com/zen` | 🟢 UP | `27.52 ms` *(code: 200)* |
| **SEC EDGAR API Gateway** | `https://data.sec.gov/submissions/...` | 🟢 UP | `75.92 ms` *(code: 200)* |
| **PyPI Package Registry** | `https://pypi.org/pypi/requests/json` | 🟢 UP | `22.98 ms` *(code: 200)* |

---

## 📈 2. Daily Market Pulse & Sector Momentum

**Macro Regime:** `Neutral / Stable` | **VIX Volatility:** `20.38`

### 📊 Major Indices
| Index | Level | 1-Day Change |
| :--- | :---: | :---: |
| **S&P 500** (`^GSPC`) | $7,196.60 | 🟢 `+3.19%` |
| **Nasdaq Composite** (`^IXIC`) | $24,420.18 | 🟢 `+4.14%` |
| **Dow Jones** (`^DJI`) | $48,973.79 | 🟢 `+2.21%` |
| **Russell 2000** (`^RUT`) | $2,667.86 | 🟢 `+2.34%` |
| **CBOE Volatility (VIX)** (`^VIX`) | $20.38 | 🔴 `-14.26%` |
| **US 10-Year Yield** (`^TNX`) | $4.97 | 🟢 `+1.55%` |

### 🏢 Sector Rotation Heatmap
| Sector | ETF Ticker | 1-Day Change | 1-Month Trend |
| :--- | :---: | :---: | :---: |
| **Technology** | `XLK` | 🟢 `+5.71%` | `+1.02%` |
| **Energy** | `XLE` | 🟢 `+2.62%` | `-4.24%` |
| **Industrials** | `XLI` | 🟢 `+2.20%` | `-0.62%` |
| **Financials** | `XLF` | 🟢 `+2.03%` | `-3.85%` |
| **Utilities** | `XLU` | 🟢 `+1.81%` | `-1.91%` |
| **Consumer Discretionary** | `XLY` | 🟢 `+1.79%` | `-3.22%` |
| **Materials** | `XLB` | 🟢 `+1.11%` | `-3.94%` |
| **Real Estate** | `XLRE` | 🟢 `+1.03%` | `+1.35%` |
| **Healthcare** | `XLV` | 🟢 `+0.83%` | `-1.86%` |
| **Consumer Staples** | `XLP` | 🟢 `+0.34%` | `-3.47%` |

### 🎯 Top Momentum & Conviction Factor Rankings
| Ticker | Price | 1-Day % | RSI (14) | 20-DMA Trend | Conviction Score |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **NVDA** | $137.77 | 🟢 `+11.75%` | `41.3` | Bearish (Below 20-DMA) | **99 / 100** |
| **AMD** | $507.18 | 🟢 `+11.60%` | `62.84` | Bullish (Above 20-DMA) | **99 / 100** |
| **AVGO** | $389.05 | 🟢 `+7.87%` | `75.1` | Bullish (Above 20-DMA) | **99 / 100** |
| **META** | $703.80 | 🟢 `+3.82%` | `68.78` | Bullish (Above 20-DMA) | **78 / 100** |
| **GOOGL** | $279.92 | 🟢 `+5.23%` | `53.05` | Bullish (Above 20-DMA) | **77 / 100** |
| **AMZN** | $259.43 | 🟢 `+3.65%` | `55.74` | Bullish (Above 20-DMA) | **71 / 100** |
| **TSLA** | $376.03 | 🟢 `+3.43%` | `41.13` | Bearish (Below 20-DMA) | **62 / 100** |
| **MSFT** | $439.20 | 🟢 `+4.00%` | `31.29` | Bearish (Below 20-DMA) | **60 / 100** |

---

## ⚙️ Architecture & Automated Execution

- **Cloud Uptime Monitoring:** Executes automated HTTP/TCP probes verifying backend API latency and uptime.
- **Quantitative ML Engine:** Ingests market closing feeds, computing 14-period RSI, moving average trends, and multi-factor ranking signals.
- **Scheduled CI/CD Pipeline:** Powered by GitHub Actions running twice daily on schedule (`13:30 UTC` pre-market & `21:30 UTC` market close).

---

### 👤 Author
**Benjamin Bamisile** ([@benjaminbob21](https://github.com/benjaminbob21))  
Automated SRE & Quantitative Engineering Stack
