# Kalshi paper trading

Forward test of Kalshi strategies: forecast-free rules on weather, econ and a diversified non-sports basket (rules in [strategies.py](paper/strategies.py)), plus the experiments below.

## Summary (as of 2026-12-24)

| Metric | Value |
|---|--:|
| 🔴 Total P&L | **$-36.53** over 3285 fills |
| 🔴 P&L / contract | -1.1¢ |
| Win rate | 73% |
| Profit factor | 0.93 |
| Max drawdown | -$53.42 |
| Sharpe (ann.) | -2.95 |
| 🔴 Today | $-4.77 (100 fills) |

Full dashboard: https://functionalleaf.github.io/kalshi-weather/

## Other experiments

| Experiment | Data | Status |
|---|--:|--:|
| Liquidity rewards (`lip.py`), 300/side on watchlist | 850 runs / ~34h | rewards $30,611.29, fills $-62,234.35 (388121 settled, 112682 open) → **net $-31,623.06** |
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
| `fav_longshot` 18h | 484 | -3.9¢ | -8.3¢ to +0.3¢ | $-18.78 | no edge yet (CI spans 0) |
| `fav_longshot` 24h | 471 | +2.3¢ | -1.9¢ to +6.1¢ | $+10.64 | no edge yet (CI spans 0) |
| `fav_longshot` 30h | 478 | -0.5¢ | -4.8¢ to +3.6¢ | $-2.61 | no edge yet (CI spans 0) |
| `follow_move` 18h | 93 | -5.0¢ | -17.2¢ to +6.5¢ | $-4.62 | collecting (93/100) |
| `follow_move` 24h | 116 | +2.1¢ | -6.5¢ to +11.9¢ | $+2.40 | no edge yet (CI spans 0) |
| `follow_move` 30h | 79 | -0.3¢ | -11.7¢ to +10.4¢ | $-0.26 | collecting (79/100) |
| `overround` 18h | 52 | +6.6¢ | -1.4¢ to +13.1¢ | $+3.44 | collecting (52/100) |
| `overround` 24h | 37 | +1.4¢ | -11.8¢ to +11.4¢ | $+0.52 | collecting (37/100) |
| `overround` 30h | 50 | +1.2¢ | -9.0¢ to +10.1¢ | $+0.59 | collecting (50/100) |
| `rv_updown_3c` 6h | 38 | -23.3¢ | -35.9¢ to -11.7¢ | $-8.84 | collecting (38/100) |
| `rv_updown_6c` 6h | 34 | -21.4¢ | -35.5¢ to -7.3¢ | $-7.27 | collecting (34/100) |
| `sell_longshot` 6h | 226 | -2.0¢ | -5.4¢ to +1.1¢ | $-4.44 | no edge yet (CI spans 0) |
| `sell_longshot` 12h | 65 | -4.3¢ | -13.1¢ to +3.4¢ | $-2.77 | collecting (65/100) |
| `sell_longshot_div` 6h | 294 | +0.8¢ | -3.2¢ to +4.2¢ | $+2.30 | no edge yet (CI spans 0) |
| `sell_longshot_div` 24h | 359 | -1.3¢ | -6.3¢ to +3.2¢ | $-4.66 | no edge yet (CI spans 0) |
| `tails` 18h | 45 | -3.4¢ | -15.4¢ to +7.4¢ | $-1.51 | collecting (45/100) |
| `tails` 24h | 36 | +6.1¢ | -4.9¢ to +14.6¢ | $+2.18 | collecting (36/100) |
| `tails` 30h | 39 | +2.1¢ | -9.3¢ to +11.0¢ | $+0.83 | collecting (39/100) |

## Daily reports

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
- [2026-12-11](paper/reports/2026-12-11.md)
