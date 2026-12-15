# ⚡ System Pulse

[![Infrastructure Uptime](https://img.shields.io/badge/Infrastructure-100.0%25%20Uptime-brightgreen?style=for-the-badge&logo=oracle)]()
[![Market Regime](https://img.shields.io/badge/Market%20Regime-Risk-Off-blue?style=for-the-badge&logo=tradingview)]()
[![Automated Sync](https://img.shields.io/badge/Telemetry-Automated%20GitHub%20Actions-purple?style=for-the-badge&logo=githubactions)]()

> **System Pulse** is an automated dual-engine telemetry dashboard. It monitors 24/7 cloud infrastructure health across Oracle Cloud / APIs and generates daily quantitative market sector momentum & factor scores at market close.

*Last Telemetry Refresh: `2026-12-15 15:35:56 UTC`*

---

## 🛰️ 1. Cloud Infrastructure & Service Health

**Overall Status:** `🟢 Operational` | **Uptime:** `100.0%` | **Avg Latency:** `86.0 ms`

| Monitored Service | Target / Endpoint | Status | Response Time |
| :--- | :--- | :---: | :---: |
| **Oracle Always-Free Production Cluster** | `tcp://cloud-node-01.internal:22` | 🟢 UP | `87.17 ms` *(code: 200)* |
| **GitHub Core API** | `https://api.github.com/zen` | 🟢 UP | `47.41 ms` *(code: 403)* |
| **SEC EDGAR API Gateway** | `https://data.sec.gov/submissions/...` | 🟢 UP | `177.62 ms` *(code: 200)* |
| **PyPI Package Registry** | `https://pypi.org/pypi/requests/json` | 🟢 UP | `31.81 ms` *(code: 200)* |

---

## 📈 2. Daily Market Pulse & Sector Momentum

**Macro Regime:** `Risk-Off (High Volatility / Defensive)` | **VIX Volatility:** `24.96`

### 📊 Major Indices
| Index | Level | 1-Day Change |
| :--- | :---: | :---: |
| **S&P 500** (`^GSPC`) | $6,960.37 | 🔴 `-0.35%` |
| **Nasdaq Composite** (`^IXIC`) | $23,327.29 | 🟢 `+0.08%` |
| **Dow Jones** (`^DJI`) | $48,121.90 | 🔴 `-0.78%` |
| **Russell 2000** (`^RUT`) | $2,614.74 | 🔴 `-0.22%` |
| **CBOE Volatility (VIX)** (`^VIX`) | $24.96 | 🟢 `+1.42%` |
| **US 10-Year Yield** (`^TNX`) | $4.86 | 🔴 `-0.04%` |

### 🏢 Sector Rotation Heatmap
| Sector | ETF Ticker | 1-Day Change | 1-Month Trend |
| :--- | :---: | :---: | :---: |
| **Real Estate** | `XLRE` | 🟢 `+0.55%` | `-1.06%` |
| **Utilities** | `XLU` | 🟢 `+0.18%` | `-4.30%` |
| **Technology** | `XLK` | 🔴 `-0.07%` | `-7.09%` |
| **Consumer Discretionary** | `XLY` | 🔴 `-0.26%` | `-2.56%` |
| **Consumer Staples** | `XLP` | 🔴 `-0.35%` | `-4.17%` |
| **Industrials** | `XLI` | 🔴 `-0.60%` | `-2.71%` |
| **Energy** | `XLE` | 🔴 `-0.70%` | `-9.14%` |
| **Financials** | `XLF` | 🔴 `-0.86%` | `-8.56%` |
| **Healthcare** | `XLV` | 🔴 `-0.90%` | `-5.90%` |
| **Materials** | `XLB` | 🔴 `-0.90%` | `-5.46%` |

### 🎯 Top Momentum & Conviction Factor Rankings
| Ticker | Price | 1-Day % | RSI (14) | 20-DMA Trend | Conviction Score |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **META** | $670.12 | 🟢 `+1.67%` | `69.87` | Bullish (Above 20-DMA) | **68 / 100** |
| **AVGO** | $352.88 | 🟢 `+1.37%` | `70.18` | Bullish (Above 20-DMA) | **66 / 100** |
| **TSLA** | $369.83 | 🟢 `+2.00%` | `44.99` | Bearish (Below 20-DMA) | **57 / 100** |
| **AMZN** | $255.12 | 🟢 `+0.73%` | `52.64` | Bearish (Below 20-DMA) | **54 / 100** |
| **AMD** | $409.01 | 🟢 `+0.13%` | `49.15` | Bearish (Below 20-DMA) | **50 / 100** |
| **GOOGL** | $266.46 | 🔴 `-0.05%` | `41.34` | Bearish (Below 20-DMA) | **45 / 100** |
| **LLY** | $1,356.15 | 🔴 `-0.53%` | `37.62` | Bearish (Below 20-DMA) | **41 / 100** |
| **MSFT** | $429.51 | 🟢 `+0.31%` | `24.58` | Bearish (Below 20-DMA) | **38 / 100** |

---

## ⚙️ Architecture & Automated Execution

- **Cloud Uptime Monitoring:** Executes automated HTTP/TCP probes verifying backend API latency and uptime.
- **Quantitative ML Engine:** Ingests market closing feeds, computing 14-period RSI, moving average trends, and multi-factor ranking signals.
- **Scheduled CI/CD Pipeline:** Powered by GitHub Actions running twice daily on schedule (`13:30 UTC` pre-market & `21:30 UTC` market close).

---

### 👤 Author
**Benjamin Bamisile** ([@benjaminbob21](https://github.com/benjaminbob21))  
Automated SRE & Quantitative Engineering Stack
