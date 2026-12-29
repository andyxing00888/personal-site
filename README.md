# Kalshi paper trading

Forward test of Kalshi strategies: forecast-free rules on weather, econ and a diversified non-sports basket (rules in [strategies.py](paper/strategies.py)), plus the experiments below.

## Summary (as of 2026-12-29)

| Metric | Value |
|---|--:|
| 🔴 Total P&L | **$-32.61** over 3608 fills |
| 🔴 P&L / contract | -0.9¢ |
| Win rate | 73% |
| Profit factor | 0.94 |
| Max drawdown | -$53.80 |
| Sharpe (ann.) | -2.46 |
| 🔴 Today | $-3.61 (67 fills) |

Full dashboard: https://functionalleaf.github.io/kalshi-weather/

## Other experiments

| Experiment | Data | Status |
|---|--:|--:|
| Liquidity rewards (`lip.py`) | — | error: https://api.elections.kalshi.com/trade-api/v2/markets/KXANTHSHARE-26NOV02-5.5?: HTTP Error 404: Not Found |
| S&P/Nasdaq cross-series arb (`consistency.py`) | 714 runs | 1 arbs after fees, best edge +1.0¢ |
| Kalshi vs Polymarket sports (`xvenue.py`) | 205 runs | 12928 team quotes, 0 buy-Kalshi arbs after fees |

## Scoreboard

| Strategy | Fills | P&L / contract | 95% CI | Total | Verdict |
|---|--:|--:|--:|--:|--:|
| `bump` 24h | 1 | +29.0¢ | — | $+0.29 | collecting (1/100) |
| `bump` 30h | 2 | +22.0¢ | — | $+0.44 | collecting (2/100) |
| `fade_move` 18h | 101 | -0.6¢ | -10.6¢ to +10.3¢ | $-0.64 | no edge yet (CI spans 0) |
| `fade_move` 24h | 123 | -0.7¢ | -9.6¢ to +8.5¢ | $-0.81 | no edge yet (CI spans 0) |
| `fade_move` 30h | 95 | -3.5¢ | -13.6¢ to +6.8¢ | $-3.32 | collecting (95/100) |
| `fav_longshot` 18h | 541 | -2.8¢ | -6.9¢ to +1.2¢ | $-15.30 | no edge yet (CI spans 0) |
| `fav_longshot` 24h | 507 | +2.5¢ | -1.5¢ to +6.6¢ | $+12.87 | no edge yet (CI spans 0) |
| `fav_longshot` 30h | 529 | -0.7¢ | -4.6¢ to +2.8¢ | $-3.58 | no edge yet (CI spans 0) |
| `follow_move` 18h | 102 | -3.6¢ | -15.0¢ to +7.7¢ | $-3.64 | no edge yet (CI spans 0) |
| `follow_move` 24h | 127 | +1.3¢ | -7.1¢ to +11.1¢ | $+1.69 | no edge yet (CI spans 0) |
| `follow_move` 30h | 94 | -1.7¢ | -11.7¢ to +8.1¢ | $-1.63 | collecting (94/100) |
| `overround` 18h | 59 | +4.5¢ | -3.5¢ to +11.9¢ | $+2.67 | collecting (59/100) |
| `overround` 24h | 39 | +1.9¢ | -9.1¢ to +11.5¢ | $+0.76 | collecting (39/100) |
| `overround` 30h | 52 | +1.7¢ | -8.2¢ to +10.2¢ | $+0.87 | collecting (52/100) |
| `rv_updown_3c` 6h | 41 | -21.8¢ | -33.3¢ to -9.8¢ | $-8.92 | collecting (41/100) |
| `rv_updown_6c` 6h | 37 | -19.6¢ | -33.3¢ to -5.4¢ | $-7.26 | collecting (37/100) |
| `sell_longshot` 6h | 234 | -1.9¢ | -5.1¢ to +1.3¢ | $-4.53 | no edge yet (CI spans 0) |
| `sell_longshot` 12h | 69 | -6.4¢ | -16.0¢ to +2.1¢ | $-4.43 | collecting (69/100) |
| `sell_longshot_div` 6h | 330 | +1.5¢ | -2.2¢ to +4.8¢ | $+5.05 | no edge yet (CI spans 0) |
| `sell_longshot_div` 24h | 390 | -0.8¢ | -5.3¢ to +3.4¢ | $-3.06 | no edge yet (CI spans 0) |
| `tails` 18h | 49 | -3.9¢ | -15.5¢ to +6.9¢ | $-1.89 | collecting (49/100) |
| `tails` 24h | 42 | +5.4¢ | -4.3¢ to +13.3¢ | $+2.26 | collecting (42/100) |
| `tails` 30h | 44 | -1.1¢ | -11.9¢ to +8.8¢ | $-0.50 | collecting (44/100) |

## Daily reports

- [2026-12-29](paper/reports/2026-12-29.md)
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
