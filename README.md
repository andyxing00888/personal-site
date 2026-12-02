# Kalshi paper trading

Forward test of Kalshi strategies: forecast-free rules on weather, econ and a diversified non-sports basket (rules in [strategies.py](paper/strategies.py)), plus the experiments below.

## Summary (as of 2026-12-02)

| Metric | Value |
|---|--:|
| 🔴 Total P&L | **$-14.00** over 2081 fills |
| 🔴 P&L / contract | -0.7¢ |
| Win rate | 73% |
| Profit factor | 0.96 |
| Max drawdown | -$40.56 |
| Sharpe (ann.) | -1.64 |
| 🟢 Today | $+3.56 (38 fills) |

Full dashboard: https://functionalleaf.github.io/kalshi-weather/

## Other experiments

| Experiment | Data | Status |
|---|--:|--:|
| Liquidity rewards (`lip.py`), 300/side on watchlist | 531 runs / ~33h | rewards $18,763.04, fills $-39,960.15 (268764 settled, 77321.8 open) → **net $-21,197.11** |
| S&P/Nasdaq cross-series arb (`consistency.py`) | 407 runs | 0 arbs after fees, best edge -1.0¢ |
| Kalshi vs Polymarket sports (`xvenue.py`) | 205 runs | 12928 team quotes, 0 buy-Kalshi arbs after fees |

## Scoreboard

| Strategy | Fills | P&L / contract | 95% CI | Total | Verdict |
|---|--:|--:|--:|--:|--:|
| `bump` 24h | 1 | +29.0¢ | — | $+0.29 | collecting (1/100) |
| `bump` 30h | 2 | +22.0¢ | — | $+0.44 | collecting (2/100) |
| `fade_move` 18h | 52 | -0.9¢ | -15.8¢ to +13.8¢ | $-0.47 | collecting (52/100) |
| `fade_move` 24h | 76 | +2.2¢ | -9.5¢ to +14.3¢ | $+1.66 | collecting (76/100) |
| `fade_move` 30h | 54 | -6.5¢ | -17.3¢ to +6.6¢ | $-3.50 | collecting (54/100) |
| `fav_longshot` 18h | 297 | -1.6¢ | -7.0¢ to +3.8¢ | $-4.84 | no edge yet (CI spans 0) |
| `fav_longshot` 24h | 310 | +2.8¢ | -2.3¢ to +7.9¢ | $+8.54 | no edge yet (CI spans 0) |
| `fav_longshot` 30h | 326 | -0.8¢ | -5.7¢ to +3.9¢ | $-2.53 | no edge yet (CI spans 0) |
| `follow_move` 18h | 55 | -5.1¢ | -21.9¢ to +11.4¢ | $-2.83 | collecting (55/100) |
| `follow_move` 24h | 76 | -2.2¢ | -14.1¢ to +11.0¢ | $-1.71 | collecting (76/100) |
| `follow_move` 30h | 51 | +1.2¢ | -11.4¢ to +13.7¢ | $+0.63 | collecting (51/100) |
| `overround` 18h | 40 | +5.9¢ | -2.7¢ to +13.8¢ | $+2.35 | collecting (40/100) |
| `overround` 24h | 22 | -4.3¢ | -23.9¢ to +10.6¢ | $-0.95 | collecting (22/100) |
| `overround` 30h | 41 | -1.7¢ | -13.4¢ to +9.4¢ | $-0.69 | collecting (41/100) |
| `rv_updown_3c` 6h | 24 | -21.2¢ | -37.2¢ to -4.8¢ | $-5.08 | collecting (24/100) |
| `rv_updown_6c` 6h | 20 | -25.3¢ | -43.5¢ to -8.0¢ | $-5.06 | collecting (20/100) |
| `sell_longshot` 6h | 144 | -2.1¢ | -6.1¢ to +1.7¢ | $-3.05 | no edge yet (CI spans 0) |
| `sell_longshot` 12h | 18 | -12.8¢ | -30.0¢ to +3.2¢ | $-2.31 | collecting (18/100) |
| `sell_longshot_div` 6h | 175 | +1.4¢ | -3.8¢ to +5.6¢ | $+2.39 | no edge yet (CI spans 0) |
| `sell_longshot_div` 24h | 220 | +1.1¢ | -4.2¢ to +5.8¢ | $+2.50 | no edge yet (CI spans 0) |
| `tails` 18h | 29 | -2.3¢ | -16.2¢ to +10.8¢ | $-0.66 | collecting (29/100) |
| `tails` 24h | 25 | +1.7¢ | -13.2¢ to +13.7¢ | $+0.43 | collecting (25/100) |
| `tails` 30h | 23 | +2.0¢ | -12.2¢ to +13.1¢ | $+0.45 | collecting (23/100) |

## Daily reports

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
- [2026-11-19](paper/reports/2026-11-19.md)
