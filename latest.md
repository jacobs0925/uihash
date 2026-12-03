### uihash learn · round 357 · 2026-12-03 19:05 UTC

| repository | commits checked | this round | labelled regression | labelled intended | no evidence yet | no findings | failed |
|---|---|---|---|---|---|---|---|
| el400 | 337 | +0 | 101 | 92 | 7 | 137 | 6 |
| livingwitharthritis | 494 | +0 | 114 | 225 | 81 | 74 | 480 |
| milk-me-not | 896 | +16 | 72 | 209 | 279 | 336 | 6 |
| loyal-spark | 683 | +0 | 60 | 114 | 9 | 500 | 5 |
| pronghorn | 1249 | +0 | 23 | 57 | 0 | 1169 | 11 |
| skilla | 310 | +0 | 12 | 44 | 6 | 248 | 2 |
| primerate | 1624 | +0 | 48 | 109 | 24 | 1443 | 85 |
| heartlines | 2534 | +0 | 174 | 210 | 36 | 2114 | 2 |
| dapsiwow | 939 | +0 | 129 | 159 | 30 | 621 | 103 |
| primer-react | 202 | +0 | 13 | 72 | 7 | 110 | 0 |
| eui | 109 | +0 | 3 | 21 | 41 | 44 | 5 |
| primer-brand | 116 | +0 | 2 | 61 | 27 | 26 | 0 |
| siemens-ix | 0 | +0 | 0 | 0 | 0 | 0 | 107 |
| vkui | 79 | +0 | 1 | 13 | 13 | 52 | 7 |
| gravity-uikit | 79 | +0 | 2 | 14 | 24 | 39 | 17 |
| fuselage | 35 | +0 | 2 | 24 | 1 | 8 | 3 |
| retail-ui | 43 | +0 | 3 | 11 | 3 | 26 | 3 |
| fluentui | 47 | +0 | 0 | 13 | 0 | 34 | 17 |
| spectrum-web-components-2nd-gen | 54 | +0 | 1 | 14 | 12 | 27 | 2 |
| spectrum-web-components | 13 | +0 | 0 | 9 | 0 | 4 | 1 |
| metabase | 89 | +0 | 1 | 25 | 19 | 44 | 6 |
| porsche | 48 | +0 | 0 | 38 | 1 | 9 | 0 |

Held out of training and judged on: 69 regressions, 341 intended changes, 71 mixed. Trained on 1808 labelled commits, no synthetic PRs.

Candidates (mean PR-level AUROC on the held-out commits, and on unseen repositories): logistic-all 0.709, unseen 0.691; logistic-local 0.689, unseen 0.694; trees-all 0.684, unseen 0.695 (chosen).

#### Promotion gate: FAIL

