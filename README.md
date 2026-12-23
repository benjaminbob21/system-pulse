# ⚡ System Pulse

[![Infrastructure Uptime](https://img.shields.io/badge/Infrastructure-100.0%25%20Uptime-brightgreen?style=for-the-badge&logo=oracle)]()
[![Market Regime](https://img.shields.io/badge/Market%20Regime-Neutral-blue?style=for-the-badge&logo=tradingview)]()
[![Automated Sync](https://img.shields.io/badge/Telemetry-Automated%20GitHub%20Actions-purple?style=for-the-badge&logo=githubactions)]()

> **System Pulse** is an automated dual-engine telemetry dashboard. It monitors 24/7 cloud infrastructure health across Oracle Cloud / APIs and generates daily quantitative market sector momentum & factor scores at market close.

*Last Telemetry Refresh: `2026-12-23 01:37:00 UTC`*

---

## 🛰️ 1. Cloud Infrastructure & Service Health

**Overall Status:** `🟢 Operational` | **Uptime:** `100.0%` | **Avg Latency:** `84.57 ms`

| Monitored Service | Target / Endpoint | Status | Response Time |
| :--- | :--- | :---: | :---: |
| **Oracle Always-Free Production Cluster** | `tcp://cloud-node-01.internal:22` | 🟢 UP | `86.94 ms` *(code: 200)* |
| **GitHub Core API** | `https://api.github.com/zen` | 🟢 UP | `47.83 ms` *(code: 200)* |
| **SEC EDGAR API Gateway** | `https://data.sec.gov/submissions/...` | 🟢 UP | `169.11 ms` *(code: 200)* |
| **PyPI Package Registry** | `https://pypi.org/pypi/requests/json` | 🟢 UP | `34.4 ms` *(code: 200)* |

---

## 📈 2. Daily Market Pulse & Sector Momentum

**Macro Regime:** `Neutral / Stable` | **VIX Volatility:** `17.35`

### 📊 Major Indices
| Index | Level | 1-Day Change |
| :--- | :---: | :---: |
| **S&P 500** (`^GSPC`) | $7,318.07 | 🔴 `-0.42%` |
| **Nasdaq Composite** (`^IXIC`) | $24,745.98 | 🔴 `-1.08%` |
| **Dow Jones** (`^DJI`) | $49,781.23 | 🔴 `-0.04%` |
| **Russell 2000** (`^RUT`) | $2,676.87 | 🔴 `-0.70%` |
| **CBOE Volatility (VIX)** (`^VIX`) | $17.35 | 🟢 `+2.06%` |
| **US 10-Year Yield** (`^TNX`) | $5.01 | 🟢 `+0.02%` |

### 🏢 Sector Rotation Heatmap
| Sector | ETF Ticker | 1-Day Change | 1-Month Trend |
| :--- | :---: | :---: | :---: |
| **Energy** | `XLE` | 🟢 `+1.51%` | `+1.81%` |
| **Industrials** | `XLI` | 🟢 `+0.79%` | `+2.97%` |
| **Materials** | `XLB` | 🟢 `+0.60%` | `-1.30%` |
| **Utilities** | `XLU` | 🟢 `+0.52%` | `-0.30%` |
| **Financials** | `XLF` | 🟢 `+0.46%` | `-0.87%` |
| **Healthcare** | `XLV` | 🟢 `+0.41%` | `-0.36%` |
| **Technology** | `XLK` | 🟢 `+0.34%` | `+3.98%` |
| **Real Estate** | `XLRE` | 🟢 `+0.15%` | `+3.42%` |
| **Consumer Discretionary** | `XLY` | 🟢 `+0.12%` | `+0.75%` |
| **Consumer Staples** | `XLP` | 🔴 `-1.12%` | `-2.48%` |

### 🎯 Top Momentum & Conviction Factor Rankings
| Ticker | Price | 1-Day % | RSI (14) | 20-DMA Trend | Conviction Score |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **AVGO** | $399.79 | 🟢 `+2.42%` | `71.77` | Bullish (Above 20-DMA) | **72 / 100** |
| **META** | $722.49 | 🟢 `+1.41%` | `68.73` | Bullish (Above 20-DMA) | **66 / 100** |
| **AMZN** | $269.62 | 🟢 `+1.98%` | `57.42` | Bullish (Above 20-DMA) | **63 / 100** |
| **GOOGL** | $290.16 | 🟢 `+2.72%` | `43.16` | Bullish (Above 20-DMA) | **60 / 100** |
| **MSFT** | $458.76 | 🟢 `+1.46%` | `44.26` | Bearish (Below 20-DMA) | **54 / 100** |
| **AAPL** | $342.01 | 🟢 `+1.26%` | `41.86` | Bearish (Below 20-DMA) | **52 / 100** |
| **BRK-B** | $577.74 | 🟢 `+0.27%` | `53.05` | Bullish (Above 20-DMA) | **52 / 100** |
| **NVDA** | $141.44 | 🟢 `+0.16%` | `39.19` | Bullish (Above 20-DMA) | **45 / 100** |

---

## ⚙️ Architecture & Automated Execution

- **Cloud Uptime Monitoring:** Executes automated HTTP/TCP probes verifying backend API latency and uptime.
- **Quantitative ML Engine:** Ingests market closing feeds, computing 14-period RSI, moving average trends, and multi-factor ranking signals.
- **Scheduled CI/CD Pipeline:** Powered by GitHub Actions running twice daily on schedule (`13:30 UTC` pre-market & `21:30 UTC` market close).

---

### 👤 Author
**Benjamin Bamisile** ([@benjaminbob21](https://github.com/benjaminbob21))  
Automated SRE & Quantitative Engineering Stack
