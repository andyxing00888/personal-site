# Kalshi paper trading

Forward test of Kalshi strategies: forecast-free rules on weather, econ and a diversified non-sports basket (rules in [strategies.py](paper/strategies.py)), plus the experiments below.

## Summary (as of 2026-12-09)

| Metric | Value |
|---|--:|
| 🔴 Total P&L | **$-17.84** over 2417 fills |
| 🔴 P&L / contract | -0.7¢ |
| Win rate | 73% |
| Profit factor | 0.95 |
| Max drawdown | -$40.56 |
| Sharpe (ann.) | -1.83 |
| 🔴 Today | $-1.18 (26 fills) |

Full dashboard: https://functionalleaf.github.io/kalshi-weather/

## Other experiments

| Experiment | Data | Status |
|---|--:|--:|
| Liquidity rewards (`lip.py`), 300/side on watchlist | 627 runs / ~32h | rewards $22,420.36, fills $-55,582.77 (351179 settled, 40403.1 open) → **net $-33,162.40** |
| S&P/Nasdaq cross-series arb (`consistency.py`) | 492 runs | 0 arbs after fees, best edge -0.0¢ |
| Kalshi vs Polymarket sports (`xvenue.py`) | 205 runs | 12928 team quotes, 0 buy-Kalshi arbs after fees |

## Scoreboard

| Strategy | Fills | P&L / contract | 95% CI | Total | Verdict |
|---|--:|--:|--:|--:|--:|
| `bump` 24h | 1 | +29.0¢ | — | $+0.29 | collecting (1/100) |
| `bump` 30h | 2 | +22.0¢ | — | $+0.44 | collecting (2/100) |
| `fade_move` 18h | 66 | -2.1¢ | -14.9¢ to +10.6¢ | $-1.41 | collecting (66/100) |
| `fade_move` 24h | 82 | +1.4¢ | -9.8¢ to +14.0¢ | $+1.16 | collecting (82/100) |
| `fade_move` 30h | 60 | -5.1¢ | -15.2¢ to +7.9¢ | $-3.03 | collecting (60/100) |
| `fav_longshot` 18h | 348 | -2.2¢ | -7.1¢ to +3.0¢ | $-7.58 | no edge yet (CI spans 0) |
| `fav_longshot` 24h | 361 | +1.2¢ | -3.8¢ to +5.7¢ | $+4.51 | no edge yet (CI spans 0) |
| `fav_longshot` 30h | 360 | -0.7¢ | -5.4¢ to +3.9¢ | $-2.53 | no edge yet (CI spans 0) |
| `follow_move` 18h | 68 | -2.4¢ | -17.0¢ to +11.2¢ | $-1.63 | collecting (68/100) |
| `follow_move` 24h | 83 | -2.3¢ | -14.4¢ to +10.2¢ | $-1.95 | collecting (83/100) |
| `follow_move` 30h | 61 | -0.2¢ | -11.8¢ to +11.1¢ | $-0.13 | collecting (61/100) |
| `overround` 18h | 45 | +7.3¢ | -0.7¢ to +14.3¢ | $+3.27 | collecting (45/100) |
| `overround` 24h | 26 | -1.7¢ | -18.0¢ to +12.0¢ | $-0.43 | collecting (26/100) |
| `overround` 30h | 46 | -0.1¢ | -10.6¢ to +9.9¢ | $-0.04 | collecting (46/100) |
| `rv_updown_3c` 6h | 28 | -22.9¢ | -35.9¢ to -10.2¢ | $-6.40 | collecting (28/100) |
| `rv_updown_6c` 6h | 24 | -26.1¢ | -40.0¢ to -11.8¢ | $-6.26 | collecting (24/100) |
| `sell_longshot` 6h | 168 | -3.4¢ | -6.8¢ to +0.0¢ | $-5.67 | no edge yet (CI spans 0) |
| `sell_longshot` 12h | 30 | -3.1¢ | -17.1¢ to +7.7¢ | $-0.92 | collecting (30/100) |
| `sell_longshot_div` 6h | 209 | +2.4¢ | -1.6¢ to +6.1¢ | $+4.94 | no edge yet (CI spans 0) |
| `sell_longshot_div` 24h | 259 | +1.7¢ | -3.4¢ to +5.7¢ | $+4.44 | no edge yet (CI spans 0) |
| `tails` 18h | 35 | -2.6¢ | -15.9¢ to +9.4¢ | $-0.91 | collecting (35/100) |
| `tails` 24h | 28 | +3.5¢ | -10.9¢ to +15.0¢ | $+0.99 | collecting (28/100) |
| `tails` 30h | 27 | +3.7¢ | -8.5¢ to +13.8¢ | $+1.01 | collecting (27/100) |

## Daily reports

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
- [2026-11-27](paper/reports/2026-11-27.md)
- [2026-11-26](paper/reports/2026-11-26.md)
