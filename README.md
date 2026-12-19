# Kalshi paper trading

Forward test of Kalshi strategies: forecast-free rules on weather, econ and a diversified non-sports basket (rules in [strategies.py](paper/strategies.py)), plus the experiments below.

## Summary (as of 2026-12-19)

| Metric | Value |
|---|--:|
| 🔴 Total P&L | **$-28.23** over 2916 fills |
| 🔴 P&L / contract | -1.0¢ |
| Win rate | 74% |
| Profit factor | 0.94 |
| Max drawdown | -$45.12 |
| Sharpe (ann.) | -2.54 |
| 🔴 Today | $-1.85 (56 fills) |

Full dashboard: https://functionalleaf.github.io/kalshi-weather/

## Other experiments

| Experiment | Data | Status |
|---|--:|--:|
| Liquidity rewards (`lip.py`), 300/side on watchlist | 752 runs / ~33h | rewards $27,345.61, fills $-57,892.03 (371675 settled, 78167.6 open) → **net $-30,546.42** |
| S&P/Nasdaq cross-series arb (`consistency.py`) | 596 runs | 1 arbs after fees, best edge +1.0¢ |
| Kalshi vs Polymarket sports (`xvenue.py`) | 205 runs | 12928 team quotes, 0 buy-Kalshi arbs after fees |

## Scoreboard

| Strategy | Fills | P&L / contract | 95% CI | Total | Verdict |
|---|--:|--:|--:|--:|--:|
| `bump` 24h | 1 | +29.0¢ | — | $+0.29 | collecting (1/100) |
| `bump` 30h | 2 | +22.0¢ | — | $+0.44 | collecting (2/100) |
| `fade_move` 18h | 75 | +3.0¢ | -9.6¢ to +15.4¢ | $+2.25 | collecting (75/100) |
| `fade_move` 24h | 96 | -1.1¢ | -11.3¢ to +8.5¢ | $-1.03 | collecting (96/100) |
| `fade_move` 30h | 70 | -6.5¢ | -17.3¢ to +3.9¢ | $-4.58 | collecting (70/100) |
| `fav_longshot` 18h | 431 | -4.2¢ | -8.9¢ to +0.9¢ | $-18.04 | no edge yet (CI spans 0) |
| `fav_longshot` 24h | 418 | +1.6¢ | -2.6¢ to +5.4¢ | $+6.80 | no edge yet (CI spans 0) |
| `fav_longshot` 30h | 429 | +0.6¢ | -3.6¢ to +4.6¢ | $+2.53 | no edge yet (CI spans 0) |
| `follow_move` 18h | 77 | -6.8¢ | -20.9¢ to +6.0¢ | $-5.21 | collecting (77/100) |
| `follow_move` 24h | 101 | +0.3¢ | -9.3¢ to +10.7¢ | $+0.35 | no edge yet (CI spans 0) |
| `follow_move` 30h | 70 | +0.7¢ | -10.3¢ to +12.0¢ | $+0.47 | collecting (70/100) |
| `overround` 18h | 48 | +8.2¢ | +0.7¢ to +15.0¢ | $+3.94 | collecting (48/100) |
| `overround` 24h | 37 | +1.4¢ | -11.8¢ to +11.4¢ | $+0.52 | collecting (37/100) |
| `overround` 30h | 48 | +0.6¢ | -10.5¢ to +9.8¢ | $+0.27 | collecting (48/100) |
| `rv_updown_3c` 6h | 35 | -28.6¢ | -40.2¢ to -16.6¢ | $-10.02 | collecting (35/100) |
| `rv_updown_6c` 6h | 31 | -27.5¢ | -40.6¢ to -13.6¢ | $-8.54 | collecting (31/100) |
| `sell_longshot` 6h | 214 | -1.7¢ | -5.0¢ to +1.4¢ | $-3.59 | no edge yet (CI spans 0) |
| `sell_longshot` 12h | 54 | -3.2¢ | -12.1¢ to +4.8¢ | $-1.71 | collecting (54/100) |
| `sell_longshot_div` 6h | 256 | +2.1¢ | -1.8¢ to +5.1¢ | $+5.49 | no edge yet (CI spans 0) |
| `sell_longshot_div` 24h | 321 | +0.8¢ | -3.5¢ to +4.8¢ | $+2.51 | no edge yet (CI spans 0) |
| `tails` 18h | 39 | -6.2¢ | -19.1¢ to +5.1¢ | $-2.40 | collecting (39/100) |
| `tails` 24h | 30 | +4.1¢ | -9.4¢ to +14.6¢ | $+1.22 | collecting (30/100) |
| `tails` 30h | 33 | -0.6¢ | -14.1¢ to +10.7¢ | $-0.19 | collecting (33/100) |

## Daily reports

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
- [2026-12-05](paper/reports/2026-12-05.md)
