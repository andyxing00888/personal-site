# Kalshi paper trading

Forward test of Kalshi strategies: forecast-free rules on weather, econ and a diversified non-sports basket (rules in [strategies.py](paper/strategies.py)), plus the experiments below.

## Summary (as of 2026-11-28)

| Metric | Value |
|---|--:|
| 🔴 Total P&L | **$-22.76** over 1872 fills |
| 🔴 P&L / contract | -1.2¢ |
| Win rate | 73% |
| Profit factor | 0.92 |
| Max drawdown | -$40.56 |
| Sharpe (ann.) | -2.91 |
| 🔴 Today | $-1.56 (75 fills) |

Full dashboard: https://functionalleaf.github.io/kalshi-weather/

## Other experiments

| Experiment | Data | Status |
|---|--:|--:|
| Liquidity rewards (`lip.py`), 300/side on watchlist | 479 runs / ~32h | rewards $16,339.29, fills $-38,109.97 (239844 settled, 66711.2 open) → **net $-21,770.67** |
| S&P/Nasdaq cross-series arb (`consistency.py`) | 362 runs | 0 arbs after fees, best edge -1.0¢ |
| Kalshi vs Polymarket sports (`xvenue.py`) | 205 runs | 12928 team quotes, 0 buy-Kalshi arbs after fees |

## Scoreboard

| Strategy | Fills | P&L / contract | 95% CI | Total | Verdict |
|---|--:|--:|--:|--:|--:|
| `bump` 24h | 1 | +29.0¢ | — | $+0.29 | collecting (1/100) |
| `bump` 30h | 2 | +22.0¢ | — | $+0.44 | collecting (2/100) |
| `fade_move` 18h | 51 | -0.1¢ | -14.2¢ to +15.4¢ | $-0.03 | collecting (51/100) |
| `fade_move` 24h | 62 | +4.2¢ | -9.1¢ to +17.7¢ | $+2.60 | collecting (62/100) |
| `fade_move` 30h | 42 | -3.2¢ | -15.9¢ to +10.7¢ | $-1.35 | collecting (42/100) |
| `fav_longshot` 18h | 277 | -2.8¢ | -8.5¢ to +2.9¢ | $-7.84 | no edge yet (CI spans 0) |
| `fav_longshot` 24h | 277 | +2.2¢ | -3.6¢ to +7.4¢ | $+6.08 | no edge yet (CI spans 0) |
| `fav_longshot` 30h | 280 | -1.4¢ | -6.6¢ to +3.7¢ | $-3.98 | no edge yet (CI spans 0) |
| `follow_move` 18h | 53 | -6.8¢ | -23.5¢ to +10.5¢ | $-3.61 | collecting (53/100) |
| `follow_move` 24h | 63 | -3.5¢ | -15.7¢ to +10.9¢ | $-2.18 | collecting (63/100) |
| `follow_move` 30h | 38 | -0.1¢ | -11.9¢ to +12.2¢ | $-0.04 | collecting (38/100) |
| `overround` 18h | 39 | +5.8¢ | -3.0¢ to +13.7¢ | $+2.25 | collecting (39/100) |
| `overround` 24h | 19 | -7.6¢ | -30.3¢ to +10.4¢ | $-1.44 | collecting (19/100) |
| `overround` 30h | 37 | -3.3¢ | -16.1¢ to +8.2¢ | $-1.22 | collecting (37/100) |
| `rv_updown_3c` 6h | 23 | -22.7¢ | -38.8¢ to -6.7¢ | $-5.21 | collecting (23/100) |
| `rv_updown_6c` 6h | 19 | -27.5¢ | -45.3¢ to -9.9¢ | $-5.22 | collecting (19/100) |
| `sell_longshot` 6h | 137 | -2.0¢ | -5.8¢ to +1.5¢ | $-2.74 | no edge yet (CI spans 0) |
| `sell_longshot` 12h | 17 | -8.6¢ | -25.5¢ to +7.7¢ | $-1.46 | collecting (17/100) |
| `sell_longshot_div` 6h | 160 | +0.7¢ | -4.3¢ to +5.2¢ | $+1.09 | no edge yet (CI spans 0) |
| `sell_longshot_div` 24h | 200 | +0.4¢ | -5.4¢ to +5.5¢ | $+0.71 | no edge yet (CI spans 0) |
| `tails` 18h | 28 | -2.6¢ | -17.0¢ to +10.5¢ | $-0.73 | collecting (28/100) |
| `tails` 24h | 25 | +1.7¢ | -13.2¢ to +13.7¢ | $+0.43 | collecting (25/100) |
| `tails` 30h | 22 | +1.8¢ | -12.3¢ to +13.2¢ | $+0.40 | collecting (22/100) |

## Daily reports

- [2026-11-28](paper/reports/2026-11-28.md)
- [2026-11-27](paper/reports/2026-11-27.md)
- [2026-11-26](paper/reports/2026-11-26.md)
- [2026-11-25](paper/reports/2026-11-25.md)
- [2026-11-24](paper/reports/2026-11-24.md)
- [2026-11-23](paper/reports/2026-11-23.md)
- [2026-11-22](paper/reports/2026-11-22.md)
- [2026-11-21](paper/reports/2026-11-21.md)
- [2026-11-20](paper/reports/2026-11-20.md)
- [2026-11-19](paper/reports/2026-11-19.md)
- [2026-11-18](paper/reports/2026-11-18.md)
- [2026-11-17](paper/reports/2026-11-17.md)
- [2026-11-16](paper/reports/2026-11-16.md)
- [2026-11-15](paper/reports/2026-11-15.md)
