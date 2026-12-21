# ⚡ System Pulse

[![Infrastructure Uptime](https://img.shields.io/badge/Infrastructure-100.0%25%20Uptime-brightgreen?style=for-the-badge&logo=oracle)]()
[![Market Regime](https://img.shields.io/badge/Market%20Regime-Neutral-blue?style=for-the-badge&logo=tradingview)]()
[![Automated Sync](https://img.shields.io/badge/Telemetry-Automated%20GitHub%20Actions-purple?style=for-the-badge&logo=githubactions)]()

> **System Pulse** is an automated dual-engine telemetry dashboard. It monitors 24/7 cloud infrastructure health across Oracle Cloud / APIs and generates daily quantitative market sector momentum & factor scores at market close.

*Last Telemetry Refresh: `2026-12-21 00:36:41 UTC`*

---

## 🛰️ 1. Cloud Infrastructure & Service Health

**Overall Status:** `🟢 Operational` | **Uptime:** `100.0%` | **Avg Latency:** `79.7 ms`

| Monitored Service | Target / Endpoint | Status | Response Time |
| :--- | :--- | :---: | :---: |
| **Oracle Always-Free Production Cluster** | `tcp://cloud-node-01.internal:22` | 🟢 UP | `42.33 ms` *(code: 200)* |
| **GitHub Core API** | `https://api.github.com/zen` | 🟢 UP | `133.21 ms` *(code: 200)* |
| **SEC EDGAR API Gateway** | `https://data.sec.gov/submissions/...` | 🟢 UP | `93.34 ms` *(code: 200)* |
| **PyPI Package Registry** | `https://pypi.org/pypi/requests/json` | 🟢 UP | `49.93 ms` *(code: 200)* |

---

## 📈 2. Daily Market Pulse & Sector Momentum

**Macro Regime:** `Neutral / Stable` | **VIX Volatility:** `17.39`

### 📊 Major Indices
| Index | Level | 1-Day Change |
| :--- | :---: | :---: |
| **S&P 500** (`^GSPC`) | $7,301.33 | 🟢 `+1.46%` |
| **Nasdaq Composite** (`^IXIC`) | $24,888.18 | 🟢 `+1.92%` |
| **Dow Jones** (`^DJI`) | $49,574.63 | 🟢 `+1.23%` |
| **Russell 2000** (`^RUT`) | $2,687.17 | 🟢 `+0.72%` |
| **CBOE Volatility (VIX)** (`^VIX`) | $17.39 | 🔴 `-14.67%` |
| **US 10-Year Yield** (`^TNX`) | $4.98 | 🟢 `+0.16%` |

### 🏢 Sector Rotation Heatmap
| Sector | ETF Ticker | 1-Day Change | 1-Month Trend |
| :--- | :---: | :---: | :---: |
| **Energy** | `XLE` | 🟢 `+2.32%` | `-1.38%` |
| **Consumer Discretionary** | `XLY` | 🟢 `+2.00%` | `+1.54%` |
| **Technology** | `XLK` | 🟢 `+1.69%` | `+4.72%` |
| **Industrials** | `XLI` | 🟢 `+1.43%` | `+2.86%` |
| **Consumer Staples** | `XLP` | 🟢 `+1.27%` | `-0.80%` |
| **Financials** | `XLF` | 🟢 `+1.22%` | `-1.21%` |
| **Materials** | `XLB` | 🟢 `+1.01%` | `-0.93%` |
| **Utilities** | `XLU` | 🟢 `+0.59%` | `-0.09%` |
| **Real Estate** | `XLRE` | 🟢 `+0.20%` | `+3.31%` |
| **Healthcare** | `XLV` | 🟢 `+0.13%` | `+0.33%` |

### 🎯 Top Momentum & Conviction Factor Rankings
| Ticker | Price | 1-Day % | RSI (14) | 20-DMA Trend | Conviction Score |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **TSLA** | $393.33 | 🟢 `+4.60%` | `42.64` | Bullish (Above 20-DMA) | **69 / 100** |
| **META** | $712.46 | 🟢 `+1.23%` | `69.41` | Bullish (Above 20-DMA) | **65 / 100** |
| **AVGO** | $391.05 | 🟢 `+0.51%` | `73.37` | Bullish (Above 20-DMA) | **64 / 100** |
| **AMZN** | $264.38 | 🟢 `+1.91%` | `56.05` | Bullish (Above 20-DMA) | **62 / 100** |
| **AMD** | $512.84 | 🟢 `+1.12%` | `63.12` | Bullish (Above 20-DMA) | **62 / 100** |
| **BRK-B** | $576.17 | 🟢 `+1.69%` | `51.58` | Bullish (Above 20-DMA) | **59 / 100** |
| **MSFT** | $452.15 | 🟢 `+2.95%` | `38.37` | Bearish (Below 20-DMA) | **58 / 100** |
| **NVDA** | $141.22 | 🟢 `+2.50%` | `42.42` | Bullish (Above 20-DMA) | **58 / 100** |

---

## ⚙️ Architecture & Automated Execution

- **Cloud Uptime Monitoring:** Executes automated HTTP/TCP probes verifying backend API latency and uptime.
- **Quantitative ML Engine:** Ingests market closing feeds, computing 14-period RSI, moving average trends, and multi-factor ranking signals.
- **Scheduled CI/CD Pipeline:** Powered by GitHub Actions running twice daily on schedule (`13:30 UTC` pre-market & `21:30 UTC` market close).

---

### 👤 Author
**Benjamin Bamisile** ([@benjaminbob21](https://github.com/benjaminbob21))  
Automated SRE & Quantitative Engineering Stack
