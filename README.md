# Kalshi paper trading

Forward test of Kalshi strategies: forecast-free rules on weather, econ and a diversified non-sports basket (rules in [strategies.py](paper/strategies.py)), plus the experiments below.

## Summary (as of 2026-12-15)

| Metric | Value |
|---|--:|
| 🔴 Total P&L | **$-16.08** over 2696 fills |
| 🔴 P&L / contract | -0.6¢ |
| Win rate | 74% |
| Profit factor | 0.96 |
| Max drawdown | -$40.56 |
| Sharpe (ann.) | -1.54 |
| 🔴 Today | $-0.57 (56 fills) |

Full dashboard: https://functionalleaf.github.io/kalshi-weather/

## Other experiments

| Experiment | Data | Status |
|---|--:|--:|
| Liquidity rewards (`lip.py`), 300/side on watchlist | 684 runs / ~33h | rewards $25,249.49, fills $-57,666.24 (367007 settled, 63050.1 open) → **net $-32,416.74** |
| S&P/Nasdaq cross-series arb (`consistency.py`) | 538 runs | 1 arbs after fees, best edge +1.0¢ |
| Kalshi vs Polymarket sports (`xvenue.py`) | 205 runs | 12928 team quotes, 0 buy-Kalshi arbs after fees |

## Scoreboard

| Strategy | Fills | P&L / contract | 95% CI | Total | Verdict |
|---|--:|--:|--:|--:|--:|
| `bump` 24h | 1 | +29.0¢ | — | $+0.29 | collecting (1/100) |
| `bump` 30h | 2 | +22.0¢ | — | $+0.44 | collecting (2/100) |
| `fade_move` 18h | 70 | +0.9¢ | -10.8¢ to +14.7¢ | $+0.62 | collecting (70/100) |
| `fade_move` 24h | 90 | -1.0¢ | -12.6¢ to +9.6¢ | $-0.86 | collecting (90/100) |
| `fade_move` 30h | 69 | -7.1¢ | -16.9¢ to +3.2¢ | $-4.93 | collecting (69/100) |
| `fav_longshot` 18h | 385 | -2.8¢ | -7.7¢ to +2.0¢ | $-10.87 | no edge yet (CI spans 0) |
| `fav_longshot` 24h | 398 | +2.4¢ | -2.0¢ to +6.7¢ | $+9.43 | no edge yet (CI spans 0) |
| `fav_longshot` 30h | 400 | +0.2¢ | -3.9¢ to +4.6¢ | $+0.70 | no edge yet (CI spans 0) |
| `follow_move` 18h | 72 | -5.1¢ | -18.9¢ to +9.6¢ | $-3.65 | collecting (72/100) |
| `follow_move` 24h | 94 | +0.9¢ | -9.3¢ to +12.6¢ | $+0.80 | collecting (94/100) |
| `follow_move` 30h | 68 | +1.1¢ | -10.3¢ to +12.2¢ | $+0.76 | collecting (68/100) |
| `overround` 18h | 45 | +7.3¢ | -0.7¢ to +14.3¢ | $+3.27 | collecting (45/100) |
| `overround` 24h | 32 | +2.3¢ | -11.4¢ to +13.7¢ | $+0.74 | collecting (32/100) |
| `overround` 30h | 46 | -0.1¢ | -10.6¢ to +9.9¢ | $-0.04 | collecting (46/100) |
| `rv_updown_3c` 6h | 32 | -25.1¢ | -36.7¢ to -13.0¢ | $-8.04 | collecting (32/100) |
| `rv_updown_6c` 6h | 28 | -27.8¢ | -41.3¢ to -15.3¢ | $-7.78 | collecting (28/100) |
| `sell_longshot` 6h | 199 | -1.9¢ | -5.4¢ to +1.6¢ | $-3.79 | no edge yet (CI spans 0) |
| `sell_longshot` 12h | 42 | -2.7¢ | -13.2¢ to +5.8¢ | $-1.14 | collecting (42/100) |
| `sell_longshot_div` 6h | 227 | +1.9¢ | -2.1¢ to +5.4¢ | $+4.28 | no edge yet (CI spans 0) |
| `sell_longshot_div` 24h | 300 | +1.2¢ | -3.2¢ to +5.3¢ | $+3.72 | no edge yet (CI spans 0) |
| `tails` 18h | 36 | -4.9¢ | -19.7¢ to +6.7¢ | $-1.75 | collecting (36/100) |
| `tails` 24h | 29 | +3.8¢ | -9.7¢ to +15.2¢ | $+1.10 | collecting (29/100) |
| `tails` 30h | 31 | +2.0¢ | -9.8¢ to +12.2¢ | $+0.62 | collecting (31/100) |

## Daily reports

- [2026-12-15](paper/reports/2026-12-15.md)
- [2026-12-14](paper/reports/2026-12-14.md)
- [2026-12-13](paper/reports/2026-12-13.md)
- [2026-12-12](paper/reports/2026-12-12.md)
- [2026-12-11](paper/reports/2026-12-11.md)
- [2026-12-09](paper/reports/2026-12-09.md)
- [2026-12-08](paper/reports/2026-12-08.md)
- [2026-12-07](paper/reports/2026-12-07.md)
- [2026-12-06](paper/reports/2026-12-06.md)
- [2026-12-05](paper/reports/2026-12-05.md)
- [2026-12-04](paper/reports/2026-12-04.md)
- [2026-12-03](paper/reports/2026-12-03.md)
- [2026-12-02](paper/reports/2026-12-02.md)
- [2026-12-01](paper/reports/2026-12-01.md)
