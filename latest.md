### uihash learn · round 466 · 2026-12-22 12:47 UTC

| repository | commits checked | this round | labelled regression | labelled intended | no evidence yet | no findings | failed |
|---|---|---|---|---|---|---|---|
| el400 | 337 | +0 | 101 | 92 | 7 | 137 | 6 |
| livingwitharthritis | 570 | +0 | 115 | 286 | 83 | 86 | 647 |
| milk-me-not | 906 | +0 | 72 | 211 | 280 | 343 | 6 |
| loyal-spark | 683 | +0 | 60 | 114 | 9 | 500 | 5 |
| pronghorn | 1249 | +0 | 23 | 57 | 0 | 1169 | 11 |
| skilla | 310 | +0 | 12 | 44 | 6 | 248 | 2 |
| primerate | 1624 | +0 | 48 | 109 | 24 | 1443 | 85 |
| heartlines | 2575 | +0 | 172 | 219 | 37 | 2147 | 2 |
| dapsiwow | 939 | +0 | 129 | 159 | 30 | 621 | 103 |
| primer-react | 215 | +0 | 13 | 76 | 9 | 117 | 0 |
| eui | 109 | +0 | 3 | 21 | 41 | 44 | 10 |
| primer-brand | 121 | +0 | 2 | 61 | 32 | 26 | 0 |
| siemens-ix | 0 | +0 | 0 | 0 | 0 | 0 | 112 |
| vkui | 79 | +0 | 1 | 13 | 13 | 52 | 12 |
| gravity-uikit | 79 | +0 | 2 | 14 | 24 | 39 | 23 |
| fuselage | 35 | +0 | 2 | 24 | 1 | 8 | 3 |
| retail-ui | 57 | +0 | 5 | 14 | 11 | 27 | 3 |
| fluentui | 47 | +0 | 0 | 13 | 0 | 34 | 24 |
| spectrum-web-components-2nd-gen | 54 | +0 | 1 | 14 | 12 | 27 | 2 |
| spectrum-web-components | 18 | +0 | 0 | 11 | 0 | 7 | 1 |
| metabase | 92 | +0 | 1 | 27 | 19 | 45 | 7 |
| porsche | 51 | +0 | 0 | 40 | 1 | 10 | 0 |

Held out of training and judged on: 69 regressions, 364 intended changes, 71 mixed. Trained on 1871 labelled commits, no synthetic PRs.

Candidates (mean PR-level AUROC on the held-out commits, and on unseen repositories): logistic-all 0.701, unseen 0.677; logistic-local 0.683, unseen 0.673; trees-all 0.684, unseen 0.682 (chosen).

#### Promotion gate: FAIL

