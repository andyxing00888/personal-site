# Kalshi paper trading

Forward test of Kalshi strategies: forecast-free rules on weather, econ and a diversified non-sports basket (rules in [strategies.py](paper/strategies.py)), plus the experiments below.

## Summary (as of 2026-12-03)

| Metric | Value |
|---|--:|
| 🔴 Total P&L | **$-16.90** over 2101 fills |
| 🔴 P&L / contract | -0.8¢ |
| Win rate | 73% |
| Profit factor | 0.95 |
| Max drawdown | -$40.56 |
| Sharpe (ann.) | -1.94 |
| 🔴 Today | $-2.90 (20 fills) |

Full dashboard: https://functionalleaf.github.io/kalshi-weather/

## Other experiments

| Experiment | Data | Status |
|---|--:|--:|
| Liquidity rewards (`lip.py`), 300/side on watchlist | 537 runs / ~32h | rewards $19,467.01, fills $-45,502.28 (300082 settled, 47116.3 open) → **net $-26,035.26** |
| S&P/Nasdaq cross-series arb (`consistency.py`) | 413 runs | 0 arbs after fees, best edge -1.0¢ |
| Kalshi vs Polymarket sports (`xvenue.py`) | 205 runs | 12928 team quotes, 0 buy-Kalshi arbs after fees |

## Scoreboard

| Strategy | Fills | P&L / contract | 95% CI | Total | Verdict |
|---|--:|--:|--:|--:|--:|
| `bump` 24h | 1 | +29.0¢ | — | $+0.29 | collecting (1/100) |
| `bump` 30h | 2 | +22.0¢ | — | $+0.44 | collecting (2/100) |
| `fade_move` 18h | 53 | -1.0¢ | -16.7¢ to +13.3¢ | $-0.53 | collecting (53/100) |
| `fade_move` 24h | 76 | +2.2¢ | -9.5¢ to +14.3¢ | $+1.66 | collecting (76/100) |
| `fade_move` 30h | 54 | -6.5¢ | -17.3¢ to +6.6¢ | $-3.50 | collecting (54/100) |
| `fav_longshot` 18h | 300 | -1.8¢ | -7.3¢ to +3.8¢ | $-5.31 | no edge yet (CI spans 0) |
| `fav_longshot` 24h | 310 | +2.8¢ | -2.3¢ to +7.9¢ | $+8.54 | no edge yet (CI spans 0) |
| `fav_longshot` 30h | 328 | -1.2¢ | -6.0¢ to +3.2¢ | $-4.01 | no edge yet (CI spans 0) |
| `follow_move` 18h | 56 | -4.9¢ | -21.2¢ to +11.9¢ | $-2.76 | collecting (56/100) |
| `follow_move` 24h | 76 | -2.2¢ | -14.1¢ to +11.0¢ | $-1.71 | collecting (76/100) |
| `follow_move` 30h | 51 | +1.2¢ | -11.4¢ to +13.7¢ | $+0.63 | collecting (51/100) |
| `overround` 18h | 40 | +5.9¢ | -2.7¢ to +13.8¢ | $+2.35 | collecting (40/100) |
| `overround` 24h | 22 | -4.3¢ | -23.9¢ to +10.6¢ | $-0.95 | collecting (22/100) |
| `overround` 30h | 41 | -1.7¢ | -13.4¢ to +9.4¢ | $-0.69 | collecting (41/100) |
| `rv_updown_3c` 6h | 25 | -22.6¢ | -36.8¢ to -8.3¢ | $-5.65 | collecting (25/100) |
| `rv_updown_6c` 6h | 21 | -26.7¢ | -42.4¢ to -11.8¢ | $-5.60 | collecting (21/100) |
| `sell_longshot` 6h | 147 | -2.5¢ | -6.4¢ to +1.3¢ | $-3.67 | no edge yet (CI spans 0) |
| `sell_longshot` 12h | 20 | -10.7¢ | -27.6¢ to +4.2¢ | $-2.13 | collecting (20/100) |
| `sell_longshot_div` 6h | 180 | +1.6¢ | -3.4¢ to +6.1¢ | $+2.91 | no edge yet (CI spans 0) |
| `sell_longshot_div` 24h | 220 | +1.1¢ | -4.2¢ to +5.8¢ | $+2.50 | no edge yet (CI spans 0) |
| `tails` 18h | 30 | -2.0¢ | -16.7¢ to +10.8¢ | $-0.59 | collecting (30/100) |
| `tails` 24h | 25 | +1.7¢ | -13.2¢ to +13.7¢ | $+0.43 | collecting (25/100) |
| `tails` 30h | 23 | +2.0¢ | -12.2¢ to +13.1¢ | $+0.45 | collecting (23/100) |

## Daily reports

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
- [2026-11-22](paper/reports/2026-11-22.md)
- [2026-11-21](paper/reports/2026-11-21.md)
- [2026-11-20](paper/reports/2026-11-20.md)
