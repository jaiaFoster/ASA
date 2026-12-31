# ASA-OPTIONS-TO-OUTCOMES-2026Q4 — Program Closure Report

- **Verdict:** `observation_pending`
- **Report checksum:** `29e2e949468e7f637b358e1661af7ca1edddde907d86cd0bd3bf41df282d9dcf`
- **OI-07 data-value verdict:** `evidence_insufficient` (`8b4b1904e29c`)

## Evidence gates

| Gate | State | Detail |
|---|---|---|
| prior_sprints_closed | **pass** | all closed |
| forward_ledger_deployed | **pass** | latest eligible capture ledger_status=available |
| forward_outcome_observed | **pass** | observed horizons in the latest readable ledgers, by source (never pooled): user_tracked=4, system_actionable=1309 |
| aoy_measured | **pass** | 69 eligible session(s), required 5 |
| zero_unexplained_drops | **pass** | 0 unexplained drop(s) across eligible sessions |
| presentation_defect_free | **pass** | 0 trade-card/stock-proposal defect(s) across eligible sessions |
| oi07_data_value_complete | **pending** | OI-07 verdict=evidence_insufficient |
| no_open_corrections | **pass** | 0 open correction(s) |

## Unmet / downgraded targets

- **UNMET (downgraded)**: STRATEGY-LIBRARY-001: SL-02: add 2-4 option strategies. Achieved: 1 (spy_put_credit_spread). This is not a success.

## Sprints

| Sprint | State | Closure report |
|---|---|---|
| OPTIONS-TRUTH-001 | closed | project/reports/OPTIONS-TRUTH-001-OT-06.md |
| OPTIONS-PRODUCT-001 | closed | project/reports/OPTIONS-PRODUCT-001-CLOSURE.md |
| STOCK-PRODUCT-001 | closed | project/reports/STOCK-PRODUCT-001-SP-06.md |
| STRATEGY-LIBRARY-001 | closed_with_downgrade | project/reports/STRATEGY-LIBRARY-001-CLOSURE.md |
| OUTCOME-INTELLIGENCE-001 | in_progress | — |

## AOY and coverage

AOY is the count of complete, currently actionable proposals per eligible session, measured without lowering any gate.

- AOY total: {"n": 69, "mean": 8.3478, "median": 6.0, "min": 0.0, "max": 34.0}
- AOY options: {"n": 69, "mean": 7.6522, "median": 5.0, "min": 0.0, "max": 34.0}
- AOY stocks: {"n": 69, "mean": 0.6957, "median": 1.0, "min": 0.0, "max": 1.0}
- Evaluation coverage (mean): 1.0
- Strategy evaluation completion rate (mean): 0.4071
- Constructible rate after qualifying signals (mean): 0.4263
- Trade-card completeness (mean): 0.4248
- Median actionable evidence age at session close, seconds (mean of sessions): 2821.4134
- Unexplained drops (total): 0

