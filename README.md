# Kalshi paper trading

Forward test of Kalshi strategies: forecast-free rules on weather, econ and a diversified non-sports basket (rules in [strategies.py](paper/strategies.py)), plus the experiments below.

## Summary (as of 2026-12-08)

| Metric | Value |
|---|--:|
| 🔴 Total P&L | **$-16.66** over 2391 fills |
| 🔴 P&L / contract | -0.7¢ |
| Win rate | 73% |
| Profit factor | 0.95 |
| Max drawdown | -$40.56 |
| Sharpe (ann.) | -1.73 |
| 🔴 Today | $-3.76 (84 fills) |

Full dashboard: https://functionalleaf.github.io/kalshi-weather/

## Other experiments

| Experiment | Data | Status |
|---|--:|--:|
| Liquidity rewards (`lip.py`), 300/side on watchlist | 614 runs / ~32h | rewards $22,004.98, fills $-54,213.86 (346654 settled, 40477.2 open) → **net $-32,208.89** |
| S&P/Nasdaq cross-series arb (`consistency.py`) | 482 runs | 0 arbs after fees, best edge -1.0¢ |
| Kalshi vs Polymarket sports (`xvenue.py`) | 205 runs | 12928 team quotes, 0 buy-Kalshi arbs after fees |

## Scoreboard

| Strategy | Fills | P&L / contract | 95% CI | Total | Verdict |
|---|--:|--:|--:|--:|--:|
| `bump` 24h | 1 | +29.0¢ | — | $+0.29 | collecting (1/100) |
| `bump` 30h | 2 | +22.0¢ | — | $+0.44 | collecting (2/100) |
| `fade_move` 18h | 66 | -2.1¢ | -14.9¢ to +10.6¢ | $-1.41 | collecting (66/100) |
| `fade_move` 24h | 81 | +1.7¢ | -10.4¢ to +13.3¢ | $+1.34 | collecting (81/100) |
| `fade_move` 30h | 60 | -5.1¢ | -15.2¢ to +7.9¢ | $-3.03 | collecting (60/100) |
| `fav_longshot` 18h | 348 | -2.2¢ | -7.1¢ to +3.0¢ | $-7.58 | no edge yet (CI spans 0) |
| `fav_longshot` 24h | 344 | +2.0¢ | -2.6¢ to +6.8¢ | $+6.71 | no edge yet (CI spans 0) |
| `fav_longshot` 30h | 360 | -0.7¢ | -5.4¢ to +3.9¢ | $-2.53 | no edge yet (CI spans 0) |
| `follow_move` 18h | 68 | -2.4¢ | -17.0¢ to +11.2¢ | $-1.63 | collecting (68/100) |
| `follow_move` 24h | 82 | -2.6¢ | -13.3¢ to +9.5¢ | $-2.15 | collecting (82/100) |
| `follow_move` 30h | 61 | -0.2¢ | -11.8¢ to +11.1¢ | $-0.13 | collecting (61/100) |
| `overround` 18h | 45 | +7.3¢ | -0.7¢ to +14.3¢ | $+3.27 | collecting (45/100) |
| `overround` 24h | 24 | -3.4¢ | -20.0¢ to +10.8¢ | $-0.81 | collecting (24/100) |
| `overround` 30h | 46 | -0.1¢ | -10.6¢ to +9.9¢ | $-0.04 | collecting (46/100) |
| `rv_updown_3c` 6h | 28 | -22.9¢ | -35.9¢ to -10.2¢ | $-6.40 | collecting (28/100) |
| `rv_updown_6c` 6h | 24 | -26.1¢ | -40.0¢ to -11.8¢ | $-6.26 | collecting (24/100) |
| `sell_longshot` 6h | 167 | -3.4¢ | -6.9¢ to -0.1¢ | $-5.75 | losing (CI below 0) |
| `sell_longshot` 12h | 27 | -4.7¢ | -21.3¢ to +6.5¢ | $-1.26 | collecting (27/100) |
| `sell_longshot_div` 6h | 209 | +2.4¢ | -1.6¢ to +6.1¢ | $+4.94 | no edge yet (CI spans 0) |
| `sell_longshot_div` 24h | 259 | +1.7¢ | -3.4¢ to +5.7¢ | $+4.44 | no edge yet (CI spans 0) |
| `tails` 18h | 35 | -2.6¢ | -15.9¢ to +9.4¢ | $-0.91 | collecting (35/100) |
| `tails` 24h | 27 | +2.9¢ | -11.4¢ to +14.2¢ | $+0.79 | collecting (27/100) |
| `tails` 30h | 27 | +3.7¢ | -8.5¢ to +13.8¢ | $+1.01 | collecting (27/100) |

## Daily reports

- [2026-12-08](paper/reports/2026-12-08.md)
- [2026-12-07](paper/reports/2026-12-07.md)
- [2026-12-06](paper/reports/2026-12-06.md)
- [2026-12-05](paper/reports/2026-12-05.md)
- [2026-12-04](paper/reports/2026-12-04.md)
- [2026-12-03](paper/reports/2026-12-03.md)
- [2026-12-02](paper/reports/2026-12-02.md)
- [2026-12-01](paper/reports/2026-12-01.md)
- [2026-11-30](paper/reports/2026-11-30.md)
- [2026-11-29](paper/reports/2026-11-29.md)
- [2026-11-28](paper/reports/2026-11-28.md)
- [2026-11-27](paper/reports/2026-11-27.md)
- [2026-11-26](paper/reports/2026-11-26.md)
- [2026-11-25](paper/reports/2026-11-25.md)
