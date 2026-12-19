### uihash learn · round 450 · 2026-12-19 01:20 UTC

| repository | commits checked | this round | labelled regression | labelled intended | no evidence yet | no findings | failed |
|---|---|---|---|---|---|---|---|
| el400 | 337 | +0 | 101 | 92 | 7 | 137 | 6 |
| livingwitharthritis | 570 | +0 | 115 | 286 | 83 | 86 | 623 |
| milk-me-not | 906 | +0 | 72 | 211 | 280 | 343 | 6 |
| loyal-spark | 683 | +0 | 60 | 114 | 9 | 500 | 5 |
| pronghorn | 1249 | +0 | 23 | 57 | 0 | 1169 | 11 |
| skilla | 310 | +0 | 12 | 44 | 6 | 248 | 2 |
| primerate | 1624 | +0 | 48 | 109 | 24 | 1443 | 85 |
| heartlines | 2569 | +0 | 172 | 217 | 37 | 2143 | 2 |
| dapsiwow | 939 | +0 | 129 | 159 | 30 | 621 | 103 |
| primer-react | 215 | +0 | 13 | 76 | 9 | 117 | 0 |
| eui | 109 | +0 | 3 | 21 | 41 | 44 | 10 |
| primer-brand | 121 | +0 | 2 | 61 | 32 | 26 | 0 |
| siemens-ix | 0 | +0 | 0 | 0 | 0 | 0 | 111 |
| vkui | 79 | +0 | 1 | 13 | 13 | 52 | 12 |
| gravity-uikit | 79 | +0 | 2 | 14 | 24 | 39 | 22 |
| fuselage | 35 | +0 | 2 | 24 | 1 | 8 | 3 |
| retail-ui | 57 | +0 | 5 | 14 | 11 | 27 | 3 |
| fluentui | 47 | +0 | 0 | 13 | 0 | 34 | 24 |
| spectrum-web-components-2nd-gen | 54 | +0 | 1 | 14 | 12 | 27 | 2 |
| spectrum-web-components | 18 | +0 | 0 | 11 | 0 | 7 | 1 |
| metabase | 92 | +0 | 1 | 27 | 19 | 45 | 7 |
| porsche | 51 | +0 | 0 | 40 | 1 | 10 | 0 |

Held out of training and judged on: 69 regressions, 364 intended changes, 71 mixed. Trained on 1869 labelled commits, no synthetic PRs.

Candidates (mean PR-level AUROC on the held-out commits, and on unseen repositories): logistic-all 0.682, unseen 0.677 (chosen); logistic-local 0.675, unseen 0.672; trees-all 0.679, unseen 0.677.

#### Promotion gate: FAIL

