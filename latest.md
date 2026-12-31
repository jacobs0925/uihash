### uihash learn · round 547 · 2026-12-31 21:09 UTC

| repository | commits checked | this round | labelled regression | labelled intended | no evidence yet | no findings | failed |
|---|---|---|---|---|---|---|---|
| el400 | 337 | +0 | 101 | 92 | 7 | 137 | 6 |
| livingwitharthritis | 1092 | +0 | 155 | 550 | 85 | 302 | 674 |
| milk-me-not | 906 | +0 | 72 | 211 | 280 | 343 | 6 |
| loyal-spark | 683 | +0 | 60 | 114 | 9 | 500 | 5 |
| pronghorn | 1249 | +0 | 23 | 57 | 0 | 1169 | 11 |
| skilla | 310 | +0 | 12 | 44 | 6 | 248 | 2 |
| primerate | 1624 | +0 | 48 | 109 | 24 | 1443 | 85 |
| heartlines | 2662 | +4 | 185 | 242 | 39 | 2196 | 2 |
| dapsiwow | 939 | +0 | 129 | 159 | 30 | 621 | 103 |
| primer-react | 215 | +0 | 13 | 76 | 9 | 117 | 0 |
| eui | 109 | +0 | 3 | 21 | 41 | 44 | 12 |
| primer-brand | 121 | +0 | 2 | 61 | 32 | 26 | 0 |
| siemens-ix | 0 | +0 | 0 | 0 | 0 | 0 | 115 |
| vkui | 79 | +0 | 1 | 13 | 13 | 52 | 15 |
| gravity-uikit | 79 | +0 | 2 | 14 | 24 | 39 | 24 |
| fuselage | 35 | +0 | 2 | 24 | 1 | 8 | 3 |
| retail-ui | 57 | +0 | 5 | 14 | 11 | 27 | 3 |
| fluentui | 47 | +0 | 0 | 13 | 0 | 34 | 24 |
| spectrum-web-components-2nd-gen | 54 | +0 | 1 | 14 | 12 | 27 | 2 |
| spectrum-web-components | 18 | +0 | 0 | 11 | 0 | 7 | 1 |
| metabase | 92 | +0 | 1 | 27 | 19 | 45 | 7 |
| porsche | 51 | +0 | 0 | 40 | 1 | 10 | 0 |

Held out of training and judged on: 70 regressions, 434 intended changes, 79 mixed. Trained on 2131 labelled commits, no synthetic PRs.

Candidates (mean PR-level AUROC on the held-out commits, and on unseen repositories): logistic-all 0.708, unseen 0.668; logistic-local 0.699, unseen 0.672 (chosen); trees-all 0.696, unseen 0.671.

#### Promotion gate: FAIL

