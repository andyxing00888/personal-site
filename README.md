# Kalshi paper trading

Forward test of Kalshi strategies: forecast-free rules on weather, econ and a diversified non-sports basket (rules in [strategies.py](paper/strategies.py)), plus the experiments below.

## Summary (as of 2026-11-29)

| Metric | Value |
|---|--:|
| 🔴 Total P&L | **$-19.03** over 1920 fills |
| 🔴 P&L / contract | -1.0¢ |
| Win rate | 73% |
| Profit factor | 0.94 |
| Max drawdown | -$40.56 |
| Sharpe (ann.) | -2.36 |
| 🟢 Today | $+3.73 (48 fills) |

Full dashboard: https://functionalleaf.github.io/kalshi-weather/

## Other experiments

| Experiment | Data | Status |
|---|--:|--:|
| Liquidity rewards (`lip.py`), 300/side on watchlist | 498 runs / ~32h | rewards $16,891.82, fills $-37,973.15 (242925 settled, 72275.5 open) → **net $-21,081.32** |
| S&P/Nasdaq cross-series arb (`consistency.py`) | 381 runs | 0 arbs after fees, best edge -1.0¢ |
| Kalshi vs Polymarket sports (`xvenue.py`) | 205 runs | 12928 team quotes, 0 buy-Kalshi arbs after fees |

## Scoreboard

| Strategy | Fills | P&L / contract | 95% CI | Total | Verdict |
|---|--:|--:|--:|--:|--:|
| `bump` 24h | 1 | +29.0¢ | — | $+0.29 | collecting (1/100) |
| `bump` 30h | 2 | +22.0¢ | — | $+0.44 | collecting (2/100) |
| `fade_move` 18h | 51 | -0.1¢ | -14.2¢ to +15.4¢ | $-0.03 | collecting (51/100) |
| `fade_move` 24h | 65 | +6.3¢ | -7.2¢ to +19.4¢ | $+4.09 | collecting (65/100) |
| `fade_move` 30h | 46 | -4.1¢ | -15.7¢ to +8.4¢ | $-1.89 | collecting (46/100) |
| `fav_longshot` 18h | 280 | -2.6¢ | -8.6¢ to +3.1¢ | $-7.17 | no edge yet (CI spans 0) |
| `fav_longshot` 24h | 288 | +2.1¢ | -3.3¢ to +7.1¢ | $+5.99 | no edge yet (CI spans 0) |
| `fav_longshot` 30h | 290 | -0.7¢ | -6.0¢ to +4.7¢ | $-2.09 | no edge yet (CI spans 0) |
| `follow_move` 18h | 53 | -6.8¢ | -23.5¢ to +10.5¢ | $-3.61 | collecting (53/100) |
| `follow_move` 24h | 66 | -5.6¢ | -18.3¢ to +8.2¢ | $-3.70 | collecting (66/100) |
| `follow_move` 30h | 42 | +1.1¢ | -10.3¢ to +14.1¢ | $+0.47 | collecting (42/100) |
| `overround` 18h | 39 | +5.8¢ | -3.0¢ to +13.7¢ | $+2.25 | collecting (39/100) |
| `overround` 24h | 21 | -4.8¢ | -27.1¢ to +11.4¢ | $-1.00 | collecting (21/100) |
| `overround` 30h | 38 | -2.4¢ | -16.3¢ to +10.3¢ | $-0.93 | collecting (38/100) |
| `rv_updown_3c` 6h | 23 | -22.7¢ | -38.8¢ to -6.7¢ | $-5.21 | collecting (23/100) |
| `rv_updown_6c` 6h | 19 | -27.5¢ | -45.3¢ to -9.9¢ | $-5.22 | collecting (19/100) |
| `sell_longshot` 6h | 138 | -1.9¢ | -5.5¢ to +1.6¢ | $-2.69 | no edge yet (CI spans 0) |
| `sell_longshot` 12h | 17 | -8.6¢ | -25.5¢ to +7.7¢ | $-1.46 | collecting (17/100) |
| `sell_longshot_div` 6h | 162 | +0.8¢ | -5.0¢ to +5.1¢ | $+1.29 | no edge yet (CI spans 0) |
| `sell_longshot_div` 24h | 203 | +0.5¢ | -5.6¢ to +5.4¢ | $+0.98 | no edge yet (CI spans 0) |
| `tails` 18h | 29 | -2.3¢ | -16.2¢ to +10.8¢ | $-0.66 | collecting (29/100) |
| `tails` 24h | 25 | +1.7¢ | -13.2¢ to +13.7¢ | $+0.43 | collecting (25/100) |
| `tails` 30h | 22 | +1.8¢ | -12.3¢ to +13.2¢ | $+0.40 | collecting (22/100) |

## Daily reports

- [2026-11-29](paper/reports/2026-11-29.md)
- [2026-11-28](paper/reports/2026-11-28.md)
- [2026-11-27](paper/reports/2026-11-27.md)
- [2026-11-26](paper/reports/2026-11-26.md)
- [2026-11-25](paper/reports/2026-11-25.md)
- [2026-11-24](paper/reports/2026-11-24.md)
- [2026-11-23](paper/reports/2026-11-23.md)
- [2026-11-22](paper/reports/2026-11-22.md)
- [2026-11-21](paper/reports/2026-11-21.md)
- [2026-11-20](paper/reports/2026-11-20.md)
- [2026-11-19](paper/reports/2026-11-19.md)
- [2026-11-18](paper/reports/2026-11-18.md)
- [2026-11-17](paper/reports/2026-11-17.md)
- [2026-11-16](paper/reports/2026-11-16.md)
