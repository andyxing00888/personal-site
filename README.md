# Kalshi paper trading

Forward test of Kalshi strategies: forecast-free rules on weather, econ and a diversified non-sports basket (rules in [strategies.py](paper/strategies.py)), plus the experiments below.

## Summary (as of 2026-12-31)

| Metric | Value |
|---|--:|
| 🔴 Total P&L | **$-31.02** over 3723 fills |
| 🔴 P&L / contract | -0.8¢ |
| Win rate | 73% |
| Profit factor | 0.94 |
| Max drawdown | -$53.80 |
| Sharpe (ann.) | -2.30 |
| 🔴 Today | $-0.02 (65 fills) |

Full dashboard: https://functionalleaf.github.io/kalshi-weather/

## Other experiments

| Experiment | Data | Status |
|---|--:|--:|
| Liquidity rewards (`lip.py`) | — | error: https://api.elections.kalshi.com/trade-api/v2/markets/KXANTHSHARE-26NOV02-5.5?: HTTP Error 404: Not Found |
| S&P/Nasdaq cross-series arb (`consistency.py`) | 741 runs | 1 arbs after fees, best edge +1.0¢ |
| Kalshi vs Polymarket sports (`xvenue.py`) | 205 runs | 12928 team quotes, 0 buy-Kalshi arbs after fees |

## Scoreboard

| Strategy | Fills | P&L / contract | 95% CI | Total | Verdict |
|---|--:|--:|--:|--:|--:|
| `bump` 24h | 1 | +29.0¢ | — | $+0.29 | collecting (1/100) |
| `bump` 30h | 2 | +22.0¢ | — | $+0.44 | collecting (2/100) |
| `fade_move` 18h | 103 | -1.7¢ | -11.3¢ to +8.5¢ | $-1.72 | no edge yet (CI spans 0) |
| `fade_move` 24h | 125 | -0.4¢ | -9.5¢ to +9.3¢ | $-0.55 | no edge yet (CI spans 0) |
| `fade_move` 30h | 100 | -3.3¢ | -13.1¢ to +7.2¢ | $-3.29 | no edge yet (CI spans 0) |
| `fav_longshot` 18h | 564 | -2.3¢ | -6.3¢ to +1.7¢ | $-12.93 | no edge yet (CI spans 0) |
| `fav_longshot` 24h | 519 | +2.7¢ | -1.2¢ to +6.5¢ | $+14.21 | no edge yet (CI spans 0) |
| `fav_longshot` 30h | 545 | -0.3¢ | -4.4¢ to +3.3¢ | $-1.58 | no edge yet (CI spans 0) |
| `follow_move` 18h | 103 | -3.0¢ | -13.9¢ to +8.2¢ | $-3.12 | no edge yet (CI spans 0) |
| `follow_move` 24h | 128 | +0.9¢ | -7.4¢ to +10.6¢ | $+1.11 | no edge yet (CI spans 0) |
| `follow_move` 30h | 97 | -2.6¢ | -12.8¢ to +7.5¢ | $-2.55 | collecting (97/100) |
| `overround` 18h | 60 | +4.5¢ | -3.0¢ to +11.4¢ | $+2.73 | collecting (60/100) |
| `overround` 24h | 40 | +2.4¢ | -8.4¢ to +12.2¢ | $+0.96 | collecting (40/100) |
| `overround` 30h | 54 | +2.5¢ | -6.9¢ to +11.0¢ | $+1.34 | collecting (54/100) |
| `rv_updown_3c` 6h | 43 | -24.1¢ | -35.1¢ to -11.4¢ | $-10.36 | collecting (43/100) |
| `rv_updown_6c` 6h | 39 | -22.2¢ | -35.3¢ to -8.4¢ | $-8.64 | collecting (39/100) |
| `sell_longshot` 6h | 240 | -2.5¢ | -5.8¢ to +0.7¢ | $-5.98 | no edge yet (CI spans 0) |
| `sell_longshot` 12h | 72 | -7.1¢ | -17.2¢ to +0.6¢ | $-5.13 | collecting (72/100) |
| `sell_longshot_div` 6h | 336 | +1.3¢ | -2.4¢ to +4.5¢ | $+4.46 | no edge yet (CI spans 0) |
| `sell_longshot_div` 24h | 412 | -0.3¢ | -4.6¢ to +3.6¢ | $-1.36 | no edge yet (CI spans 0) |
| `tails` 18h | 51 | -3.1¢ | -14.3¢ to +7.0¢ | $-1.56 | collecting (51/100) |
| `tails` 24h | 44 | +5.8¢ | -4.4¢ to +13.7¢ | $+2.55 | collecting (44/100) |
| `tails` 30h | 45 | -0.8¢ | -11.1¢ to +9.2¢ | $-0.34 | collecting (45/100) |

## Daily reports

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
- [2026-12-18](paper/reports/2026-12-18.md)