| set | PRs | AUROC current | AUROC candidate | 95 % interval of the difference | regressions flagged | deliberate left alone | mixed: mistake flagged | mixed: deliberate left alone | verdict |
|---|---|---|---|---|---|---|---|---|---|
| dapsiwow-held-out | 63 | 0.537 | 0.708 | 0.060 to 0.289 | 4 → 3 | 19 → 22 | 9 → 7 | 0 → 2 | mistakes flagged: 10 vs 13 of 25 (at most 1 fewer) |
| el400-held-out | 42 | 0.765 | 0.750 | -0.092 to 0.062 | 5 → 0 | 9 → 10 | 5 → 4 | 1 → 2 | mistakes flagged: 4 vs 10 of 20 (at most 1 fewer) |
| eui-held-out | 4 | 0.750 | 0.500 | -0.500 to 0.000 | 0 → 0 | 1 → 1 | 1 → 0 | 0 → 0 | pass |
| fluentui-held-out | 1 | n/a | n/a | n/a | 0 → 0 | 1 → 1 | 0 → 0 | 0 → 0 | pass |
| fuselage-held-out | 5 | n/a | n/a | n/a | 0 → 0 | 0 → 0 | 0 → 0 | 0 → 0 | pass |
| gravity-uikit-held-out | 4 | n/a | n/a | n/a | 0 → 0 | 1 → 1 | 0 → 0 | 0 → 0 | pass |
| heartlines-held-out | 85 | 0.670 | 0.673 | -0.077 to 0.074 | 6 → 7 | 30 → 31 | 4 → 3 | 2 → 3 | pass |
| livingwitharthritis-held-out | 85 | 0.622 | 0.585 | -0.124 to 0.051 | 7 → 7 | 25 → 28 | 8 → 4 | 1 → 2 | mistakes flagged: 11 vs 15 of 20 (at most 1 fewer) |
| loyal-spark-held-out | 38 | 0.634 | 0.730 | -0.006 to 0.247 | 2 → 1 | 12 → 12 | 7 → 3 | 1 → 2 | mistakes flagged: 4 vs 9 of 11 (at most 1 fewer) |
| metabase-held-out | 4 | n/a | n/a | n/a | 0 → 0 | 3 → 3 | 0 → 0 | 0 → 0 | pass |
| milk-me-not-held-out | 60 | 0.681 | 0.698 | -0.097 to 0.137 | 2 → 2 | 12 → 12 | 6 → 4 | 1 → 4 | mistakes flagged: 6 vs 8 of 16 (at most 1 fewer) |
| porsche-held-out | 9 | n/a | n/a | n/a | 0 → 0 | 3 → 3 | 0 → 0 | 0 → 0 | pass |
| primer-brand-held-out | 13 | n/a | n/a | n/a | 0 → 0 | 2 → 2 | 0 → 0 | 0 → 0 | pass |
| primer-react-held-out | 13 | 0.818 | 0.818 | -0.417 to 0.364 | 2 → 2 | 3 → 3 | 0 → 0 | 0 → 0 | pass |
| primerate-held-out | 39 | 0.534 | 0.621 | -0.170 to 0.381 | 1 → 1 | 21 → 24 | 2 → 0 | 2 → 2 | mistakes flagged: 1 vs 3 of 9 (at most 1 fewer) |
| pronghorn-held-out | 17 | 0.735 | 0.882 | 0.000 to 0.412 | 0 → 0 | 5 → 5 | 1 → 1 | 0 → 0 | pass |
| retail-ui-held-out | 3 | n/a | n/a | n/a | 0 → 0 | 1 → 2 | 0 → 0 | 0 → 0 | pass |
| skilla-held-out | 8 | 0.214 | 0.214 | 0.000 to 0.000 | 0 → 0 | 0 → 0 | 0 → 0 | 0 → 0 | pass |
| spectrum-web-components-2nd-gen-held-out | 5 | 0.800 | 1.000 | 0.000 to 0.600 | 0 → 0 | 1 → 3 | 1 → 1 | 0 → 0 | pass |
| spectrum-web-components-held-out | 2 | n/a | n/a | n/a | 0 → 0 | 0 → 0 | 0 → 0 | 0 → 0 | pass |
| vkui-held-out | 4 | n/a | n/a | n/a | 0 → 0 | 0 → 0 | 0 → 0 | 0 → 0 | pass |

Cross-validation on the training data (variant all; whole operators or repositories held out): AUROC 0.653 (logistic), 0.650 (trees).

#### Unseen repositories (logistic-all, trained on the other repositories; goal 0.935 on each)

| repository | regressions | intended | AUROC |
|---|---|---|---|
| dapsiwow | 129 | 230 | 0.655 |
| el400 | 101 | 130 | 0.734 |
| eui | 3 | 24 | 0.576 |
| fluentui | 0 | 13 | n/a |
| fuselage | 2 | 26 | 0.500 |
| gravity-uikit | 2 | 16 | 0.688 |
| heartlines | 172 | 295 | 0.659 |
| livingwitharthritis | 115 | 354 | 0.722 |
| loyal-spark | 60 | 152 | 0.686 |
| metabase | 1 | 28 | 0.571 |
| milk-me-not | 72 | 255 | 0.728 |
| porsche | 0 | 40 | n/a |
| primer-brand | 2 | 63 | 0.706 |
| primer-react | 13 | 80 | 0.731 |
| primerate | 48 | 127 | 0.629 |
| pronghorn | 23 | 73 | 0.734 |
| retail-ui | 5 | 17 | 0.541 |
| skilla | 12 | 51 | 0.632 |
| spectrum-web-components | 0 | 11 | n/a |
| spectrum-web-components-2nd-gen | 1 | 15 | 1.000 |
| vkui | 1 | 13 | 0.615 |

Mean 0.677, lowest 0.541: 0 of 11 repositories with 5 or more of each are at the goal.

**Keeping the current model**: logistic-all did not pass the promotion gate: dapsiwow-held-out: mistakes flagged: 10 vs 13 of 25 (at most 1 fewer) / el400-held-out: mistakes flagged: 4 vs 10 of 20 (at most 1 fewer) / livingwitharthritis-held-out: mistakes flagged: 11 vs 15 of 20 (at most 1 fewer) / loyal-spark-held-out: mistakes flagged: 4 vs 9 of 11 (at most 1 fewer) / milk-me-not-held-out: mistakes flagged: 6 vs 8 of 16 (at most 1 fewer) / primerate-held-out: mistakes flagged: 1 vs 3 of 9 (at most 1 fewer).