| Session | SHA | AOY | Options | Stocks | Coverage | Completion | Constructible | Provider-limited |
|---|---|---|---|---|---|---|---|---|
| 2026-09-24 | `d52146f` | 3 | 2 | 1 | 1.0 | 0.7269 | 0.4 | {"earnings_calendar_v1": 0.0126, "historical_bars_v1": 0.0007, "option_chain_v1": 0.0073, "real_time_quote_v1": 0.002} |
| 2026-09-25 | `0f00dfa` | 11 | 10 | 1 | 1.0 | 0.8823 | 0.7143 | {"earnings_calendar_v1": 0.0106, "historical_bars_v1": 0.0007, "option_chain_v1": 0.0073, "real_time_quote_v1": 0.002} |
| 2026-09-28 | `6b91b54` | 17 | 16 | 1 | 1.0 | 0.8758 | 0.7619 | {"earnings_calendar_v1": 0.0112, "historical_bars_v1": 0.0007, "option_chain_v1": 0.0086, "real_time_quote_v1": 0.002} |
| 2026-09-29 | `3f7eaaf` | 22 | 21 | 1 | 1.0 | 0.8745 | 0.7778 | {"earnings_calendar_v1": 0.0112, "historical_bars_v1": 0.0007, "option_chain_v1": 0.0066, "real_time_quote_v1": 0.002} |
| 2026-09-30 | `a63ae59` | 23 | 22 | 1 | 1.0 | 0.8791 | 0.8462 | {"earnings_calendar_v1": 0.0092, "historical_bars_v1": 0.0007, "option_chain_v1": 0.0086, "real_time_quote_v1": 0.002} |
| 2026-10-01 | `1efac18` | 21 | 20 | 1 | 1.0 | 0.8343 | 0.3077 | {"earnings_calendar_v1": 0.0845, "historical_bars_v1": 0.0007, "option_chain_v1": 0.0086, "real_time_quote_v1": 0.002} |
| 2026-10-02 | `244b9aa` | 28 | 28 | 0 | 1.0 | 0.6518 | 0.8485 | {"earnings_calendar_v1": 0.0119, "option_chain_v1": 0.0054, "real_time_quote_v1": 0.003} |
| 2026-10-05 | `b87fbf7` | 25 | 25 | 0 | 1.0 | 0.6513 | 0.8929 | {"earnings_calendar_v1": 0.0074, "option_chain_v1": 0.005, "real_time_quote_v1": 0.003} |
| 2026-10-06 | `86e691d` | 29 | 29 | 0 | 1.0 | 0.6444 | 0.8788 | {"earnings_calendar_v1": 0.0114, "option_chain_v1": 0.0084, "real_time_quote_v1": 0.004} |
| 2026-10-07 | `86e691d` | 33 | 33 | 0 | 1.0 | 0.6483 | 0.9429 | {"earnings_calendar_v1": 0.0089, "option_chain_v1": 0.0079, "real_time_quote_v1": 0.005} |
| 2026-10-08 | `716bdab` | 25 | 25 | 0 | 1.0 | 0.629 | 0.8333 | {"earnings_calendar_v1": 0.0104, "historical_bars_v1": 0.0045, "option_chain_v1": 0.0079, "real_time_quote_v1": 0.005} |
| 2026-10-09 | `6744ca9` | 34 | 34 | 0 | 1.0 | 0.6528 | 0.85 | {"earnings_calendar_v1": 0.0124, "option_chain_v1": 0.0079, "real_time_quote_v1": 0.005} |
| 2026-10-12 | `ba1e253` | 1 | 1 | 0 | 1.0 | 0.5215 | 0.3333 | {"earnings_calendar_v1": 0.0059, "option_chain_v1": 0.0079, "real_time_quote_v1": 0.005} |
| 2026-10-13 | `70ec994` | 1 | 1 | 0 | 1.0 | 0.5186 | 0.1667 | {"earnings_calendar_v1": 0.0079, "option_chain_v1": 0.0084, "real_time_quote_v1": 0.005} |
| 2026-10-14 | `fd18952` | 0 | 0 | 0 | 1.0 | 0.5181 | 0.0 | {"earnings_calendar_v1": 0.0114, "option_chain_v1": 0.0084, "real_time_quote_v1": 0.005} |
| 2026-10-15 | `6be2b15` | 0 | 0 | 0 | 1.0 | 0.5523 | 0.0 | {"earnings_calendar_v1": 0.0163, "option_chain_v1": 0.0084, "real_time_quote_v1": 0.005} |
| 2026-10-16 | `cb1f6d3` | 1 | 1 | 0 | 1.0 | 0.4389 | 0.2 | {"earnings_calendar_v1": 0.0163, "option_chain_v1": 0.0079, "real_time_quote_v1": 0.004} |
| 2026-10-19 | `070245c` | 3 | 3 | 0 | 1.0 | 0.3981 | 0.4286 | {"earnings_calendar_v1": 0.0159, "option_chain_v1": 0.0075, "real_time_quote_v1": 0.004} |
| 2026-10-20 | `e5f898f` | 2 | 2 | 0 | 1.0 | 0.3957 | 0.2 | {"earnings_calendar_v1": 0.0214, "option_chain_v1": 0.0067, "real_time_quote_v1": 0.004} |
| 2026-10-21 | `635628f` | 4 | 4 | 0 | 1.0 | 0.3957 | 0.2667 | {"earnings_calendar_v1": 0.0285, "option_chain_v1": 0.0067, "real_time_quote_v1": 0.004} |
| 2026-10-22 | `635628f` | 7 | 7 | 0 | 1.0 | 0.3985 | 0.3333 | {"earnings_calendar_v1": 0.0397, "option_chain_v1": 0.0067, "real_time_quote_v1": 0.004} |
| 2026-10-23 | `ec2cd1c` | 3 | 3 | 0 | 1.0 | 0.404 | 0.1667 | {"earnings_calendar_v1": 0.0523, "option_chain_v1": 0.0063, "real_time_quote_v1": 0.004} |
| 2026-10-26 | `34508da` | 2 | 2 | 0 | 1.0 | 0.3814 | 0.1053 | {"earnings_calendar_v1": 0.0543, "option_chain_v1": 0.0071, "real_time_quote_v1": 0.004} |
| 2026-10-27 | `9d6d1fd` | 2 | 2 | 0 | 1.0 | 0.3822 | 0.1176 | {"earnings_calendar_v1": 0.0555, "option_chain_v1": 0.0075, "real_time_quote_v1": 0.004} |
| 2026-10-28 | `78acdeb` | 3 | 3 | 0 | 1.0 | 0.385 | 0.1579 | {"earnings_calendar_v1": 0.0722, "option_chain_v1": 0.0059, "real_time_quote_v1": 0.004} |
| 2026-10-29 | `3a79b96` | 1 | 1 | 0 | 1.0 | 0.3826 | 0.0417 | {"earnings_calendar_v1": 0.0928, "option_chain_v1": 0.0067, "real_time_quote_v1": 0.004} |
| 2026-10-30 | `d83b538` | 3 | 3 | 0 | 1.0 | 0.324 | 0.0909 | {"earnings_calendar_v1": 0.0975, "option_chain_v1": 0.006, "real_time_quote_v1": 0.0033} |
| 2026-11-02 | `f59b69e` | 3 | 2 | 1 | 1.0 | 0.321 | 0.0333 | {"earnings_calendar_v1": 0.1117, "historical_bars_v1": 0.0003, "option_chain_v1": 0.0056, "real_time_quote_v1": 0.003} |
| 2026-11-03 | `824598c` | 6 | 5 | 1 | 1.0 | 0.323 | 0.0704 | {"earnings_calendar_v1": 0.12, "historical_bars_v1": 0.0003, "option_chain_v1": 0.0053, "real_time_quote_v1": 0.003} |
| 2026-11-04 | `773f52a` | 11 | 10 | 1 | 1.0 | 0.3233 | 0.1961 | {"earnings_calendar_v1": 0.121, "historical_bars_v1": 0.0003, "option_chain_v1": 0.006, "real_time_quote_v1": 0.003} |
| 2026-11-05 | `9f7b2e8` | 10 | 9 | 1 | 1.0 | 0.3236 | 0.0968 | {"earnings_calendar_v1": 0.1451, "historical_bars_v1": 0.0003, "option_chain_v1": 0.0053, "real_time_quote_v1": 0.003} |
| 2026-11-06 | `a536809` | 12 | 11 | 1 | 1.0 | 0.324 | 0.1279 | {"earnings_calendar_v1": 0.1507, "historical_bars_v1": 0.0003, "option_chain_v1": 0.0056, "real_time_quote_v1": 0.003} |
| 2026-11-09 | `d51e2ef` | 11 | 10 | 1 | 1.0 | 0.321 | 0.1515 | {"earnings_calendar_v1": 0.1464, "historical_bars_v1": 0.0003, "option_chain_v1": 0.0053, "real_time_quote_v1": 0.003} |
| 2026-11-10 | `4770820` | 5 | 4 | 1 | 1.0 | 0.3223 | 0.0625 | {"earnings_calendar_v1": 0.1484, "historical_bars_v1": 0.0003, "option_chain_v1": 0.006, "real_time_quote_v1": 0.003} |
| 2026-11-11 | `614a205` | 4 | 3 | 1 | 1.0 | 0.3213 | 0.0769 | {"earnings_calendar_v1": 0.1339, "historical_bars_v1": 0.0003, "option_chain_v1": 0.006, "real_time_quote_v1": 0.003} |
| 2026-11-12 | `a32f734` | 7 | 6 | 1 | 1.0 | 0.3207 | 0.1579 | {"earnings_calendar_v1": 0.125, "historical_bars_v1": 0.0003, "option_chain_v1": 0.0063, "real_time_quote_v1": 0.003} |
| 2026-11-13 | `40aa76f` | 7 | 6 | 1 | 1.0 | 0.3203 | 0.1714 | {"earnings_calendar_v1": 0.1127, "historical_bars_v1": 0.0007, "option_chain_v1": 0.0063, "real_time_quote_v1": 0.003} |
| 2026-11-16 | `67a61e9` | 6 | 5 | 1 | 1.0 | 0.2731 | 0.3333 | {"earnings_calendar_v1": 0.1018, "historical_bars_v1": 0.0003, "option_chain_v1": 0.0056, "real_time_quote_v1": 0.0023} |
| 2026-11-17 | `3fdc740` | 4 | 3 | 1 | 1.0 | 0.2734 | 0.1154 | {"earnings_calendar_v1": 0.1058, "historical_bars_v1": 0.0003, "option_chain_v1": 0.0053, "real_time_quote_v1": 0.0023} |
| 2026-11-18 | `c2d0575` | 7 | 6 | 1 | 1.0 | 0.2727 | 0.2143 | {"earnings_calendar_v1": 0.0922, "historical_bars_v1": 0.001, "option_chain_v1": 0.004, "real_time_quote_v1": 0.0023} |
| 2026-11-19 | `ca2def7` | 10 | 9 | 1 | 1.0 | 0.2727 | 0.3333 | {"earnings_calendar_v1": 0.081, "historical_bars_v1": 0.005, "option_chain_v1": 0.005, "real_time_quote_v1": 0.0023} |
| 2026-11-20 | `81ec18a` | 7 | 6 | 1 | 1.0 | 0.2764 | 0.2609 | {"earnings_calendar_v1": 0.0681, "historical_bars_v1": 0.0013, "option_chain_v1": 0.0066, "real_time_quote_v1": 0.0023} |
| 2026-11-23 | `fc96612` | 9 | 8 | 1 | 1.0 | 0.2757 | 0.25 | {"earnings_calendar_v1": 0.0691, "historical_bars_v1": 0.0003, "option_chain_v1": 0.0069, "real_time_quote_v1": 0.0023} |
| 2026-11-24 | `5bbbb73` | 11 | 10 | 1 | 1.0 | 0.2767 | 0.3846 | {"earnings_calendar_v1": 0.0674, "historical_bars_v1": 0.0003, "option_chain_v1": 0.0066, "real_time_quote_v1": 0.0023} |
| 2026-11-25 | `0d36c0c` | 9 | 8 | 1 | 1.0 | 0.277 | 0.2353 | {"earnings_calendar_v1": 0.0602, "historical_bars_v1": 0.0003, "option_chain_v1": 0.0066, "real_time_quote_v1": 0.0023} |
| 2026-11-27 | `252f94f` | 3 | 2 | 1 | 1.0 | 0.2502 | 0.1818 | {"earnings_calendar_v1": 0.0443, "historical_bars_v1": 0.0003, "option_chain_v1": 0.0063, "real_time_quote_v1": 0.0023} |
| 2026-11-30 | `c7a4102` | 5 | 4 | 1 | 1.0 | 0.2489 | 0.4 | {"earnings_calendar_v1": 0.043, "historical_bars_v1": 0.0003, "option_chain_v1": 0.0069, "real_time_quote_v1": 0.0023} |
| 2026-12-01 | `9fc2e7b` | 3 | 2 | 1 | 1.0 | 0.2486 | 0.2857 | {"earnings_calendar_v1": 0.0423, "historical_bars_v1": 0.0003, "option_chain_v1": 0.0066, "real_time_quote_v1": 0.0023} |
| 2026-12-02 | `ebc0326` | 2 | 1 | 1 | 1.0 | 0.2483 | 0.3333 | {"earnings_calendar_v1": 0.038, "historical_bars_v1": 0.0003, "option_chain_v1": 0.0076, "real_time_quote_v1": 0.0023} |
| 2026-12-03 | `512c55e` | 2 | 1 | 1 | 1.0 | 0.2496 | 0.3333 | {"earnings_calendar_v1": 0.0321, "historical_bars_v1": 0.0003, "option_chain_v1": 0.0046, "real_time_quote_v1": 0.0036} |
| 2026-12-04 | `d7ac16d` | 5 | 4 | 1 | 1.0 | 0.2836 | 0.5 | {"earnings_calendar_v1": 0.0298, "historical_bars_v1": 0.0003, "option_chain_v1": 0.0036, "real_time_quote_v1": 0.0036} |
| 2026-12-07 | `5794937` | 5 | 4 | 1 | 1.0 | 0.2569 | 0.4 | {"earnings_calendar_v1": 0.0291, "historical_bars_v1": 0.0003, "option_chain_v1": 0.004, "real_time_quote_v1": 0.0036} |
| 2026-12-08 | `95e6b26` | 8 | 7 | 1 | 1.0 | 0.2559 | 0.6364 | {"earnings_calendar_v1": 0.0288, "historical_bars_v1": 0.0003, "option_chain_v1": 0.0043, "real_time_quote_v1": 0.0036} |
| 2026-12-09 | `f82b96d` | 5 | 4 | 1 | 1.0 | 0.2565 | 0.4 | {"earnings_calendar_v1": 0.0228, "historical_bars_v1": 0.0003, "option_chain_v1": 0.004, "real_time_quote_v1": 0.0036} |
| 2026-12-10 | `f5a74ad` | 7 | 6 | 1 | 1.0 | 0.2969 | 0.6 | {"earnings_calendar_v1": 0.0205, "historical_bars_v1": 0.0003, "option_chain_v1": 0.0053, "real_time_quote_v1": 0.0036} |
| 2026-12-11 | `885ba7c` | 3 | 2 | 1 | 1.0 | 0.2979 | 0.6667 | {"earnings_calendar_v1": 0.0149, "historical_bars_v1": 0.0003, "option_chain_v1": 0.006, "real_time_quote_v1": 0.0036} |
| 2026-12-14 | `8ae624b` | 8 | 7 | 1 | 1.0 | 0.2863 | 0.875 | {"earnings_calendar_v1": 0.0142, "historical_bars_v1": 0.0003, "option_chain_v1": 0.0053, "real_time_quote_v1": 0.0033} |
| 2026-12-15 | `eda2791` | 8 | 7 | 1 | 1.0 | 0.2856 | 0.875 | {"earnings_calendar_v1": 0.0149, "historical_bars_v1": 0.0003, "option_chain_v1": 0.006, "real_time_quote_v1": 0.0033} |
| 2026-12-16 | `0675fd8` | 6 | 5 | 1 | 1.0 | 0.286 | 0.625 | {"earnings_calendar_v1": 0.0132, "historical_bars_v1": 0.0003, "option_chain_v1": 0.0056, "real_time_quote_v1": 0.0033} |
| 2026-12-17 | `d171081` | 2 | 1 | 1 | 1.0 | 0.314 | 0.25 | {"earnings_calendar_v1": 0.0132, "historical_bars_v1": 0.0003, "option_chain_v1": 0.006, "real_time_quote_v1": 0.0033} |
| 2026-12-18 | `f33c9dd` | 2 | 1 | 1 | 1.0 | 0.3157 | 0.5 | {"earnings_calendar_v1": 0.0132, "historical_bars_v1": 0.0003, "option_chain_v1": 0.0056, "real_time_quote_v1": 0.0033} |
| 2026-12-21 | `f219764` | 2 | 1 | 1 | 1.0 | 0.3164 | 1.0 | {"earnings_calendar_v1": 0.0129, "historical_bars_v1": 0.0003, "option_chain_v1": 0.0053, "real_time_quote_v1": 0.0033} |
| 2026-12-22 | `546286b` | 2 | 1 | 1 | 1.0 | 0.3164 | 1.0 | {"earnings_calendar_v1": 0.0129, "historical_bars_v1": 0.0003, "option_chain_v1": 0.005, "real_time_quote_v1": 0.0033} |
| 2026-12-23 | `5e51eac` | 2 | 1 | 1 | 1.0 | 0.317 | 0.5 | {"earnings_calendar_v1": 0.0122, "historical_bars_v1": 0.0003, "option_chain_v1": 0.0043, "real_time_quote_v1": 0.0033} |
| 2026-12-24 | `3ee9a6c` | 1 | 0 | 1 | 1.0 | 0.3312 | None | {"earnings_calendar_v1": 0.0119, "historical_bars_v1": 0.0003, "option_chain_v1": 0.005, "real_time_quote_v1": 0.0033} |
| 2026-12-28 | `b2137e4` | 11 | 10 | 1 | 1.0 | 0.4159 | 0.9091 | {"earnings_calendar_v1": 0.0116, "historical_bars_v1": 0.0003, "option_chain_v1": 0.0069, "real_time_quote_v1": 0.0033} |
| 2026-12-29 | `5bc6c82` | 13 | 12 | 1 | 1.0 | 0.4149 | 0.8571 | {"earnings_calendar_v1": 0.0119, "historical_bars_v1": 0.0003, "option_chain_v1": 0.0076, "real_time_quote_v1": 0.0033} |
| 2026-12-30 | `2da6f49` | 15 | 14 | 1 | 1.0 | 0.4155 | 1.0 | {"earnings_calendar_v1": 0.0112, "historical_bars_v1": 0.0003, "option_chain_v1": 0.0073, "real_time_quote_v1": 0.0033} |
| 2026-12-31 | `d87a7c8` | 13 | 12 | 1 | 1.0 | 0.4149 | 0.9231 | {"earnings_calendar_v1": 0.0106, "historical_bars_v1": 0.0003, "option_chain_v1": 0.0076, "real_time_quote_v1": 0.0033} |

