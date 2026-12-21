# Kalshi paper trading

Forward test of Kalshi strategies: forecast-free rules on weather, econ and a diversified non-sports basket (rules in [strategies.py](paper/strategies.py)), plus the experiments below.

## Summary (as of 2026-12-21)

| Metric | Value |
|---|--:|
| 🔴 Total P&L | **$-30.72** over 3030 fills |
| 🔴 P&L / contract | -1.0¢ |
| Win rate | 73% |
| Profit factor | 0.93 |
| Max drawdown | -$47.61 |
| Sharpe (ann.) | -2.68 |
| 🔴 Today | $-4.60 (66 fills) |

Full dashboard: https://functionalleaf.github.io/kalshi-weather/

## Other experiments

| Experiment | Data | Status |
|---|--:|--:|
| Liquidity rewards (`lip.py`), 300/side on watchlist | 788 runs / ~34h | rewards $28,759.05, fills $-58,674.97 (376221 settled, 95408 open) → **net $-29,915.92** |
| S&P/Nasdaq cross-series arb (`consistency.py`) | 632 runs | 1 arbs after fees, best edge +1.0¢ |
| Kalshi vs Polymarket sports (`xvenue.py`) | 205 runs | 12928 team quotes, 0 buy-Kalshi arbs after fees |

## Scoreboard

| Strategy | Fills | P&L / contract | 95% CI | Total | Verdict |
|---|--:|--:|--:|--:|--:|
| `bump` 24h | 1 | +29.0¢ | — | $+0.29 | collecting (1/100) |
| `bump` 30h | 2 | +22.0¢ | — | $+0.44 | collecting (2/100) |
| `fade_move` 18h | 82 | +1.2¢ | -10.4¢ to +12.5¢ | $+0.95 | collecting (82/100) |
| `fade_move` 24h | 100 | -2.1¢ | -12.0¢ to +8.9¢ | $-2.05 | no edge yet (CI spans 0) |
| `fade_move` 30h | 75 | -4.8¢ | -15.3¢ to +5.6¢ | $-3.60 | collecting (75/100) |
| `fav_longshot` 18h | 456 | -3.7¢ | -8.4¢ to +1.0¢ | $-16.97 | no edge yet (CI spans 0) |
| `fav_longshot` 24h | 439 | +1.6¢ | -2.6¢ to +6.0¢ | $+7.17 | no edge yet (CI spans 0) |
| `fav_longshot` 30h | 447 | +0.3¢ | -4.1¢ to +4.2¢ | $+1.15 | no edge yet (CI spans 0) |
| `follow_move` 18h | 84 | -4.7¢ | -17.2¢ to +8.8¢ | $-3.94 | collecting (84/100) |
| `follow_move` 24h | 104 | +1.6¢ | -8.5¢ to +11.8¢ | $+1.66 | no edge yet (CI spans 0) |
| `follow_move` 30h | 74 | -0.1¢ | -10.6¢ to +12.1¢ | $-0.08 | collecting (74/100) |
| `overround` 18h | 50 | +6.5¢ | -1.5¢ to +13.5¢ | $+3.26 | collecting (50/100) |
| `overround` 24h | 37 | +1.4¢ | -11.8¢ to +11.4¢ | $+0.52 | collecting (37/100) |
| `overround` 30h | 48 | +0.6¢ | -10.5¢ to +9.8¢ | $+0.27 | collecting (48/100) |
| `rv_updown_3c` 6h | 35 | -28.6¢ | -40.2¢ to -16.6¢ | $-10.02 | collecting (35/100) |
| `rv_updown_6c` 6h | 31 | -27.5¢ | -40.6¢ to -13.6¢ | $-8.54 | collecting (31/100) |
| `sell_longshot` 6h | 214 | -1.7¢ | -5.0¢ to +1.4¢ | $-3.59 | no edge yet (CI spans 0) |
| `sell_longshot` 12h | 54 | -3.2¢ | -12.1¢ to +4.8¢ | $-1.71 | collecting (54/100) |
| `sell_longshot_div` 6h | 264 | +2.3¢ | -1.2¢ to +5.6¢ | $+6.12 | no edge yet (CI spans 0) |
| `sell_longshot_div` 24h | 328 | -0.3¢ | -4.9¢ to +3.8¢ | $-1.02 | no edge yet (CI spans 0) |
| `tails` 18h | 41 | -5.4¢ | -19.6¢ to +6.2¢ | $-2.22 | collecting (41/100) |
| `tails` 24h | 30 | +4.1¢ | -9.4¢ to +14.6¢ | $+1.22 | collecting (30/100) |
| `tails` 30h | 34 | -0.1¢ | -12.8¢ to +10.3¢ | $-0.03 | collecting (34/100) |

## Daily reports

- [2026-12-21](paper/reports/2026-12-21.md)
- [2026-12-20](paper/reports/2026-12-20.md)
- [2026-12-19](paper/reports/2026-12-19.md)
- [2026-12-18](paper/reports/2026-12-18.md)
- [2026-12-17](paper/reports/2026-12-17.md)
- [2026-12-16](paper/reports/2026-12-16.md)
- [2026-12-15](paper/reports/2026-12-15.md)
- [2026-12-14](paper/reports/2026-12-14.md)
- [2026-12-13](paper/reports/2026-12-13.md)
- [2026-12-12](paper/reports/2026-12-12.md)
- [2026-12-11](paper/reports/2026-12-11.md)
- [2026-12-09](paper/reports/2026-12-09.md)
- [2026-12-08](paper/reports/2026-12-08.md)
- [2026-12-07](paper/reports/2026-12-07.md)
