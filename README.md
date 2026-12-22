# Kalshi paper trading

Forward test of Kalshi strategies: forecast-free rules on weather, econ and a diversified non-sports basket (rules in [strategies.py](paper/strategies.py)), plus the experiments below.

## Summary (as of 2026-12-22)

| Metric | Value |
|---|--:|
| 🔴 Total P&L | **$-25.15** over 3119 fills |
| 🔴 P&L / contract | -0.8¢ |
| Win rate | 73% |
| Profit factor | 0.95 |
| Max drawdown | -$47.61 |
| Sharpe (ann.) | -2.13 |
| 🟢 Today | $+5.57 (89 fills) |

Full dashboard: https://functionalleaf.github.io/kalshi-weather/

## Other experiments

| Experiment | Data | Status |
|---|--:|--:|
| Liquidity rewards (`lip.py`), 300/side on watchlist | 806 runs / ~34h | rewards $29,448.33, fills $-61,450.96 (385898 settled, 94349.4 open) → **net $-32,002.63** |
| S&P/Nasdaq cross-series arb (`consistency.py`) | 644 runs | 1 arbs after fees, best edge +1.0¢ |
| Kalshi vs Polymarket sports (`xvenue.py`) | 205 runs | 12928 team quotes, 0 buy-Kalshi arbs after fees |

## Scoreboard

| Strategy | Fills | P&L / contract | 95% CI | Total | Verdict |
|---|--:|--:|--:|--:|--:|
| `bump` 24h | 1 | +29.0¢ | — | $+0.29 | collecting (1/100) |
| `bump` 30h | 2 | +22.0¢ | — | $+0.44 | collecting (2/100) |
| `fade_move` 18h | 84 | +1.5¢ | -9.6¢ to +12.5¢ | $+1.28 | collecting (84/100) |
| `fade_move` 24h | 105 | -1.7¢ | -12.2¢ to +8.1¢ | $-1.81 | no edge yet (CI spans 0) |
| `fade_move` 30h | 78 | -5.0¢ | -16.4¢ to +5.2¢ | $-3.90 | collecting (78/100) |
| `fav_longshot` 18h | 465 | -3.6¢ | -8.0¢ to +1.4¢ | $-16.64 | no edge yet (CI spans 0) |
| `fav_longshot` 24h | 452 | +1.7¢ | -2.4¢ to +5.7¢ | $+7.85 | no edge yet (CI spans 0) |
| `fav_longshot` 30h | 455 | +0.2¢ | -3.7¢ to +4.0¢ | $+0.71 | no edge yet (CI spans 0) |
| `follow_move` 18h | 86 | -5.0¢ | -17.3¢ to +8.7¢ | $-4.29 | collecting (86/100) |
| `follow_move` 24h | 109 | +1.3¢ | -8.7¢ to +11.0¢ | $+1.39 | no edge yet (CI spans 0) |
| `follow_move` 30h | 76 | +1.3¢ | -9.8¢ to +12.4¢ | $+0.97 | collecting (76/100) |
| `overround` 18h | 51 | +6.6¢ | -1.2¢ to +13.3¢ | $+3.37 | collecting (51/100) |
| `overround` 24h | 37 | +1.4¢ | -11.8¢ to +11.4¢ | $+0.52 | collecting (37/100) |
| `overround` 30h | 49 | +1.0¢ | -9.6¢ to +10.6¢ | $+0.51 | collecting (49/100) |
| `rv_updown_3c` 6h | 37 | -25.0¢ | -37.0¢ to -13.1¢ | $-9.24 | collecting (37/100) |
| `rv_updown_6c` 6h | 33 | -23.3¢ | -36.5¢ to -9.0¢ | $-7.70 | collecting (33/100) |
| `sell_longshot` 6h | 220 | -1.4¢ | -4.8¢ to +1.7¢ | $-3.04 | no edge yet (CI spans 0) |
| `sell_longshot` 12h | 56 | -4.7¢ | -14.8¢ to +3.4¢ | $-2.61 | collecting (56/100) |
| `sell_longshot_div` 6h | 273 | +2.5¢ | -1.0¢ to +5.5¢ | $+6.77 | no edge yet (CI spans 0) |
| `sell_longshot_div` 24h | 341 | +0.0¢ | -4.1¢ to +4.1¢ | $+0.14 | no edge yet (CI spans 0) |
| `tails` 18h | 42 | -4.8¢ | -16.9¢ to +6.2¢ | $-2.03 | collecting (42/100) |
| `tails` 24h | 32 | +5.2¢ | -7.8¢ to +15.3¢ | $+1.66 | collecting (32/100) |
| `tails` 30h | 35 | +0.6¢ | -11.6¢ to +10.8¢ | $+0.21 | collecting (35/100) |

## Daily reports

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
- [2026-12-11](paper/reports/2026-12-11.md)
- [2026-12-09](paper/reports/2026-12-09.md)
- [2026-12-08](paper/reports/2026-12-08.md)
