# Kalshi paper trading

Forward test of Kalshi strategies: forecast-free rules on weather, econ and a diversified non-sports basket (rules in [strategies.py](paper/strategies.py)), plus the experiments below.

## Summary (as of 2026-12-12)

| Metric | Value |
|---|--:|
| 🔴 Total P&L | **$-15.48** over 2585 fills |
| 🔴 P&L / contract | -0.6¢ |
| Win rate | 74% |
| Profit factor | 0.96 |
| Max drawdown | -$40.56 |
| Sharpe (ann.) | -1.54 |
| 🟢 Today | $+2.78 (35 fills) |

Full dashboard: https://functionalleaf.github.io/kalshi-weather/

## Other experiments

| Experiment | Data | Status |
|---|--:|--:|
| Liquidity rewards (`lip.py`), 300/side on watchlist | 654 runs / ~32h | rewards $23,597.51, fills $-56,269.62 (355007 settled, 55746 open) → **net $-32,672.10** |
| S&P/Nasdaq cross-series arb (`consistency.py`) | 508 runs | 0 arbs after fees, best edge -0.0¢ |
| Kalshi vs Polymarket sports (`xvenue.py`) | 205 runs | 12928 team quotes, 0 buy-Kalshi arbs after fees |

## Scoreboard

| Strategy | Fills | P&L / contract | 95% CI | Total | Verdict |
|---|--:|--:|--:|--:|--:|
| `bump` 24h | 1 | +29.0¢ | — | $+0.29 | collecting (1/100) |
| `bump` 30h | 2 | +22.0¢ | — | $+0.44 | collecting (2/100) |
| `fade_move` 18h | 69 | +0.3¢ | -11.8¢ to +14.1¢ | $+0.21 | collecting (69/100) |
| `fade_move` 24h | 88 | -0.2¢ | -10.3¢ to +10.6¢ | $-0.18 | collecting (88/100) |
| `fade_move` 30h | 63 | -7.3¢ | -18.5¢ to +4.0¢ | $-4.62 | collecting (63/100) |
| `fav_longshot` 18h | 372 | -2.7¢ | -7.5¢ to +2.3¢ | $-9.94 | no edge yet (CI spans 0) |
| `fav_longshot` 24h | 380 | +2.2¢ | -2.2¢ to +6.6¢ | $+8.23 | no edge yet (CI spans 0) |
| `fav_longshot` 30h | 379 | -0.1¢ | -4.7¢ to +4.1¢ | $-0.33 | no edge yet (CI spans 0) |
| `follow_move` 18h | 71 | -4.6¢ | -18.2¢ to +9.9¢ | $-3.25 | collecting (71/100) |
| `follow_move` 24h | 92 | +0.1¢ | -11.0¢ to +11.6¢ | $+0.13 | collecting (92/100) |
| `follow_move` 30h | 64 | +2.2¢ | -8.7¢ to +14.3¢ | $+1.43 | collecting (64/100) |
| `overround` 18h | 45 | +7.3¢ | -0.7¢ to +14.3¢ | $+3.27 | collecting (45/100) |
| `overround` 24h | 32 | +2.3¢ | -11.4¢ to +13.7¢ | $+0.74 | collecting (32/100) |
| `overround` 30h | 46 | -0.1¢ | -10.6¢ to +9.9¢ | $-0.04 | collecting (46/100) |
| `rv_updown_3c` 6h | 30 | -22.6¢ | -35.7¢ to -9.9¢ | $-6.79 | collecting (30/100) |
| `rv_updown_6c` 6h | 26 | -25.3¢ | -38.6¢ to -12.6¢ | $-6.59 | collecting (26/100) |
| `sell_longshot` 6h | 187 | -2.2¢ | -5.8¢ to +1.3¢ | $-4.07 | no edge yet (CI spans 0) |
| `sell_longshot` 12h | 40 | -3.2¢ | -13.7¢ to +6.2¢ | $-1.29 | collecting (40/100) |
| `sell_longshot_div` 6h | 215 | +2.1¢ | -2.3¢ to +5.6¢ | $+4.45 | no edge yet (CI spans 0) |
| `sell_longshot_div` 24h | 289 | +0.9¢ | -3.6¢ to +5.0¢ | $+2.71 | no edge yet (CI spans 0) |
| `tails` 18h | 36 | -4.9¢ | -19.7¢ to +6.7¢ | $-1.75 | collecting (36/100) |
| `tails` 24h | 29 | +3.8¢ | -9.7¢ to +15.2¢ | $+1.10 | collecting (29/100) |
| `tails` 30h | 29 | +1.3¢ | -11.3¢ to +11.4¢ | $+0.37 | collecting (29/100) |

## Daily reports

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
- [2026-11-30](paper/reports/2026-11-30.md)
- [2026-11-29](paper/reports/2026-11-29.md)
- [2026-11-28](paper/reports/2026-11-28.md)
