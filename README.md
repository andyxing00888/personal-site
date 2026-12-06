# Kalshi paper trading

Forward test of Kalshi strategies: forecast-free rules on weather, econ and a diversified non-sports basket (rules in [strategies.py](paper/strategies.py)), plus the experiments below.

## Summary (as of 2026-12-06)

| Metric | Value |
|---|--:|
| 🔴 Total P&L | **$-18.00** over 2239 fills |
| 🔴 P&L / contract | -0.8¢ |
| Win rate | 73% |
| Profit factor | 0.95 |
| Max drawdown | -$40.56 |
| Sharpe (ann.) | -1.97 |
| 🔴 Today | $-2.75 (70 fills) |

Full dashboard: https://functionalleaf.github.io/kalshi-weather/

## Other experiments

| Experiment | Data | Status |
|---|--:|--:|
| Liquidity rewards (`lip.py`), 300/side on watchlist | 587 runs / ~32h | rewards $21,063.75, fills $-46,811.31 (306615 settled, 63738.3 open) → **net $-25,747.55** |
| S&P/Nasdaq cross-series arb (`consistency.py`) | 455 runs | 0 arbs after fees, best edge -1.0¢ |
| Kalshi vs Polymarket sports (`xvenue.py`) | 205 runs | 12928 team quotes, 0 buy-Kalshi arbs after fees |

## Scoreboard

| Strategy | Fills | P&L / contract | 95% CI | Total | Verdict |
|---|--:|--:|--:|--:|--:|
| `bump` 24h | 1 | +29.0¢ | — | $+0.29 | collecting (1/100) |
| `bump` 30h | 2 | +22.0¢ | — | $+0.44 | collecting (2/100) |
| `fade_move` 18h | 57 | -0.4¢ | -13.9¢ to +13.5¢ | $-0.21 | collecting (57/100) |
| `fade_move` 24h | 78 | +1.8¢ | -10.1¢ to +14.0¢ | $+1.42 | collecting (78/100) |
| `fade_move` 30h | 57 | -4.8¢ | -16.3¢ to +7.9¢ | $-2.71 | collecting (57/100) |
| `fav_longshot` 18h | 330 | -2.6¢ | -7.8¢ to +2.6¢ | $-8.53 | no edge yet (CI spans 0) |
| `fav_longshot` 24h | 324 | +2.6¢ | -2.0¢ to +7.5¢ | $+8.28 | no edge yet (CI spans 0) |
| `fav_longshot` 30h | 339 | -1.2¢ | -6.2¢ to +3.7¢ | $-4.14 | no edge yet (CI spans 0) |
| `follow_move` 18h | 60 | -5.1¢ | -20.9¢ to +11.5¢ | $-3.09 | collecting (60/100) |
| `follow_move` 24h | 79 | -1.2¢ | -12.6¢ to +11.6¢ | $-0.96 | collecting (79/100) |
| `follow_move` 30h | 54 | -0.3¢ | -13.6¢ to +12.7¢ | $-0.17 | collecting (54/100) |
| `overround` 18h | 44 | +7.0¢ | -0.5¢ to +14.0¢ | $+3.09 | collecting (44/100) |
| `overround` 24h | 23 | -3.8¢ | -23.3¢ to +10.9¢ | $-0.87 | collecting (23/100) |
| `overround` 30h | 43 | -1.1¢ | -12.9¢ to +9.1¢ | $-0.46 | collecting (43/100) |
| `rv_updown_3c` 6h | 26 | -22.7¢ | -37.5¢ to -8.2¢ | $-5.89 | collecting (26/100) |
| `rv_updown_6c` 6h | 22 | -26.4¢ | -42.4¢ to -11.6¢ | $-5.81 | collecting (22/100) |
| `sell_longshot` 6h | 158 | -3.0¢ | -6.6¢ to +0.4¢ | $-4.68 | no edge yet (CI spans 0) |
| `sell_longshot` 12h | 27 | -4.7¢ | -21.3¢ to +6.5¢ | $-1.26 | collecting (27/100) |
| `sell_longshot_div` 6h | 193 | +1.9¢ | -2.9¢ to +5.7¢ | $+3.68 | no edge yet (CI spans 0) |
| `sell_longshot_div` 24h | 241 | +1.7¢ | -3.3¢ to +6.2¢ | $+4.03 | no edge yet (CI spans 0) |
| `tails` 18h | 32 | -4.5¢ | -18.9¢ to +7.8¢ | $-1.43 | collecting (32/100) |
| `tails` 24h | 25 | +1.7¢ | -13.2¢ to +13.7¢ | $+0.43 | collecting (25/100) |
| `tails` 30h | 24 | +2.3¢ | -11.7¢ to +12.7¢ | $+0.55 | collecting (24/100) |

## Daily reports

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
- [2026-11-24](paper/reports/2026-11-24.md)
- [2026-11-23](paper/reports/2026-11-23.md)
