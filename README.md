# Kalshi paper trading

Forward test of Kalshi strategies: forecast-free rules on weather, econ and a diversified non-sports basket (rules in [strategies.py](paper/strategies.py)), plus the experiments below.

## Summary (as of 2026-12-07)

| Metric | Value |
|---|--:|
| 🔴 Total P&L | **$-12.90** over 2307 fills |
| 🔴 P&L / contract | -0.6¢ |
| Win rate | 74% |
| Profit factor | 0.96 |
| Max drawdown | -$40.56 |
| Sharpe (ann.) | -1.37 |
| 🟢 Today | $+5.10 (68 fills) |

Full dashboard: https://functionalleaf.github.io/kalshi-weather/

## Other experiments

| Experiment | Data | Status |
|---|--:|--:|
| Liquidity rewards (`lip.py`), 300/side on watchlist | 604 runs / ~32h | rewards $21,551.01, fills $-49,906.31 (321310 settled, 51855.8 open) → **net $-28,355.31** |
| S&P/Nasdaq cross-series arb (`consistency.py`) | 472 runs | 0 arbs after fees, best edge -1.0¢ |
| Kalshi vs Polymarket sports (`xvenue.py`) | 205 runs | 12928 team quotes, 0 buy-Kalshi arbs after fees |

## Scoreboard

| Strategy | Fills | P&L / contract | 95% CI | Total | Verdict |
|---|--:|--:|--:|--:|--:|
| `bump` 24h | 1 | +29.0¢ | — | $+0.29 | collecting (1/100) |
| `bump` 30h | 2 | +22.0¢ | — | $+0.44 | collecting (2/100) |
| `fade_move` 18h | 60 | -0.3¢ | -14.3¢ to +12.8¢ | $-0.18 | collecting (60/100) |
| `fade_move` 24h | 81 | +1.7¢ | -10.4¢ to +13.3¢ | $+1.34 | collecting (81/100) |
| `fade_move` 30h | 58 | -5.4¢ | -16.4¢ to +6.9¢ | $-3.15 | collecting (58/100) |
| `fav_longshot` 18h | 343 | -2.3¢ | -7.5¢ to +2.7¢ | $-8.06 | no edge yet (CI spans 0) |
| `fav_longshot` 24h | 333 | +2.9¢ | -2.2¢ to +7.6¢ | $+9.60 | no edge yet (CI spans 0) |
| `fav_longshot` 30h | 348 | -0.6¢ | -5.6¢ to +3.9¢ | $-2.17 | no edge yet (CI spans 0) |
| `follow_move` 18h | 63 | -5.0¢ | -19.6¢ to +10.4¢ | $-3.14 | collecting (63/100) |
| `follow_move` 24h | 81 | -1.6¢ | -13.0¢ to +10.3¢ | $-1.28 | collecting (81/100) |
| `follow_move` 30h | 58 | +1.0¢ | -10.8¢ to +12.7¢ | $+0.56 | collecting (58/100) |
| `overround` 18h | 45 | +7.3¢ | -0.7¢ to +14.3¢ | $+3.27 | collecting (45/100) |
| `overround` 24h | 24 | -3.4¢ | -20.0¢ to +10.8¢ | $-0.81 | collecting (24/100) |
| `overround` 30h | 46 | -0.1¢ | -10.6¢ to +9.9¢ | $-0.04 | collecting (46/100) |
| `rv_updown_3c` 6h | 26 | -22.7¢ | -37.5¢ to -8.2¢ | $-5.89 | collecting (26/100) |
| `rv_updown_6c` 6h | 22 | -26.4¢ | -42.4¢ to -11.6¢ | $-5.81 | collecting (22/100) |
| `sell_longshot` 6h | 158 | -3.0¢ | -6.6¢ to +0.4¢ | $-4.68 | no edge yet (CI spans 0) |
| `sell_longshot` 12h | 27 | -4.7¢ | -21.3¢ to +6.5¢ | $-1.26 | collecting (27/100) |
| `sell_longshot_div` 6h | 200 | +2.1¢ | -2.6¢ to +5.7¢ | $+4.15 | no edge yet (CI spans 0) |
| `sell_longshot_div` 24h | 244 | +1.4¢ | -4.1¢ to +5.9¢ | $+3.35 | no edge yet (CI spans 0) |
| `tails` 18h | 34 | -3.1¢ | -17.1¢ to +8.7¢ | $-1.07 | collecting (34/100) |
| `tails` 24h | 27 | +2.9¢ | -11.4¢ to +14.2¢ | $+0.79 | collecting (27/100) |
| `tails` 30h | 26 | +3.3¢ | -9.6¢ to +12.9¢ | $+0.85 | collecting (26/100) |

## Daily reports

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
- [2026-11-25](paper/reports/2026-11-25.md)
- [2026-11-24](paper/reports/2026-11-24.md)
