# ⚡ System Pulse

[![Infrastructure Uptime](https://img.shields.io/badge/Infrastructure-100.0%25%20Uptime-brightgreen?style=for-the-badge&logo=oracle)]()
[![Market Regime](https://img.shields.io/badge/Market%20Regime-Risk-Off-blue?style=for-the-badge&logo=tradingview)]()
[![Automated Sync](https://img.shields.io/badge/Telemetry-Automated%20GitHub%20Actions-purple?style=for-the-badge&logo=githubactions)]()

> **System Pulse** is an automated dual-engine telemetry dashboard. It monitors 24/7 cloud infrastructure health across Oracle Cloud / APIs and generates daily quantitative market sector momentum & factor scores at market close.

*Last Telemetry Refresh: `2026-12-16 06:43:48 UTC`*

---

## 🛰️ 1. Cloud Infrastructure & Service Health

**Overall Status:** `🟢 Operational` | **Uptime:** `100.0%` | **Avg Latency:** `41.55 ms`

| Monitored Service | Target / Endpoint | Status | Response Time |
| :--- | :--- | :---: | :---: |
| **Oracle Always-Free Production Cluster** | `tcp://cloud-node-01.internal:22` | 🟢 UP | `25.94 ms` *(code: 200)* |
| **GitHub Core API** | `https://api.github.com/zen` | 🟢 UP | `82.8 ms` *(code: 200)* |
| **SEC EDGAR API Gateway** | `https://data.sec.gov/submissions/...` | 🟢 UP | `46.98 ms` *(code: 200)* |
| **PyPI Package Registry** | `https://pypi.org/pypi/requests/json` | 🟢 UP | `10.46 ms` *(code: 200)* |

---

## 📈 2. Daily Market Pulse & Sector Momentum

**Macro Regime:** `Risk-Off (High Volatility / Defensive)` | **VIX Volatility:** `24.61`

### 📊 Major Indices
| Index | Level | 1-Day Change |
| :--- | :---: | :---: |
| **S&P 500** (`^GSPC`) | $6,984.58 | 🔴 `-1.15%` |
| **Nasdaq Composite** (`^IXIC`) | $23,308.75 | 🔴 `-1.18%` |
| **Dow Jones** (`^DJI`) | $48,499.55 | 🔴 `-1.01%` |
| **Russell 2000** (`^RUT`) | $2,620.58 | 🔴 `-0.97%` |
| **CBOE Volatility (VIX)** (`^VIX`) | $24.61 | 🟢 `+5.85%` |
| **US 10-Year Yield** (`^TNX`) | $4.86 | 🔴 `-0.49%` |

### 🏢 Sector Rotation Heatmap
| Sector | ETF Ticker | 1-Day Change | 1-Month Trend |
| :--- | :---: | :---: | :---: |
| **Utilities** | `XLU` | 🟢 `+0.81%` | `-4.47%` |
| **Consumer Discretionary** | `XLY` | 🟢 `+0.14%` | `-2.30%` |
| **Real Estate** | `XLRE` | 🔴 `-0.07%` | `-1.60%` |
| **Consumer Staples** | `XLP` | 🔴 `-0.26%` | `-3.83%` |
| **Healthcare** | `XLV` | 🔴 `-0.59%` | `-5.05%` |
| **Industrials** | `XLI` | 🔴 `-0.84%` | `-2.12%` |
| **Energy** | `XLE` | 🔴 `-0.92%` | `-8.49%` |
| **Financials** | `XLF` | 🔴 `-1.20%` | `-7.77%` |
| **Materials** | `XLB` | 🔴 `-1.52%` | `-4.60%` |
| **Technology** | `XLK` | 🔴 `-1.85%` | `-7.02%` |

### 🎯 Top Momentum & Conviction Factor Rankings
| Ticker | Price | 1-Day % | RSI (14) | 20-DMA Trend | Conviction Score |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **TSLA** | $362.57 | 🟢 `+3.84%` | `41.91` | Bearish (Below 20-DMA) | **65 / 100** |
| **AVGO** | $348.12 | 🔴 `-0.76%` | `62.71` | Bullish (Above 20-DMA) | **52 / 100** |
| **AMZN** | $253.28 | 🟢 `+0.35%` | `48.08` | Bearish (Below 20-DMA) | **50 / 100** |
| **LLY** | $1,363.35 | 🔴 `-0.84%` | `49.74` | Bearish (Below 20-DMA) | **45 / 100** |
| **BRK-B** | $561.38 | 🟢 `+0.12%` | `39.19` | Bearish (Below 20-DMA) | **45 / 100** |
| **GOOGL** | $266.59 | 🔴 `-0.84%` | `39.71` | Bearish (Below 20-DMA) | **40 / 100** |
| **META** | $659.14 | 🔴 `-4.03%` | `65.5` | Bullish (Above 20-DMA) | **37 / 100** |
| **AAPL** | $332.67 | 🔴 `-1.77%` | `34.13` | Bearish (Below 20-DMA) | **33 / 100** |

---

## ⚙️ Architecture & Automated Execution

- **Cloud Uptime Monitoring:** Executes automated HTTP/TCP probes verifying backend API latency and uptime.
- **Quantitative ML Engine:** Ingests market closing feeds, computing 14-period RSI, moving average trends, and multi-factor ranking signals.
- **Scheduled CI/CD Pipeline:** Powered by GitHub Actions running twice daily on schedule (`13:30 UTC` pre-market & `21:30 UTC` market close).

---

### 👤 Author
**Benjamin Bamisile** ([@benjaminbob21](https://github.com/benjaminbob21))  
Automated SRE & Quantitative Engineering Stack