| set | PRs | AUROC current | AUROC candidate | 95 % interval of the difference | regressions flagged | deliberate left alone | mixed: mistake flagged | mixed: deliberate left alone | verdict |
|---|---|---|---|---|---|---|---|---|---|
| dapsiwow-held-out | 63 | 0.537 | 0.700 | 0.056 to 0.273 | 4 → 3 | 19 → 23 | 9 → 8 | 0 → 1 | mistakes flagged: 11 vs 13 of 25 (at most 1 fewer) |
| el400-held-out | 42 | 0.765 | 0.782 | -0.052 to 0.088 | 5 → 1 | 9 → 10 | 5 → 4 | 1 → 2 | mistakes flagged: 5 vs 10 of 20 (at most 1 fewer) |
| eui-held-out | 4 | 0.750 | 0.750 | 0.000 to 0.000 | 0 → 0 | 1 → 1 | 1 → 0 | 0 → 0 | pass |
| fluentui-held-out | 1 | n/a | n/a | n/a | 0 → 0 | 1 → 1 | 0 → 0 | 0 → 0 | pass |
| fuselage-held-out | 5 | n/a | n/a | n/a | 0 → 0 | 0 → 0 | 0 → 0 | 0 → 0 | pass |
| gravity-uikit-held-out | 4 | n/a | n/a | n/a | 0 → 0 | 1 → 1 | 0 → 0 | 0 → 0 | pass |
| heartlines-held-out | 92 | 0.668 | 0.676 | -0.062 to 0.070 | 6 → 6 | 33 → 34 | 4 → 5 | 2 → 3 | pass |
| livingwitharthritis-held-out | 157 | 0.542 | 0.615 | -0.040 to 0.206 | 7 → 7 | 48 → 51 | 11 → 6 | 4 → 4 | mistakes flagged: 13 vs 18 of 28 (at most 1 fewer) |
| loyal-spark-held-out | 38 | 0.634 | 0.737 | 0.008 to 0.237 | 2 → 1 | 12 → 12 | 7 → 4 | 1 → 1 | mistakes flagged: 5 vs 9 of 11 (at most 1 fewer) |
| metabase-held-out | 4 | n/a | n/a | n/a | 0 → 0 | 3 → 3 | 0 → 0 | 0 → 0 | pass |
| milk-me-not-held-out | 60 | 0.681 | 0.695 | -0.086 to 0.123 | 2 → 2 | 12 → 12 | 6 → 4 | 1 → 4 | mistakes flagged: 6 vs 8 of 16 (at most 1 fewer) |
| porsche-held-out | 9 | n/a | n/a | n/a | 0 → 0 | 3 → 3 | 0 → 0 | 0 → 0 | pass |
| primer-brand-held-out | 13 | n/a | n/a | n/a | 0 → 0 | 2 → 2 | 0 → 0 | 0 → 0 | pass |
| primer-react-held-out | 13 | 0.818 | 0.773 | -0.455 to 0.333 | 2 → 2 | 3 → 3 | 0 → 0 | 0 → 0 | pass |
| primerate-held-out | 39 | 0.534 | 0.546 | -0.240 to 0.311 | 1 → 1 | 21 → 24 | 2 → 0 | 2 → 2 | mistakes flagged: 1 vs 3 of 9 (at most 1 fewer) |
| pronghorn-held-out | 17 | 0.735 | 0.824 | 0.000 to 0.235 | 0 → 0 | 5 → 5 | 1 → 1 | 0 → 0 | pass |
| retail-ui-held-out | 3 | n/a | n/a | n/a | 0 → 0 | 1 → 2 | 0 → 0 | 0 → 0 | pass |
| skilla-held-out | 8 | 0.214 | 0.286 | 0.000 to 0.200 | 0 → 0 | 0 → 0 | 0 → 0 | 0 → 0 | pass |
| spectrum-web-components-2nd-gen-held-out | 5 | 0.800 | 1.000 | 0.000 to 0.600 | 0 → 0 | 1 → 2 | 1 → 1 | 0 → 0 | pass |
| spectrum-web-components-held-out | 2 | n/a | n/a | n/a | 0 → 0 | 0 → 0 | 0 → 0 | 0 → 0 | pass |
| vkui-held-out | 4 | n/a | n/a | n/a | 0 → 0 | 0 → 0 | 0 → 0 | 0 → 0 | pass |

Cross-validation on the training data (variant local; whole operators or repositories held out): AUROC 0.647 (logistic), 0.651 (trees).

#### Unseen repositories (logistic-local, trained on the other repositories; goal 0.935 on each)

| repository | regressions | intended | AUROC |
|---|---|---|---|
| dapsiwow | 129 | 230 | 0.668 |
| el400 | 101 | 130 | 0.732 |
| eui | 3 | 24 | 0.563 |
| fluentui | 0 | 13 | n/a |
| fuselage | 2 | 26 | 0.500 |
| gravity-uikit | 2 | 16 | 0.688 |
| heartlines | 185 | 327 | 0.652 |
| livingwitharthritis | 155 | 654 | 0.702 |
| loyal-spark | 60 | 152 | 0.720 |
| metabase | 1 | 28 | 0.643 |
| milk-me-not | 72 | 255 | 0.716 |
| porsche | 0 | 40 | n/a |
| primer-brand | 2 | 63 | 0.587 |
| primer-react | 13 | 80 | 0.751 |
| primerate | 48 | 127 | 0.609 |
| pronghorn | 23 | 73 | 0.732 |
| retail-ui | 5 | 17 | 0.476 |
| skilla | 12 | 51 | 0.632 |
| spectrum-web-components | 0 | 11 | n/a |
| spectrum-web-components-2nd-gen | 1 | 15 | 0.933 |
| vkui | 1 | 13 | 0.615 |

Mean 0.672, lowest 0.476: 0 of 11 repositories with 5 or more of each are at the goal.

**Keeping the current model**: logistic-local did not pass the promotion gate: dapsiwow-held-out: mistakes flagged: 11 vs 13 of 25 (at most 1 fewer) / el400-held-out: mistakes flagged: 5 vs 10 of 20 (at most 1 fewer) / livingwitharthritis-held-out: mistakes flagged: 13 vs 18 of 28 (at most 1 fewer) / loyal-spark-held-out: mistakes flagged: 5 vs 9 of 11 (at most 1 fewer) / milk-me-not-held-out: mistakes flagged: 6 vs 8 of 16 (at most 1 fewer) / primerate-held-out: mistakes flagged: 1 vs 3 of 9 (at most 1 fewer).