## Forward-outcome corpus

- **System-actionable (ND-01)**, ledger `available`
  - earnings_calendar: 313 subject(s); horizons {"missed": 46, "observed": 863, "pending": 83}; n=863 with modeled P&L
  - forward_factor: 54 subject(s); horizons {"missed": 14, "observed": 198, "pending": 4}; n=197 with modeled P&L
  - index_putwrite_cboe_put: 3 subject(s); horizons {"missed": 2, "observed": 8, "pending": 2}; n=8 with modeled P&L
  - index_putwrite_cboe_puty: 3 subject(s); horizons {"missed": 2, "observed": 8, "pending": 2}; n=8 with modeled P&L
  - spy_put_credit_spread: 67 subject(s); horizons {"missed": 2, "observed": 232, "pending": 34}; n=232 with modeled P&L
- **User-tracked**, ledger `available`
  - forward_factor: 1 subject(s); horizons {"missed": 3}; n=0 with modeled P&L
  - spy_put_credit_spread: 1 subject(s); horizons {"observed": 4}; n=4 with modeled P&L

## Remaining quantified data/provider blockers

- confirmed earnings calendar with announcement status and effective timestamps: resolvable rows {"latest_session": 0, "mean_per_session": 0.0}; partially {"latest_session": 32, "mean_per_session": 135.0725}; blocks BD-06
- complete option expiration, contract, quote, Greek, and implied-volatility evidence: resolvable rows {"latest_session": 22, "mean_per_session": 15.8986}; partially {"latest_session": 11, "mean_per_session": 9.3768}; blocks BD-07
- split-and-dividend-adjusted or authoritative total-return history: resolvable rows {"latest_session": 1, "mean_per_session": 1.1159}; partially {"latest_session": 0, "mean_per_session": 0.0}; blocks BD-02, BD-08
- canonical three-month Treasury total-return history: resolvable rows {"latest_session": 0, "mean_per_session": 0.0}; partially {"latest_session": 0, "mean_per_session": 0.0}; blocks BD-08
- authoritative point-in-time sector membership and historical exchange calendar: resolvable rows {"latest_session": 0, "mean_per_session": 0.0}; partially {"latest_session": 0, "mean_per_session": 0.0}; blocks BD-08

## Genuine next product decisions

- **ND-01** (Founder (merge); Architect decision recorded): Founder merge of the auto-enrollment PR (migration 0020). The Architect APPROVED-WITH-AMENDMENTS; the PR must follow #493.. The corpus grows only when the user tracks a proposal, which keeps it small and selection-biased (BD-01). See project/reports/OUTCOME-INTELLIGENCE-001-ND-01-ARCHITECT-DECISION.md.
- **ND-02** (Founder): Whether to procure any capability in the OI-07 paid-capability gaps. The OI-07 report quantifies the rows each gap costs. Purchase is not delegated.
- **ND-03** (Architect): Whether to fund index-option modelling (ARCH-005 amendment) for SPX strategies such as CNDR. This is the SL-02 breadth blocker (BD-05). The work is mostly ASA-owned rather than a data purchase.
