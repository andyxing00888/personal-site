# Kalshi paper trading

Forward test of Kalshi strategies: forecast-free rules on weather, econ and a diversified non-sports basket (rules in [strategies.py](paper/strategies.py)), plus the experiments below.

## Summary (as of 2026-12-30)

| Metric | Value |
|---|--:|
| 🔴 Total P&L | **$-31.00** over 3658 fills |
| 🔴 P&L / contract | -0.8¢ |
| Win rate | 73% |
| Profit factor | 0.94 |
| Max drawdown | -$53.80 |
| Sharpe (ann.) | -2.32 |
| 🟢 Today | $+1.61 (50 fills) |

Full dashboard: https://functionalleaf.github.io/kalshi-weather/

## Other experiments

| Experiment | Data | Status |
|---|--:|--:|
| Liquidity rewards (`lip.py`) | — | error: https://api.elections.kalshi.com/trade-api/v2/markets/KXANTHSHARE-26NOV02-5.5?: HTTP Error 404: Not Found |
| S&P/Nasdaq cross-series arb (`consistency.py`) | 728 runs | 1 arbs after fees, best edge +1.0¢ |
| Kalshi vs Polymarket sports (`xvenue.py`) | 205 runs | 12928 team quotes, 0 buy-Kalshi arbs after fees |

## Scoreboard

| Strategy | Fills | P&L / contract | 95% CI | Total | Verdict |
|---|--:|--:|--:|--:|--:|
| `bump` 24h | 1 | +29.0¢ | — | $+0.29 | collecting (1/100) |
| `bump` 30h | 2 | +22.0¢ | — | $+0.44 | collecting (2/100) |
| `fade_move` 18h | 103 | -1.7¢ | -11.3¢ to +8.5¢ | $-1.72 | no edge yet (CI spans 0) |
| `fade_move` 24h | 123 | -0.7¢ | -9.6¢ to +8.5¢ | $-0.81 | no edge yet (CI spans 0) |
| `fade_move` 30h | 97 | -4.3¢ | -13.8¢ to +5.3¢ | $-4.19 | collecting (97/100) |
| `fav_longshot` 18h | 554 | -2.5¢ | -6.4¢ to +1.5¢ | $-13.97 | no edge yet (CI spans 0) |
| `fav_longshot` 24h | 513 | +2.6¢ | -1.2¢ to +6.5¢ | $+13.44 | no edge yet (CI spans 0) |
| `fav_longshot` 30h | 535 | -0.6¢ | -4.5¢ to +3.0¢ | $-3.06 | no edge yet (CI spans 0) |
| `follow_move` 18h | 103 | -3.0¢ | -13.9¢ to +8.2¢ | $-3.12 | no edge yet (CI spans 0) |
| `follow_move` 24h | 127 | +1.3¢ | -7.1¢ to +11.1¢ | $+1.69 | no edge yet (CI spans 0) |
| `follow_move` 30h | 94 | -1.7¢ | -11.7¢ to +8.1¢ | $-1.63 | collecting (94/100) |
| `overround` 18h | 60 | +4.5¢ | -3.0¢ to +11.4¢ | $+2.73 | collecting (60/100) |
| `overround` 24h | 39 | +1.9¢ | -9.1¢ to +11.5¢ | $+0.76 | collecting (39/100) |
| `overround` 30h | 53 | +2.0¢ | -7.7¢ to +10.8¢ | $+1.07 | collecting (53/100) |
| `rv_updown_3c` 6h | 41 | -21.8¢ | -33.3¢ to -9.8¢ | $-8.92 | collecting (41/100) |
| `rv_updown_6c` 6h | 37 | -19.6¢ | -33.3¢ to -5.4¢ | $-7.26 | collecting (37/100) |
| `sell_longshot` 6h | 235 | -1.9¢ | -5.0¢ to +1.2¢ | $-4.40 | no edge yet (CI spans 0) |
| `sell_longshot` 12h | 72 | -7.1¢ | -17.2¢ to +0.6¢ | $-5.13 | collecting (72/100) |
| `sell_longshot_div` 6h | 331 | +1.5¢ | -2.1¢ to +4.7¢ | $+5.12 | no edge yet (CI spans 0) |
| `sell_longshot_div` 24h | 403 | -0.5¢ | -5.3¢ to +3.5¢ | $-2.20 | no edge yet (CI spans 0) |
| `tails` 18h | 49 | -3.9¢ | -15.5¢ to +6.9¢ | $-1.89 | collecting (49/100) |
| `tails` 24h | 42 | +5.4¢ | -4.3¢ to +13.3¢ | $+2.26 | collecting (42/100) |
| `tails` 30h | 44 | -1.1¢ | -11.9¢ to +8.8¢ | $-0.50 | collecting (44/100) |

## Daily reports

- [2026-12-30](paper/reports/2026-12-30.md)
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