| set | PRs | AUROC current | AUROC candidate | 95 % interval of the difference | regressions flagged | deliberate left alone | mixed: mistake flagged | mixed: deliberate left alone | verdict |
|---|---|---|---|---|---|---|---|---|---|
| dapsiwow-held-out | 63 | 0.537 | 0.721 | 0.059 to 0.311 | 4 → 3 | 19 → 24 | 9 → 8 | 0 → 2 | mistakes flagged: 11 vs 13 of 25 (at most 1 fewer) |
| el400-held-out | 42 | 0.765 | 0.781 | -0.069 to 0.104 | 5 → 2 | 9 → 10 | 5 → 5 | 1 → 1 | mistakes flagged: 7 vs 10 of 20 (at most 1 fewer) |
| eui-held-out | 4 | 0.750 | 0.500 | -0.500 to 0.000 | 0 → 0 | 1 → 1 | 1 → 0 | 0 → 0 | pass |
| fluentui-held-out | 1 | n/a | n/a | n/a | 0 → 0 | 1 → 1 | 0 → 0 | 0 → 0 | pass |
| fuselage-held-out | 5 | n/a | n/a | n/a | 0 → 0 | 0 → 0 | 0 → 0 | 0 → 0 | pass |
| gravity-uikit-held-out | 4 | n/a | n/a | n/a | 0 → 0 | 1 → 1 | 0 → 0 | 0 → 0 | pass |
| heartlines-held-out | 85 | 0.670 | 0.651 | -0.099 to 0.055 | 6 → 7 | 30 → 31 | 4 → 3 | 2 → 3 | pass |
| livingwitharthritis-held-out | 85 | 0.622 | 0.567 | -0.166 to 0.049 | 7 → 7 | 25 → 28 | 8 → 5 | 1 → 1 | mistakes flagged: 12 vs 15 of 20 (at most 1 fewer) |
| loyal-spark-held-out | 38 | 0.634 | 0.727 | -0.026 to 0.266 | 2 → 1 | 12 → 12 | 7 → 3 | 1 → 1 | mistakes flagged: 4 vs 9 of 11 (at most 1 fewer) |
| metabase-held-out | 4 | n/a | n/a | n/a | 0 → 0 | 3 → 3 | 0 → 0 | 0 → 0 | pass |
| milk-me-not-held-out | 60 | 0.681 | 0.692 | -0.099 to 0.138 | 2 → 2 | 12 → 12 | 6 → 4 | 1 → 4 | mistakes flagged: 6 vs 8 of 16 (at most 1 fewer) |
| porsche-held-out | 9 | n/a | n/a | n/a | 0 → 0 | 3 → 3 | 0 → 0 | 0 → 0 | pass |
| primer-brand-held-out | 13 | n/a | n/a | n/a | 0 → 0 | 2 → 2 | 0 → 0 | 0 → 0 | pass |
| primer-react-held-out | 13 | 0.818 | 0.955 | 0.000 to 0.364 | 2 → 2 | 3 → 3 | 0 → 0 | 0 → 0 | pass |
| primerate-held-out | 39 | 0.534 | 0.552 | -0.269 to 0.325 | 1 → 1 | 21 → 24 | 2 → 0 | 2 → 2 | mistakes flagged: 1 vs 3 of 9 (at most 1 fewer) |
| pronghorn-held-out | 17 | 0.735 | 0.853 | 0.000 to 0.294 | 0 → 0 | 5 → 5 | 1 → 1 | 0 → 0 | pass |
| retail-ui-held-out | 3 | n/a | n/a | n/a | 0 → 0 | 1 → 2 | 0 → 0 | 0 → 0 | pass |
| skilla-held-out | 8 | 0.214 | 0.214 | 0.000 to 0.000 | 0 → 0 | 0 → 0 | 0 → 0 | 0 → 0 | pass |
| spectrum-web-components-2nd-gen-held-out | 5 | 0.800 | 1.000 | 0.000 to 0.600 | 0 → 0 | 1 → 2 | 1 → 1 | 0 → 0 | pass |
| spectrum-web-components-held-out | 2 | n/a | n/a | n/a | 0 → 0 | 0 → 0 | 0 → 0 | 0 → 0 | pass |
| vkui-held-out | 4 | n/a | n/a | n/a | 0 → 0 | 0 → 0 | 0 → 0 | 0 → 0 | pass |

Cross-validation on the training data (variant all; whole operators or repositories held out): AUROC 0.658 (logistic), 0.663 (trees).

#### Unseen repositories (trees-all, trained on the other repositories; goal 0.935 on each)

| repository | regressions | intended | AUROC |
|---|---|---|---|
| dapsiwow | 129 | 230 | 0.663 |
| el400 | 101 | 130 | 0.734 |
| eui | 3 | 24 | 0.479 |
| fluentui | 0 | 13 | n/a |
| fuselage | 2 | 26 | 0.558 |
| gravity-uikit | 2 | 16 | 0.625 |
| heartlines | 172 | 297 | 0.654 |
| livingwitharthritis | 115 | 354 | 0.746 |
| loyal-spark | 60 | 152 | 0.688 |
| metabase | 1 | 28 | 0.286 |
| milk-me-not | 72 | 255 | 0.720 |
| porsche | 0 | 40 | n/a |
| primer-brand | 2 | 63 | 0.627 |
| primer-react | 13 | 80 | 0.682 |
| primerate | 48 | 127 | 0.616 |
| pronghorn | 23 | 73 | 0.766 |
| retail-ui | 5 | 17 | 0.577 |
| skilla | 12 | 51 | 0.652 |
| spectrum-web-components | 0 | 11 | n/a |
| spectrum-web-components-2nd-gen | 1 | 15 | 1.000 |
| vkui | 1 | 13 | 0.615 |

Mean 0.682, lowest 0.577: 0 of 11 repositories with 5 or more of each are at the goal.

**Keeping the current model**: trees-all did not pass the promotion gate: dapsiwow-held-out: mistakes flagged: 11 vs 13 of 25 (at most 1 fewer) / el400-held-out: mistakes flagged: 7 vs 10 of 20 (at most 1 fewer) / livingwitharthritis-held-out: mistakes flagged: 12 vs 15 of 20 (at most 1 fewer) / loyal-spark-held-out: mistakes flagged: 4 vs 9 of 11 (at most 1 fewer) / milk-me-not-held-out: mistakes flagged: 6 vs 8 of 16 (at most 1 fewer) / primerate-held-out: mistakes flagged: 1 vs 3 of 9 (at most 1 fewer).
