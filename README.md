# Kalshi paper trading

Forward test of Kalshi strategies: forecast-free rules on weather, econ and a diversified non-sports basket (rules in [strategies.py](paper/strategies.py)), plus the experiments below.

## Summary (as of 2026-12-25)

| Metric | Value |
|---|--:|
| 🔴 Total P&L | **$-36.91** over 3358 fills |
| 🔴 P&L / contract | -1.1¢ |
| Win rate | 73% |
| Profit factor | 0.93 |
| Max drawdown | -$53.80 |
| Sharpe (ann.) | -2.96 |
| 🔴 Today | $-0.38 (73 fills) |

Full dashboard: https://functionalleaf.github.io/kalshi-weather/

## Other experiments

| Experiment | Data | Status |
|---|--:|--:|
| Liquidity rewards (`lip.py`), 300/side on watchlist | 869 runs / ~34h | rewards $30,962.19, fills $-62,246.44 (388618 settled, 119262 open) → **net $-31,284.25** |
| S&P/Nasdaq cross-series arb (`consistency.py`) | 663 runs | 1 arbs after fees, best edge +1.0¢ |
| Kalshi vs Polymarket sports (`xvenue.py`) | 205 runs | 12928 team quotes, 0 buy-Kalshi arbs after fees |

## Scoreboard

| Strategy | Fills | P&L / contract | 95% CI | Total | Verdict |
|---|--:|--:|--:|--:|--:|
| `bump` 24h | 1 | +29.0¢ | — | $+0.29 | collecting (1/100) |
| `bump` 30h | 2 | +22.0¢ | — | $+0.44 | collecting (2/100) |
| `fade_move` 18h | 91 | +0.4¢ | -10.8¢ to +11.6¢ | $+0.38 | collecting (91/100) |
| `fade_move` 24h | 113 | -1.4¢ | -10.9¢ to +8.6¢ | $-1.63 | no edge yet (CI spans 0) |
| `fade_move` 30h | 82 | -3.8¢ | -14.0¢ to +7.2¢ | $-3.15 | collecting (82/100) |
| `fav_longshot` 18h | 497 | -3.9¢ | -8.4¢ to +0.7¢ | $-19.54 | no edge yet (CI spans 0) |
| `fav_longshot` 24h | 481 | +2.4¢ | -1.7¢ to +6.5¢ | $+11.43 | no edge yet (CI spans 0) |
| `fav_longshot` 30h | 488 | -0.7¢ | -4.8¢ to +3.3¢ | $-3.38 | no edge yet (CI spans 0) |
| `follow_move` 18h | 93 | -5.0¢ | -17.2¢ to +6.5¢ | $-4.62 | collecting (93/100) |
| `follow_move` 24h | 116 | +2.1¢ | -6.5¢ to +11.9¢ | $+2.40 | no edge yet (CI spans 0) |
| `follow_move` 30h | 80 | +0.1¢ | -10.9¢ to +11.2¢ | $+0.11 | collecting (80/100) |
| `overround` 18h | 54 | +5.1¢ | -2.2¢ to +12.3¢ | $+2.76 | collecting (54/100) |
| `overround` 24h | 37 | +1.4¢ | -11.8¢ to +11.4¢ | $+0.52 | collecting (37/100) |
| `overround` 30h | 50 | +1.2¢ | -9.0¢ to +10.1¢ | $+0.59 | collecting (50/100) |
| `rv_updown_3c` 6h | 39 | -21.9¢ | -34.5¢ to -9.6¢ | $-8.54 | collecting (39/100) |
| `rv_updown_6c` 6h | 35 | -19.8¢ | -33.7¢ to -6.0¢ | $-6.94 | collecting (35/100) |
| `sell_longshot` 6h | 229 | -2.2¢ | -5.8¢ to +1.0¢ | $-5.02 | no edge yet (CI spans 0) |
| `sell_longshot` 12h | 66 | -5.6¢ | -15.4¢ to +2.3¢ | $-3.70 | collecting (66/100) |
| `sell_longshot_div` 6h | 314 | +1.2¢ | -2.4¢ to +4.8¢ | $+3.81 | no edge yet (CI spans 0) |
| `sell_longshot_div` 24h | 368 | -1.3¢ | -6.2¢ to +3.0¢ | $-4.84 | no edge yet (CI spans 0) |
| `tails` 18h | 46 | -3.0¢ | -14.9¢ to +8.1¢ | $-1.39 | collecting (46/100) |
| `tails` 24h | 37 | +6.2¢ | -4.6¢ to +14.1¢ | $+2.28 | collecting (37/100) |
| `tails` 30h | 39 | +2.1¢ | -9.3¢ to +11.0¢ | $+0.83 | collecting (39/100) |

## Daily reports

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
- [2026-12-13](paper/reports/2026-12-13.md)
- [2026-12-12](paper/reports/2026-12-12.md)
