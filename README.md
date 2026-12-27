# Kalshi paper trading

Forward test of Kalshi strategies: forecast-free rules on weather, econ and a diversified non-sports basket (rules in [strategies.py](paper/strategies.py)), plus the experiments below.

## Summary (as of 2026-12-27)

| Metric | Value |
|---|--:|
| 🔴 Total P&L | **$-32.98** over 3483 fills |
| 🔴 P&L / contract | -0.9¢ |
| Win rate | 73% |
| Profit factor | 0.94 |
| Max drawdown | -$53.80 |
| Sharpe (ann.) | -2.57 |
| 🟢 Today | $+3.80 (60 fills) |

Full dashboard: https://functionalleaf.github.io/kalshi-weather/

## Other experiments

| Experiment | Data | Status |
|---|--:|--:|
| Liquidity rewards (`lip.py`) | — | error: https://api.elections.kalshi.com/trade-api/v2/markets/KXANTHSHARE-26NOV02-5.5?: HTTP Error 404: Not Found |
| S&P/Nasdaq cross-series arb (`consistency.py`) | 690 runs | 1 arbs after fees, best edge +1.0¢ |
| Kalshi vs Polymarket sports (`xvenue.py`) | 205 runs | 12928 team quotes, 0 buy-Kalshi arbs after fees |

## Scoreboard

| Strategy | Fills | P&L / contract | 95% CI | Total | Verdict |
|---|--:|--:|--:|--:|--:|
| `bump` 24h | 1 | +29.0¢ | — | $+0.29 | collecting (1/100) |
| `bump` 30h | 2 | +22.0¢ | — | $+0.44 | collecting (2/100) |
| `fade_move` 18h | 95 | +0.1¢ | -10.7¢ to +10.9¢ | $+0.10 | collecting (95/100) |
| `fade_move` 24h | 119 | -0.8¢ | -10.1¢ to +8.7¢ | $-0.99 | no edge yet (CI spans 0) |
| `fade_move` 30h | 89 | -5.8¢ | -15.6¢ to +4.4¢ | $-5.12 | collecting (89/100) |
| `fav_longshot` 18h | 520 | -3.2¢ | -7.2¢ to +1.3¢ | $-16.76 | no edge yet (CI spans 0) |
| `fav_longshot` 24h | 498 | +2.4¢ | -1.4¢ to +6.2¢ | $+12.06 | no edge yet (CI spans 0) |
| `fav_longshot` 30h | 509 | -0.5¢ | -4.5¢ to +3.2¢ | $-2.54 | no edge yet (CI spans 0) |
| `follow_move` 18h | 98 | -5.0¢ | -15.5¢ to +6.3¢ | $-4.88 | collecting (98/100) |
| `follow_move` 24h | 124 | +1.6¢ | -7.8¢ to +11.4¢ | $+2.04 | no edge yet (CI spans 0) |
| `follow_move` 30h | 88 | +1.3¢ | -8.4¢ to +11.0¢ | $+1.16 | collecting (88/100) |
| `overround` 18h | 56 | +5.6¢ | -1.4¢ to +12.7¢ | $+3.12 | collecting (56/100) |
| `overround` 24h | 38 | +1.7¢ | -10.5¢ to +12.1¢ | $+0.63 | collecting (38/100) |
| `overround` 30h | 50 | +1.2¢ | -9.0¢ to +10.1¢ | $+0.59 | collecting (50/100) |
| `rv_updown_3c` 6h | 39 | -21.9¢ | -34.5¢ to -9.6¢ | $-8.54 | collecting (39/100) |
| `rv_updown_6c` 6h | 35 | -19.8¢ | -33.7¢ to -6.0¢ | $-6.94 | collecting (35/100) |
| `sell_longshot` 6h | 230 | -2.1¢ | -5.7¢ to +1.1¢ | $-4.94 | no edge yet (CI spans 0) |
| `sell_longshot` 12h | 66 | -5.6¢ | -15.4¢ to +2.3¢ | $-3.70 | collecting (66/100) |
| `sell_longshot_div` 6h | 320 | +1.4¢ | -2.2¢ to +4.3¢ | $+4.35 | no edge yet (CI spans 0) |
| `sell_longshot_div` 24h | 379 | -1.0¢ | -5.3¢ to +3.3¢ | $-3.95 | no edge yet (CI spans 0) |
| `tails` 18h | 46 | -3.0¢ | -14.9¢ to +8.1¢ | $-1.39 | collecting (46/100) |
| `tails` 24h | 40 | +4.7¢ | -5.3¢ to +13.5¢ | $+1.86 | collecting (40/100) |
| `tails` 30h | 41 | +0.3¢ | -11.0¢ to +10.0¢ | $+0.13 | collecting (41/100) |

## Daily reports

- [2026-12-27](paper/reports/2026-12-27.md)
- [2026-12-26](paper/reports/2026-12-26.md)
- [2026-12-25](paper/reports/2026-12-25.md)
- [2026-12-24](paper/reports/2026-12-24.md)
- [2026-12-23](paper/reports/2026-12-23.md)
- [2026-12-22](paper/reports/2026-12-22.md)
- [2026-12-21](paper/reports/2026-12-21.md)
- [2026-12-20](paper/reports/2026-12-20.md)
- [2026-12-19](paper/reports/2026-12-19.md)
- [2026-12-18](paper/reports/2026-12-18.md)
- [2026-12-17](paper/reports/2026-12-17.md)
- [2026-12-16](paper/reports/2026-12-16.md)
- [2026-12-15](paper/reports/2026-12-15.md)
- [2026-12-14](paper/reports/2026-12-14.md)
