# Kalshi paper trading

Forward test of Kalshi strategies: forecast-free rules on weather, econ and a diversified non-sports basket (rules in [strategies.py](paper/strategies.py)), plus the experiments below.

## Summary (as of 2026-12-18)

| Metric | Value |
|---|--:|
| 🔴 Total P&L | **$-26.38** over 2860 fills |
| 🔴 P&L / contract | -0.9¢ |
| Win rate | 74% |
| Profit factor | 0.94 |
| Max drawdown | -$43.27 |
| Sharpe (ann.) | -2.40 |
| 🔴 Today | $-2.58 (94 fills) |

Full dashboard: https://functionalleaf.github.io/kalshi-weather/

## Other experiments

| Experiment | Data | Status |
|---|--:|--:|
| Liquidity rewards (`lip.py`), 300/side on watchlist | 734 runs / ~33h | rewards $26,691.75, fills $-57,875.39 (371539 settled, 73468.1 open) → **net $-31,183.64** |
| S&P/Nasdaq cross-series arb (`consistency.py`) | 581 runs | 1 arbs after fees, best edge +1.0¢ |
| Kalshi vs Polymarket sports (`xvenue.py`) | 205 runs | 12928 team quotes, 0 buy-Kalshi arbs after fees |

## Scoreboard

| Strategy | Fills | P&L / contract | 95% CI | Total | Verdict |
|---|--:|--:|--:|--:|--:|
| `bump` 24h | 1 | +29.0¢ | — | $+0.29 | collecting (1/100) |
| `bump` 30h | 2 | +22.0¢ | — | $+0.44 | collecting (2/100) |
| `fade_move` 18h | 73 | +2.1¢ | -10.2¢ to +14.8¢ | $+1.55 | collecting (73/100) |
| `fade_move` 24h | 96 | -1.1¢ | -11.3¢ to +8.5¢ | $-1.03 | collecting (96/100) |
| `fade_move` 30h | 69 | -7.1¢ | -16.9¢ to +3.2¢ | $-4.93 | collecting (69/100) |
| `fav_longshot` 18h | 416 | -3.9¢ | -8.3¢ to +0.9¢ | $-16.08 | no edge yet (CI spans 0) |
| `fav_longshot` 24h | 418 | +1.6¢ | -2.6¢ to +5.4¢ | $+6.80 | no edge yet (CI spans 0) |
| `fav_longshot` 30h | 414 | +0.6¢ | -3.9¢ to +4.5¢ | $+2.35 | no edge yet (CI spans 0) |
| `follow_move` 18h | 75 | -6.0¢ | -21.0¢ to +8.4¢ | $-4.50 | collecting (75/100) |
| `follow_move` 24h | 101 | +0.3¢ | -9.3¢ to +10.7¢ | $+0.35 | no edge yet (CI spans 0) |
| `follow_move` 30h | 68 | +1.1¢ | -10.3¢ to +12.2¢ | $+0.76 | collecting (68/100) |
| `overround` 18h | 46 | +7.6¢ | +0.0¢ to +14.5¢ | $+3.49 | collecting (46/100) |
| `overround` 24h | 37 | +1.4¢ | -11.8¢ to +11.4¢ | $+0.52 | collecting (37/100) |
| `overround` 30h | 48 | +0.6¢ | -10.5¢ to +9.8¢ | $+0.27 | collecting (48/100) |
| `rv_updown_3c` 6h | 34 | -27.9¢ | -40.2¢ to -15.6¢ | $-9.48 | collecting (34/100) |
| `rv_updown_6c` 6h | 30 | -30.5¢ | -41.7¢ to -18.4¢ | $-9.16 | collecting (30/100) |
| `sell_longshot` 6h | 211 | -1.8¢ | -5.1¢ to +1.3¢ | $-3.86 | no edge yet (CI spans 0) |
| `sell_longshot` 12h | 48 | -4.8¢ | -15.1¢ to +4.7¢ | $-2.30 | collecting (48/100) |
| `sell_longshot_div` 6h | 253 | +2.1¢ | -1.8¢ to +5.3¢ | $+5.26 | no edge yet (CI spans 0) |
| `sell_longshot_div` 24h | 320 | +0.8¢ | -3.6¢ to +4.4¢ | $+2.41 | no edge yet (CI spans 0) |
| `tails` 18h | 38 | -3.9¢ | -17.5¢ to +7.3¢ | $-1.48 | collecting (38/100) |
| `tails` 24h | 30 | +4.1¢ | -9.4¢ to +14.6¢ | $+1.22 | collecting (30/100) |
| `tails` 30h | 32 | +2.3¢ | -9.1¢ to +11.9¢ | $+0.73 | collecting (32/100) |

## Daily reports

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
- [2026-12-05](paper/reports/2026-12-05.md)
- [2026-12-04](paper/reports/2026-12-04.md)