| set | PRs | AUROC current | AUROC candidate | 95 % interval of the difference | regressions flagged | deliberate left alone | mixed: mistake flagged | mixed: deliberate left alone | verdict |
|---|---|---|---|---|---|---|---|---|---|
| dapsiwow-held-out | 63 | 0.537 | 0.720 | 0.065 to 0.305 | 4 → 3 | 19 → 24 | 9 → 7 | 0 → 2 | mistakes flagged: 10 vs 13 of 25 (at most 1 fewer) |
| el400-held-out | 42 | 0.765 | 0.772 | -0.078 to 0.094 | 5 → 2 | 9 → 10 | 5 → 5 | 1 → 2 | mistakes flagged: 7 vs 10 of 20 (at most 1 fewer) |
| eui-held-out | 4 | 0.750 | 0.500 | -0.500 to 0.000 | 0 → 0 | 1 → 1 | 1 → 0 | 0 → 0 | pass |
| fluentui-held-out | 1 | n/a | n/a | n/a | 0 → 0 | 1 → 1 | 0 → 0 | 0 → 0 | pass |
| fuselage-held-out | 5 | n/a | n/a | n/a | 0 → 0 | 0 → 0 | 0 → 0 | 0 → 0 | pass |
| gravity-uikit-held-out | 4 | n/a | n/a | n/a | 0 → 0 | 1 → 1 | 0 → 0 | 0 → 0 | pass |
| heartlines-held-out | 83 | 0.673 | 0.673 | -0.079 to 0.072 | 6 → 7 | 29 → 32 | 4 → 1 | 2 → 3 | mistakes flagged: 8 vs 10 of 31 (at most 1 fewer) |
| livingwitharthritis-held-out | 68 | 0.628 | 0.589 | -0.144 to 0.051 | 7 → 7 | 16 → 19 | 8 → 5 | 1 → 1 | mistakes flagged: 12 vs 15 of 20 (at most 1 fewer) |
| loyal-spark-held-out | 38 | 0.634 | 0.735 | -0.013 to 0.266 | 2 → 1 | 12 → 12 | 7 → 2 | 1 → 1 | mistakes flagged: 3 vs 9 of 11 (at most 1 fewer) |
| metabase-held-out | 3 | n/a | n/a | n/a | 0 → 0 | 2 → 2 | 0 → 0 | 0 → 0 | pass |
| milk-me-not-held-out | 59 | 0.686 | 0.681 | -0.117 to 0.111 | 2 → 2 | 12 → 12 | 6 → 4 | 1 → 4 | mistakes flagged: 6 vs 8 of 16 (at most 1 fewer) |
| porsche-held-out | 8 | n/a | n/a | n/a | 0 → 0 | 3 → 3 | 0 → 0 | 0 → 0 | pass |
| primer-brand-held-out | 13 | n/a | n/a | n/a | 0 → 0 | 2 → 2 | 0 → 0 | 0 → 0 | pass |
| primer-react-held-out | 13 | 0.818 | 0.909 | -0.200 to 0.364 | 2 → 2 | 3 → 3 | 0 → 0 | 0 → 0 | pass |
| primerate-held-out | 39 | 0.534 | 0.567 | -0.300 to 0.398 | 1 → 1 | 21 → 24 | 2 → 0 | 2 → 2 | mistakes flagged: 1 vs 3 of 9 (at most 1 fewer) |
| pronghorn-held-out | 17 | 0.735 | 0.853 | 0.000 to 0.294 | 0 → 0 | 5 → 5 | 1 → 1 | 0 → 0 | pass |
| retail-ui-held-out | 2 | n/a | n/a | n/a | 0 → 0 | 1 → 1 | 0 → 0 | 0 → 0 | pass |
| skilla-held-out | 8 | 0.214 | 0.214 | 0.000 to 0.000 | 0 → 0 | 0 → 0 | 0 → 0 | 0 → 0 | pass |
| spectrum-web-components-2nd-gen-held-out | 5 | 0.800 | 1.000 | 0.000 to 0.600 | 0 → 0 | 1 → 2 | 1 → 1 | 0 → 0 | pass |
| spectrum-web-components-held-out | 2 | n/a | n/a | n/a | 0 → 0 | 0 → 0 | 0 → 0 | 0 → 0 | pass |
| vkui-held-out | 4 | n/a | n/a | n/a | 0 → 0 | 0 → 0 | 0 → 0 | 0 → 0 | pass |

Cross-validation on the training data (variant all; whole operators or repositories held out): AUROC 0.662 (logistic), 0.662 (trees).

#### Unseen repositories (trees-all, trained on the other repositories; goal 0.935 on each)

| repository | regressions | intended | AUROC |
|---|---|---|---|
| dapsiwow | 129 | 230 | 0.674 |
| el400 | 101 | 130 | 0.732 |
| eui | 3 | 24 | 0.465 |
| fluentui | 0 | 13 | n/a |
| fuselage | 2 | 26 | 0.500 |
| gravity-uikit | 2 | 16 | 0.594 |
| heartlines | 174 | 290 | 0.662 |
| livingwitharthritis | 114 | 292 | 0.744 |
| loyal-spark | 60 | 152 | 0.691 |
| metabase | 1 | 26 | 0.231 |
| milk-me-not | 72 | 253 | 0.729 |
| porsche | 0 | 38 | n/a |
| primer-brand | 2 | 63 | 0.611 |
| primer-react | 13 | 76 | 0.705 |
| primerate | 48 | 127 | 0.610 |
| pronghorn | 23 | 73 | 0.761 |
| retail-ui | 3 | 12 | 0.681 |
| skilla | 12 | 51 | 0.637 |
| spectrum-web-components | 0 | 9 | n/a |
| spectrum-web-components-2nd-gen | 1 | 15 | 0.933 |
| vkui | 1 | 13 | 0.615 |

Mean 0.695, lowest 0.610: 0 of 10 repositories with 5 or more of each are at the goal.

**Keeping the current model**: trees-all did not pass the promotion gate: dapsiwow-held-out: mistakes flagged: 10 vs 13 of 25 (at most 1 fewer) / el400-held-out: mistakes flagged: 7 vs 10 of 20 (at most 1 fewer) / heartlines-held-out: mistakes flagged: 8 vs 10 of 31 (at most 1 fewer) / livingwitharthritis-held-out: mistakes flagged: 12 vs 15 of 20 (at most 1 fewer) / loyal-spark-held-out: mistakes flagged: 3 vs 9 of 11 (at most 1 fewer) / milk-me-not-held-out: mistakes flagged: 6 vs 8 of 16 (at most 1 fewer) / primerate-held-out: mistakes flagged: 1 vs 3 of 9 (at most 1 fewer).
