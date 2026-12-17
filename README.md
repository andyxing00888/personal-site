# Kalshi paper trading

Forward test of Kalshi strategies: forecast-free rules on weather, econ and a diversified non-sports basket (rules in [strategies.py](paper/strategies.py)), plus the experiments below.

## Summary (as of 2026-12-17)

| Metric | Value |
|---|--:|
| 🔴 Total P&L | **$-23.80** over 2766 fills |
| 🔴 P&L / contract | -0.9¢ |
| Win rate | 74% |
| Profit factor | 0.94 |
| Max drawdown | -$40.69 |
| Sharpe (ann.) | -2.19 |
| 🔴 Today | $-6.23 (34 fills) |

Full dashboard: https://functionalleaf.github.io/kalshi-weather/

## Other experiments

| Experiment | Data | Status |
|---|--:|--:|
| Liquidity rewards (`lip.py`), 300/side on watchlist | 717 runs / ~33h | rewards $26,058.91, fills $-57,253.46 (370354 settled, 72845.4 open) → **net $-31,194.55** |
| S&P/Nasdaq cross-series arb (`consistency.py`) | 564 runs | 1 arbs after fees, best edge +1.0¢ |
| Kalshi vs Polymarket sports (`xvenue.py`) | 205 runs | 12928 team quotes, 0 buy-Kalshi arbs after fees |

## Scoreboard

| Strategy | Fills | P&L / contract | 95% CI | Total | Verdict |
|---|--:|--:|--:|--:|--:|
| `bump` 24h | 1 | +29.0¢ | — | $+0.29 | collecting (1/100) |
| `bump` 30h | 2 | +22.0¢ | — | $+0.44 | collecting (2/100) |
| `fade_move` 18h | 70 | +0.9¢ | -10.8¢ to +14.7¢ | $+0.62 | collecting (70/100) |
| `fade_move` 24h | 93 | -1.1¢ | -11.7¢ to +10.3¢ | $-1.05 | collecting (93/100) |
| `fade_move` 30h | 69 | -7.1¢ | -16.9¢ to +3.2¢ | $-4.93 | collecting (69/100) |
| `fav_longshot` 18h | 401 | -3.7¢ | -8.5¢ to +1.4¢ | $-14.86 | no edge yet (CI spans 0) |
| `fav_longshot` 24h | 410 | +1.9¢ | -2.5¢ to +6.2¢ | $+7.67 | no edge yet (CI spans 0) |
| `fav_longshot` 30h | 400 | +0.2¢ | -3.9¢ to +4.6¢ | $+0.70 | no edge yet (CI spans 0) |
| `follow_move` 18h | 72 | -5.1¢ | -18.9¢ to +9.6¢ | $-3.65 | collecting (72/100) |
| `follow_move` 24h | 97 | +1.0¢ | -8.2¢ to +10.5¢ | $+0.93 | collecting (97/100) |
| `follow_move` 30h | 68 | +1.1¢ | -10.3¢ to +12.2¢ | $+0.76 | collecting (68/100) |
| `overround` 18h | 45 | +7.3¢ | -0.7¢ to +14.3¢ | $+3.27 | collecting (45/100) |
| `overround` 24h | 35 | +0.5¢ | -12.5¢ to +11.7¢ | $+0.17 | collecting (35/100) |
| `overround` 30h | 46 | -0.1¢ | -10.6¢ to +9.9¢ | $-0.04 | collecting (46/100) |
| `rv_updown_3c` 6h | 34 | -27.9¢ | -40.2¢ to -15.6¢ | $-9.48 | collecting (34/100) |
| `rv_updown_6c` 6h | 30 | -30.5¢ | -41.7¢ to -18.4¢ | $-9.16 | collecting (30/100) |
| `sell_longshot` 6h | 207 | -1.5¢ | -4.5¢ to +1.7¢ | $-3.17 | no edge yet (CI spans 0) |
| `sell_longshot` 12h | 45 | -3.8¢ | -13.5¢ to +4.5¢ | $-1.69 | collecting (45/100) |
| `sell_longshot_div` 6h | 240 | +2.2¢ | -1.6¢ to +5.5¢ | $+5.34 | no edge yet (CI spans 0) |
| `sell_longshot_div` 24h | 305 | +1.3¢ | -3.0¢ to +4.9¢ | $+4.07 | no edge yet (CI spans 0) |
| `tails` 18h | 36 | -4.9¢ | -19.7¢ to +6.7¢ | $-1.75 | collecting (36/100) |
| `tails` 24h | 29 | +3.8¢ | -9.7¢ to +15.2¢ | $+1.10 | collecting (29/100) |
| `tails` 30h | 31 | +2.0¢ | -9.8¢ to +12.2¢ | $+0.62 | collecting (31/100) |

## Daily reports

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
- [2026-12-06](paper/reports/2026-12-06.md)
- [2026-12-05](paper/reports/2026-12-05.md)
- [2026-12-04](paper/reports/2026-12-04.md)
- [2026-12-03](paper/reports/2026-12-03.md)
