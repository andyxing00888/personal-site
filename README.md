# Kalshi paper trading

Forward test of Kalshi strategies: forecast-free rules on weather, econ and a diversified non-sports basket (rules in [strategies.py](paper/strategies.py)), plus the experiments below.

## Summary (as of 2026-12-28)

| Metric | Value |
|---|--:|
| 🔴 Total P&L | **$-29.00** over 3541 fills |
| 🔴 P&L / contract | -0.8¢ |
| Win rate | 73% |
| Profit factor | 0.95 |
| Max drawdown | -$53.80 |
| Sharpe (ann.) | -2.22 |
| 🟢 Today | $+3.98 (58 fills) |

Full dashboard: https://functionalleaf.github.io/kalshi-weather/

## Other experiments

| Experiment | Data | Status |
|---|--:|--:|
| Liquidity rewards (`lip.py`) | — | error: https://api.elections.kalshi.com/trade-api/v2/markets/KXANTHSHARE-26NOV02-5.5?: HTTP Error 404: Not Found |
| S&P/Nasdaq cross-series arb (`consistency.py`) | 705 runs | 1 arbs after fees, best edge +1.0¢ |
| Kalshi vs Polymarket sports (`xvenue.py`) | 205 runs | 12928 team quotes, 0 buy-Kalshi arbs after fees |

## Scoreboard

| Strategy | Fills | P&L / contract | 95% CI | Total | Verdict |
|---|--:|--:|--:|--:|--:|
| `bump` 24h | 1 | +29.0¢ | — | $+0.29 | collecting (1/100) |
| `bump` 30h | 2 | +22.0¢ | — | $+0.44 | collecting (2/100) |
| `fade_move` 18h | 97 | +1.3¢ | -10.5¢ to +12.2¢ | $+1.26 | collecting (97/100) |
| `fade_move` 24h | 123 | -0.7¢ | -9.6¢ to +8.5¢ | $-0.81 | no edge yet (CI spans 0) |
| `fade_move` 30h | 90 | -5.2¢ | -16.2¢ to +6.2¢ | $-4.66 | collecting (90/100) |
| `fav_longshot` 18h | 527 | -2.9¢ | -7.0¢ to +1.1¢ | $-15.53 | no edge yet (CI spans 0) |
| `fav_longshot` 24h | 507 | +2.5¢ | -1.5¢ to +6.6¢ | $+12.87 | no edge yet (CI spans 0) |
| `fav_longshot` 30h | 521 | -0.4¢ | -4.4¢ to +3.3¢ | $-2.28 | no edge yet (CI spans 0) |
| `follow_move` 18h | 99 | -5.3¢ | -16.7¢ to +6.5¢ | $-5.23 | collecting (99/100) |
| `follow_move` 24h | 127 | +1.3¢ | -7.1¢ to +11.1¢ | $+1.69 | no edge yet (CI spans 0) |
| `follow_move` 30h | 89 | +0.8¢ | -8.9¢ to +11.0¢ | $+0.72 | collecting (89/100) |
| `overround` 18h | 56 | +5.6¢ | -1.4¢ to +12.7¢ | $+3.12 | collecting (56/100) |
| `overround` 24h | 39 | +1.9¢ | -9.1¢ to +11.5¢ | $+0.76 | collecting (39/100) |
| `overround` 30h | 52 | +1.7¢ | -8.2¢ to +10.2¢ | $+0.87 | collecting (52/100) |
| `rv_updown_3c` 6h | 39 | -21.9¢ | -34.5¢ to -9.6¢ | $-8.54 | collecting (39/100) |
| `rv_updown_6c` 6h | 35 | -19.8¢ | -33.7¢ to -6.0¢ | $-6.94 | collecting (35/100) |
| `sell_longshot` 6h | 231 | -2.1¢ | -5.5¢ to +1.0¢ | $-4.86 | no edge yet (CI spans 0) |
| `sell_longshot` 12h | 69 | -6.4¢ | -16.0¢ to +2.1¢ | $-4.43 | collecting (69/100) |
| `sell_longshot_div` 6h | 324 | +1.4¢ | -2.0¢ to +4.7¢ | $+4.65 | no edge yet (CI spans 0) |
| `sell_longshot_div` 24h | 381 | -1.0¢ | -5.6¢ to +2.8¢ | $-3.82 | no edge yet (CI spans 0) |
| `tails` 18h | 47 | -2.4¢ | -14.2¢ to +7.1¢ | $-1.15 | collecting (47/100) |
| `tails` 24h | 42 | +5.4¢ | -4.3¢ to +13.3¢ | $+2.26 | collecting (42/100) |
| `tails` 30h | 43 | +0.7¢ | -9.4¢ to +9.8¢ | $+0.32 | collecting (43/100) |

## Daily reports

- [2026-12-28](paper/reports/2026-12-28.md)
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
