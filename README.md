# Kalshi paper trading

Forward test of Kalshi strategies: forecast-free rules on weather, econ and a diversified non-sports basket (rules in [strategies.py](paper/strategies.py)), plus the experiments below.

## Summary (as of 2026-12-23)

| Metric | Value |
|---|--:|
| 🔴 Total P&L | **$-31.76** over 3185 fills |
| 🔴 P&L / contract | -1.0¢ |
| Win rate | 73% |
| Profit factor | 0.93 |
| Max drawdown | -$48.65 |
| Sharpe (ann.) | -2.61 |
| 🔴 Today | $-6.61 (66 fills) |

Full dashboard: https://functionalleaf.github.io/kalshi-weather/

## Other experiments

| Experiment | Data | Status |
|---|--:|--:|
| Liquidity rewards (`lip.py`), 300/side on watchlist | 829 runs / ~34h | rewards $29,875.75, fills $-62,243.43 (388103 settled, 100137 open) → **net $-32,367.68** |
| S&P/Nasdaq cross-series arb (`consistency.py`) | 659 runs | 1 arbs after fees, best edge +1.0¢ |
| Kalshi vs Polymarket sports (`xvenue.py`) | 205 runs | 12928 team quotes, 0 buy-Kalshi arbs after fees |

## Scoreboard

| Strategy | Fills | P&L / contract | 95% CI | Total | Verdict |
|---|--:|--:|--:|--:|--:|
| `bump` 24h | 1 | +29.0¢ | — | $+0.29 | collecting (1/100) |
| `bump` 30h | 2 | +22.0¢ | — | $+0.44 | collecting (2/100) |
| `fade_move` 18h | 88 | +1.6¢ | -9.1¢ to +12.5¢ | $+1.38 | collecting (88/100) |
| `fade_move` 24h | 107 | -2.3¢ | -11.4¢ to +8.4¢ | $-2.47 | no edge yet (CI spans 0) |
| `fade_move` 30h | 79 | -4.8¢ | -15.0¢ to +5.7¢ | $-3.76 | collecting (79/100) |
| `fav_longshot` 18h | 473 | -3.9¢ | -8.1¢ to +0.6¢ | $-18.29 | no edge yet (CI spans 0) |
| `fav_longshot` 24h | 458 | +2.0¢ | -2.2¢ to +6.1¢ | $+9.24 | no edge yet (CI spans 0) |
| `fav_longshot` 30h | 464 | -0.3¢ | -4.5¢ to +3.8¢ | $-1.62 | no edge yet (CI spans 0) |
| `follow_move` 18h | 90 | -4.9¢ | -17.3¢ to +7.3¢ | $-4.43 | collecting (90/100) |
| `follow_move` 24h | 112 | +2.3¢ | -7.0¢ to +12.0¢ | $+2.52 | no edge yet (CI spans 0) |
| `follow_move` 30h | 77 | +1.1¢ | -9.0¢ to +12.7¢ | $+0.82 | collecting (77/100) |
| `overround` 18h | 52 | +6.6¢ | -1.4¢ to +13.1¢ | $+3.44 | collecting (52/100) |
| `overround` 24h | 37 | +1.4¢ | -11.8¢ to +11.4¢ | $+0.52 | collecting (37/100) |
| `overround` 30h | 50 | +1.2¢ | -9.0¢ to +10.1¢ | $+0.59 | collecting (50/100) |
| `rv_updown_3c` 6h | 37 | -25.0¢ | -37.0¢ to -13.1¢ | $-9.24 | collecting (37/100) |
| `rv_updown_6c` 6h | 33 | -23.3¢ | -36.5¢ to -9.0¢ | $-7.70 | collecting (33/100) |
| `sell_longshot` 6h | 221 | -1.3¢ | -4.7¢ to +1.6¢ | $-2.96 | no edge yet (CI spans 0) |
| `sell_longshot` 12h | 61 | -3.5¢ | -13.4¢ to +4.2¢ | $-2.16 | collecting (61/100) |
| `sell_longshot_div` 6h | 283 | +1.9¢ | -1.8¢ to +5.1¢ | $+5.44 | no edge yet (CI spans 0) |
| `sell_longshot_div` 24h | 347 | -1.3¢ | -6.3¢ to +3.5¢ | $-4.47 | no edge yet (CI spans 0) |
| `tails` 18h | 43 | -4.0¢ | -17.0¢ to +6.4¢ | $-1.74 | collecting (43/100) |
| `tails` 24h | 33 | +5.5¢ | -6.4¢ to +15.1¢ | $+1.81 | collecting (33/100) |
| `tails` 30h | 37 | +1.6¢ | -9.8¢ to +10.9¢ | $+0.59 | collecting (37/100) |

## Daily reports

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
- [2026-12-11](paper/reports/2026-12-11.md)
- [2026-12-09](paper/reports/2026-12-09.md)
