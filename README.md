# Kalshi paper trading

Forward test of Kalshi strategies: forecast-free rules on weather, econ and a diversified non-sports basket (rules in [strategies.py](paper/strategies.py)), plus the experiments below.

## Summary (as of 2026-11-30)

| Metric | Value |
|---|--:|
| 🔴 Total P&L | **$-17.90** over 1975 fills |
| 🔴 P&L / contract | -0.9¢ |
| Win rate | 73% |
| Profit factor | 0.94 |
| Max drawdown | -$40.56 |
| Sharpe (ann.) | -2.18 |
| 🟢 Today | $+1.13 (55 fills) |

Full dashboard: https://functionalleaf.github.io/kalshi-weather/

## Other experiments

| Experiment | Data | Status |
|---|--:|--:|
| Liquidity rewards (`lip.py`), 300/side on watchlist | 519 runs / ~32h | rewards $17,582.44, fills $-38,842.49 (253083 settled, 71193 open) → **net $-21,260.06** |
| S&P/Nasdaq cross-series arb (`consistency.py`) | 401 runs | 0 arbs after fees, best edge -1.0¢ |
| Kalshi vs Polymarket sports (`xvenue.py`) | 205 runs | 12928 team quotes, 0 buy-Kalshi arbs after fees |

## Scoreboard

| Strategy | Fills | P&L / contract | 95% CI | Total | Verdict |
|---|--:|--:|--:|--:|--:|
| `bump` 24h | 1 | +29.0¢ | — | $+0.29 | collecting (1/100) |
| `bump` 30h | 2 | +22.0¢ | — | $+0.44 | collecting (2/100) |
| `fade_move` 18h | 51 | -0.1¢ | -14.2¢ to +15.4¢ | $-0.03 | collecting (51/100) |
| `fade_move` 24h | 70 | +4.5¢ | -8.6¢ to +16.5¢ | $+3.15 | collecting (70/100) |
| `fade_move` 30h | 49 | -7.0¢ | -18.4¢ to +5.1¢ | $-3.43 | collecting (49/100) |
| `fav_longshot` 18h | 287 | -2.0¢ | -7.7¢ to +3.4¢ | $-5.82 | no edge yet (CI spans 0) |
| `fav_longshot` 24h | 300 | +2.6¢ | -2.8¢ to +7.7¢ | $+7.87 | no edge yet (CI spans 0) |
| `fav_longshot` 30h | 301 | -1.1¢ | -6.3¢ to +4.6¢ | $-3.19 | no edge yet (CI spans 0) |
| `follow_move` 18h | 53 | -6.8¢ | -23.5¢ to +10.5¢ | $-3.61 | collecting (53/100) |
| `follow_move` 24h | 71 | -3.9¢ | -16.3¢ to +9.6¢ | $-2.74 | collecting (71/100) |
| `follow_move` 30h | 45 | +0.3¢ | -12.6¢ to +13.6¢ | $+0.12 | collecting (45/100) |
| `overround` 18h | 40 | +5.9¢ | -2.7¢ to +13.8¢ | $+2.35 | collecting (40/100) |
| `overround` 24h | 22 | -4.3¢ | -23.9¢ to +10.6¢ | $-0.95 | collecting (22/100) |
| `overround` 30h | 39 | -2.1¢ | -14.4¢ to +10.1¢ | $-0.83 | collecting (39/100) |
| `rv_updown_3c` 6h | 23 | -22.7¢ | -38.8¢ to -6.7¢ | $-5.21 | collecting (23/100) |
| `rv_updown_6c` 6h | 19 | -27.5¢ | -45.3¢ to -9.9¢ | $-5.22 | collecting (19/100) |
| `sell_longshot` 6h | 138 | -1.9¢ | -5.5¢ to +1.6¢ | $-2.69 | no edge yet (CI spans 0) |
| `sell_longshot` 12h | 17 | -8.6¢ | -25.5¢ to +7.7¢ | $-1.46 | collecting (17/100) |
| `sell_longshot_div` 6h | 164 | +0.9¢ | -4.3¢ to +5.4¢ | $+1.46 | no edge yet (CI spans 0) |
| `sell_longshot_div` 24h | 207 | +0.7¢ | -5.5¢ to +5.8¢ | $+1.43 | no edge yet (CI spans 0) |
| `tails` 18h | 29 | -2.3¢ | -16.2¢ to +10.8¢ | $-0.66 | collecting (29/100) |
| `tails` 24h | 25 | +1.7¢ | -13.2¢ to +13.7¢ | $+0.43 | collecting (25/100) |
| `tails` 30h | 22 | +1.8¢ | -12.3¢ to +13.2¢ | $+0.40 | collecting (22/100) |

## Daily reports

- [2026-11-30](paper/reports/2026-11-30.md)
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
