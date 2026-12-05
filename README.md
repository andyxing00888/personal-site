# Kalshi paper trading

Forward test of Kalshi strategies: forecast-free rules on weather, econ and a diversified non-sports basket (rules in [strategies.py](paper/strategies.py)), plus the experiments below.

## Summary (as of 2026-12-05)

| Metric | Value |
|---|--:|
| 🔴 Total P&L | **$-15.25** over 2169 fills |
| 🔴 P&L / contract | -0.7¢ |
| Win rate | 73% |
| Profit factor | 0.95 |
| Max drawdown | -$40.56 |
| Sharpe (ann.) | -1.70 |
| 🟢 Today | $+1.10 (62 fills) |

Full dashboard: https://functionalleaf.github.io/kalshi-weather/

## Other experiments

| Experiment | Data | Status |
|---|--:|--:|
| Liquidity rewards (`lip.py`), 300/side on watchlist | 568 runs / ~33h | rewards $20,680.35, fills $-46,489.27 (304230 settled, 60188.8 open) → **net $-25,808.92** |
| S&P/Nasdaq cross-series arb (`consistency.py`) | 436 runs | 0 arbs after fees, best edge -1.0¢ |
| Kalshi vs Polymarket sports (`xvenue.py`) | 205 runs | 12928 team quotes, 0 buy-Kalshi arbs after fees |

## Scoreboard

| Strategy | Fills | P&L / contract | 95% CI | Total | Verdict |
|---|--:|--:|--:|--:|--:|
| `bump` 24h | 1 | +29.0¢ | — | $+0.29 | collecting (1/100) |
| `bump` 30h | 2 | +22.0¢ | — | $+0.44 | collecting (2/100) |
| `fade_move` 18h | 57 | -0.4¢ | -13.9¢ to +13.5¢ | $-0.21 | collecting (57/100) |
| `fade_move` 24h | 76 | +2.2¢ | -9.5¢ to +14.3¢ | $+1.66 | collecting (76/100) |
| `fade_move` 30h | 54 | -6.5¢ | -17.3¢ to +6.6¢ | $-3.50 | collecting (54/100) |
| `fav_longshot` 18h | 316 | -1.8¢ | -7.2¢ to +3.6¢ | $-5.77 | no edge yet (CI spans 0) |
| `fav_longshot` 24h | 313 | +3.0¢ | -2.0¢ to +7.9¢ | $+9.26 | no edge yet (CI spans 0) |
| `fav_longshot` 30h | 328 | -1.2¢ | -6.0¢ to +3.2¢ | $-4.01 | no edge yet (CI spans 0) |
| `follow_move` 18h | 60 | -5.1¢ | -20.9¢ to +11.5¢ | $-3.09 | collecting (60/100) |
| `follow_move` 24h | 76 | -2.2¢ | -14.1¢ to +11.0¢ | $-1.71 | collecting (76/100) |
| `follow_move` 30h | 51 | +1.2¢ | -11.4¢ to +13.7¢ | $+0.63 | collecting (51/100) |
| `overround` 18h | 44 | +7.0¢ | -0.5¢ to +14.0¢ | $+3.09 | collecting (44/100) |
| `overround` 24h | 22 | -4.3¢ | -23.9¢ to +10.6¢ | $-0.95 | collecting (22/100) |
| `overround` 30h | 41 | -1.7¢ | -13.4¢ to +9.4¢ | $-0.69 | collecting (41/100) |
| `rv_updown_3c` 6h | 26 | -22.7¢ | -37.5¢ to -8.2¢ | $-5.89 | collecting (26/100) |
| `rv_updown_6c` 6h | 22 | -26.4¢ | -42.4¢ to -11.6¢ | $-5.81 | collecting (22/100) |
| `sell_longshot` 6h | 157 | -3.0¢ | -6.8¢ to +0.3¢ | $-4.72 | no edge yet (CI spans 0) |
| `sell_longshot` 12h | 27 | -4.7¢ | -21.3¢ to +6.5¢ | $-1.26 | collecting (27/100) |
| `sell_longshot_div` 6h | 183 | +1.7¢ | -3.4¢ to +5.5¢ | $+3.06 | no edge yet (CI spans 0) |
| `sell_longshot_div` 24h | 235 | +1.5¢ | -3.8¢ to +5.9¢ | $+3.64 | no edge yet (CI spans 0) |
| `tails` 18h | 30 | -2.0¢ | -16.7¢ to +10.8¢ | $-0.59 | collecting (30/100) |
| `tails` 24h | 25 | +1.7¢ | -13.2¢ to +13.7¢ | $+0.43 | collecting (25/100) |
| `tails` 30h | 23 | +2.0¢ | -12.2¢ to +13.1¢ | $+0.45 | collecting (23/100) |

## Daily reports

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
- [2026-11-22](paper/reports/2026-11-22.md)
