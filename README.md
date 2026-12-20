# Kalshi paper trading

Forward test of Kalshi strategies: forecast-free rules on weather, econ and a diversified non-sports basket (rules in [strategies.py](paper/strategies.py)), plus the experiments below.

## Summary (as of 2026-12-20)

| Metric | Value |
|---|--:|
| 🔴 Total P&L | **$-26.12** over 2964 fills |
| 🔴 P&L / contract | -0.9¢ |
| Win rate | 74% |
| Profit factor | 0.94 |
| Max drawdown | -$45.12 |
| Sharpe (ann.) | -2.32 |
| 🟢 Today | $+2.11 (48 fills) |

Full dashboard: https://functionalleaf.github.io/kalshi-weather/

## Other experiments

| Experiment | Data | Status |
|---|--:|--:|
| Liquidity rewards (`lip.py`), 300/side on watchlist | 772 runs / ~33h | rewards $28,025.58, fills $-58,162.29 (372735 settled, 82817.8 open) → **net $-30,136.71** |
| S&P/Nasdaq cross-series arb (`consistency.py`) | 616 runs | 1 arbs after fees, best edge +1.0¢ |
| Kalshi vs Polymarket sports (`xvenue.py`) | 205 runs | 12928 team quotes, 0 buy-Kalshi arbs after fees |

## Scoreboard

| Strategy | Fills | P&L / contract | 95% CI | Total | Verdict |
|---|--:|--:|--:|--:|--:|
| `bump` 24h | 1 | +29.0¢ | — | $+0.29 | collecting (1/100) |
| `bump` 30h | 2 | +22.0¢ | — | $+0.44 | collecting (2/100) |
| `fade_move` 18h | 78 | +1.6¢ | -10.2¢ to +13.8¢ | $+1.25 | collecting (78/100) |
| `fade_move` 24h | 98 | -2.0¢ | -11.4¢ to +8.3¢ | $-1.95 | collecting (98/100) |
| `fade_move` 30h | 71 | -5.7¢ | -16.1¢ to +5.3¢ | $-4.03 | collecting (71/100) |
| `fav_longshot` 18h | 441 | -3.4¢ | -7.8¢ to +1.2¢ | $-15.11 | no edge yet (CI spans 0) |
| `fav_longshot` 24h | 427 | +1.9¢ | -2.7¢ to +6.1¢ | $+8.09 | no edge yet (CI spans 0) |
| `fav_longshot` 30h | 437 | +0.7¢ | -3.0¢ to +4.7¢ | $+3.14 | no edge yet (CI spans 0) |
| `follow_move` 18h | 80 | -5.3¢ | -18.5¢ to +7.4¢ | $-4.22 | collecting (80/100) |
| `follow_move` 24h | 103 | +1.2¢ | -8.8¢ to +11.3¢ | $+1.27 | no edge yet (CI spans 0) |
| `follow_move` 30h | 70 | +0.7¢ | -10.3¢ to +12.0¢ | $+0.47 | collecting (70/100) |
| `overround` 18h | 48 | +8.2¢ | +0.7¢ to +15.0¢ | $+3.94 | collecting (48/100) |
| `overround` 24h | 37 | +1.4¢ | -11.8¢ to +11.4¢ | $+0.52 | collecting (37/100) |
| `overround` 30h | 48 | +0.6¢ | -10.5¢ to +9.8¢ | $+0.27 | collecting (48/100) |
| `rv_updown_3c` 6h | 35 | -28.6¢ | -40.2¢ to -16.6¢ | $-10.02 | collecting (35/100) |
| `rv_updown_6c` 6h | 31 | -27.5¢ | -40.6¢ to -13.6¢ | $-8.54 | collecting (31/100) |
| `sell_longshot` 6h | 214 | -1.7¢ | -5.0¢ to +1.4¢ | $-3.59 | no edge yet (CI spans 0) |
| `sell_longshot` 12h | 54 | -3.2¢ | -12.1¢ to +4.8¢ | $-1.71 | collecting (54/100) |
| `sell_longshot_div` 6h | 258 | +2.2¢ | -1.6¢ to +5.3¢ | $+5.65 | no edge yet (CI spans 0) |
| `sell_longshot_div` 24h | 328 | -0.3¢ | -4.9¢ to +3.8¢ | $-1.02 | no edge yet (CI spans 0) |
| `tails` 18h | 40 | -5.7¢ | -18.5¢ to +5.8¢ | $-2.29 | collecting (40/100) |
| `tails` 24h | 30 | +4.1¢ | -9.4¢ to +14.6¢ | $+1.22 | collecting (30/100) |
| `tails` 30h | 33 | -0.6¢ | -14.1¢ to +10.7¢ | $-0.19 | collecting (33/100) |

## Daily reports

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
- [2026-12-06](paper/reports/2026-12-06.md)
