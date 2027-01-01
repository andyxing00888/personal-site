# Kalshi paper trading

Forward test of Kalshi strategies: forecast-free rules on weather, econ and a diversified non-sports basket (rules in [strategies.py](paper/strategies.py)), plus the experiments below.

## Summary (as of 2027-01-01)

| Metric | Value |
|---|--:|
| 🔴 Total P&L | **$-38.25** over 3799 fills |
| 🔴 P&L / contract | -1.0¢ |
| Win rate | 73% |
| Profit factor | 0.93 |
| Max drawdown | -$55.14 |
| Sharpe (ann.) | -2.76 |
| 🔴 Today | $-7.23 (76 fills) |

Full dashboard: https://functionalleaf.github.io/kalshi-weather/

## Other experiments

| Experiment | Data | Status |
|---|--:|--:|
| Liquidity rewards (`lip.py`) | — | error: https://api.elections.kalshi.com/trade-api/v2/markets/KXANTHSHARE-26NOV02-5.5?: HTTP Error 404: Not Found |
| S&P/Nasdaq cross-series arb (`consistency.py`) | 745 runs | 1 arbs after fees, best edge +1.0¢ |
| Kalshi vs Polymarket sports (`xvenue.py`) | 205 runs | 12928 team quotes, 0 buy-Kalshi arbs after fees |

## Scoreboard

| Strategy | Fills | P&L / contract | 95% CI | Total | Verdict |
|---|--:|--:|--:|--:|--:|
| `bump` 24h | 1 | +29.0¢ | — | $+0.29 | collecting (1/100) |
| `bump` 30h | 2 | +22.0¢ | — | $+0.44 | collecting (2/100) |
| `fade_move` 18h | 105 | -0.4¢ | -10.3¢ to +9.7¢ | $-0.44 | no edge yet (CI spans 0) |
| `fade_move` 24h | 125 | -0.4¢ | -9.5¢ to +9.3¢ | $-0.55 | no edge yet (CI spans 0) |
| `fade_move` 30h | 105 | -3.4¢ | -12.7¢ to +6.2¢ | $-3.57 | no edge yet (CI spans 0) |
| `fav_longshot` 18h | 575 | -2.2¢ | -6.0¢ to +1.7¢ | $-12.59 | no edge yet (CI spans 0) |
| `fav_longshot` 24h | 524 | +2.8¢ | -0.9¢ to +6.3¢ | $+14.55 | no edge yet (CI spans 0) |
| `fav_longshot` 30h | 552 | -0.2¢ | -4.0¢ to +3.5¢ | $-0.95 | no edge yet (CI spans 0) |
| `follow_move` 18h | 104 | -3.7¢ | -15.0¢ to +7.4¢ | $-3.81 | no edge yet (CI spans 0) |
| `follow_move` 24h | 128 | +0.9¢ | -7.4¢ to +10.6¢ | $+1.11 | no edge yet (CI spans 0) |
| `follow_move` 30h | 98 | -2.1¢ | -12.1¢ to +7.9¢ | $-2.09 | collecting (98/100) |
| `overround` 18h | 63 | +5.1¢ | -2.0¢ to +11.7¢ | $+3.22 | collecting (63/100) |
| `overround` 24h | 40 | +2.4¢ | -8.4¢ to +12.2¢ | $+0.96 | collecting (40/100) |
| `overround` 30h | 54 | +2.5¢ | -6.9¢ to +11.0¢ | $+1.34 | collecting (54/100) |
| `rv_updown_3c` 6h | 45 | -24.6¢ | -36.0¢ to -14.8¢ | $-11.05 | collecting (45/100) |
| `rv_updown_6c` 6h | 41 | -22.6¢ | -35.1¢ to -10.0¢ | $-9.27 | collecting (41/100) |
| `sell_longshot` 6h | 247 | -3.0¢ | -6.1¢ to -0.0¢ | $-7.35 | losing (CI below 0) |
| `sell_longshot` 12h | 73 | -6.8¢ | -15.8¢ to +0.5¢ | $-4.95 | collecting (73/100) |
| `sell_longshot_div` 6h | 343 | +1.5¢ | -2.3¢ to +4.8¢ | $+5.25 | no edge yet (CI spans 0) |
| `sell_longshot_div` 24h | 432 | -2.3¢ | -7.9¢ to +2.1¢ | $-9.88 | no edge yet (CI spans 0) |
| `tails` 18h | 52 | -2.6¢ | -13.7¢ to +7.7¢ | $-1.35 | collecting (52/100) |
| `tails` 24h | 45 | +6.2¢ | -3.1¢ to +13.7¢ | $+2.78 | collecting (45/100) |
| `tails` 30h | 45 | -0.8¢ | -11.1¢ to +9.2¢ | $-0.34 | collecting (45/100) |

## Daily reports

- [2027-01-01](paper/reports/2027-01-01.md)
- [2026-12-31](paper/reports/2026-12-31.md)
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
