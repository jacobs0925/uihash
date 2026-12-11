### uihash learn · round 400 · 2026-12-11 19:28 UTC

| repository | commits checked | this round | labelled regression | labelled intended | no evidence yet | no findings | failed |
|---|---|---|---|---|---|---|---|
| el400 | 337 | +0 | 101 | 92 | 7 | 137 | 6 |
| livingwitharthritis | 496 | +0 | 114 | 226 | 81 | 75 | 545 |
| milk-me-not | 906 | +0 | 72 | 211 | 280 | 343 | 6 |
| loyal-spark | 683 | +0 | 60 | 114 | 9 | 500 | 5 |
| pronghorn | 1249 | +0 | 23 | 57 | 0 | 1169 | 11 |
| skilla | 310 | +0 | 12 | 44 | 6 | 248 | 2 |
| primerate | 1624 | +0 | 48 | 109 | 24 | 1443 | 85 |
| heartlines | 2537 | +0 | 174 | 210 | 36 | 2117 | 2 |
| dapsiwow | 939 | +0 | 129 | 159 | 30 | 621 | 103 |
| primer-react | 204 | +0 | 13 | 73 | 7 | 111 | 0 |
| eui | 109 | +0 | 3 | 21 | 41 | 44 | 8 |
| primer-brand | 119 | +0 | 2 | 61 | 30 | 26 | 0 |
| siemens-ix | 0 | +0 | 0 | 0 | 0 | 0 | 108 |
| vkui | 79 | +0 | 1 | 13 | 13 | 52 | 9 |
| gravity-uikit | 79 | +0 | 2 | 14 | 24 | 39 | 20 |
| fuselage | 35 | +0 | 2 | 24 | 1 | 8 | 3 |
| retail-ui | 49 | +0 | 3 | 15 | 4 | 27 | 3 |
| fluentui | 47 | +0 | 0 | 13 | 0 | 34 | 23 |
| spectrum-web-components-2nd-gen | 54 | +0 | 1 | 14 | 12 | 27 | 2 |
| spectrum-web-components | 14 | +0 | 0 | 9 | 0 | 5 | 1 |
| metabase | 89 | +0 | 1 | 25 | 19 | 44 | 6 |
| porsche | 49 | +0 | 0 | 39 | 1 | 9 | 0 |

Held out of training and judged on: 69 regressions, 344 intended changes, 71 mixed. Trained on 1814 labelled commits, no synthetic PRs.

Candidates (mean PR-level AUROC on the held-out commits, and on unseen repositories): logistic-all 0.705, unseen 0.693 (chosen); logistic-local 0.678, unseen 0.692; trees-all 0.686, unseen 0.693.

#### Promotion gate: FAIL

| set | PRs | AUROC current | AUROC candidate | 95 % interval of the difference | regressions flagged | deliberate left alone | mixed: mistake flagged | mixed: deliberate left alone | verdict |
|---|---|---|---|---|---|---|---|---|---|
| dapsiwow-held-out | 63 | 0.537 | 0.712 | 0.060 to 0.290 | 4 → 3 | 19 → 24 | 9 → 6 | 0 → 2 | mistakes flagged: 9 vs 13 of 25 (at most 1 fewer) |
| el400-held-out | 42 | 0.765 | 0.712 | -0.138 to 0.019 | 5 → 0 | 9 → 10 | 5 → 3 | 1 → 2 | mistakes flagged: 3 vs 10 of 20 (at most 1 fewer) |
| eui-held-out | 4 | 0.750 | 0.750 | 0.000 to 0.000 | 0 → 0 | 1 → 1 | 1 → 0 | 0 → 0 | pass |
| fluentui-held-out | 1 | n/a | n/a | n/a | 0 → 0 | 1 → 1 | 0 → 0 | 0 → 0 | pass |
| fuselage-held-out | 5 | n/a | n/a | n/a | 0 → 0 | 0 → 0 | 0 → 0 | 0 → 0 | pass |
| gravity-uikit-held-out | 4 | n/a | n/a | n/a | 0 → 0 | 1 → 1 | 0 → 0 | 0 → 0 | pass |
| heartlines-held-out | 83 | 0.673 | 0.678 | -0.082 to 0.079 | 6 → 6 | 29 → 33 | 4 → 2 | 2 → 4 | mistakes flagged: 8 vs 10 of 31 (at most 1 fewer) |
| livingwitharthritis-held-out | 69 | 0.634 | 0.603 | -0.120 to 0.056 | 7 → 7 | 17 → 20 | 8 → 4 | 1 → 2 | mistakes flagged: 11 vs 15 of 20 (at most 1 fewer) |
| loyal-spark-held-out | 38 | 0.634 | 0.738 | 0.002 to 0.255 | 2 → 1 | 12 → 12 | 7 → 2 | 1 → 2 | mistakes flagged: 3 vs 9 of 11 (at most 1 fewer) |
| metabase-held-out | 3 | n/a | n/a | n/a | 0 → 0 | 2 → 2 | 0 → 0 | 0 → 0 | pass |
| milk-me-not-held-out | 60 | 0.681 | 0.702 | -0.092 to 0.140 | 2 → 2 | 12 → 12 | 6 → 4 | 1 → 4 | mistakes flagged: 6 vs 8 of 16 (at most 1 fewer) |
| porsche-held-out | 8 | n/a | n/a | n/a | 0 → 0 | 3 → 3 | 0 → 0 | 0 → 0 | pass |
| primer-brand-held-out | 13 | n/a | n/a | n/a | 0 → 0 | 2 → 2 | 0 → 0 | 0 → 0 | pass |
| primer-react-held-out | 13 | 0.818 | 0.818 | -0.417 to 0.364 | 2 → 2 | 3 → 3 | 0 → 0 | 0 → 0 | pass |
| primerate-held-out | 39 | 0.534 | 0.627 | -0.201 to 0.424 | 1 → 1 | 21 → 24 | 2 → 0 | 2 → 2 | mistakes flagged: 1 vs 3 of 9 (at most 1 fewer) |
| pronghorn-held-out | 17 | 0.735 | 0.912 | 0.000 to 0.471 | 0 → 0 | 5 → 5 | 1 → 1 | 0 → 0 | pass |
| retail-ui-held-out | 3 | n/a | n/a | n/a | 0 → 0 | 1 → 2 | 0 → 0 | 0 → 0 | pass |
| skilla-held-out | 8 | 0.214 | 0.214 | 0.000 to 0.000 | 0 → 0 | 0 → 0 | 0 → 0 | 0 → 0 | pass |
| spectrum-web-components-2nd-gen-held-out | 5 | 0.800 | 1.000 | 0.000 to 0.600 | 0 → 0 | 1 → 3 | 1 → 1 | 0 → 0 | pass |
| spectrum-web-components-held-out | 2 | n/a | n/a | n/a | 0 → 0 | 0 → 0 | 0 → 0 | 0 → 0 | pass |
| vkui-held-out | 4 | n/a | n/a | n/a | 0 → 0 | 0 → 0 | 0 → 0 | 0 → 0 | pass |

Cross-validation on the training data (variant all; whole operators or repositories held out): AUROC 0.665 (logistic), 0.663 (trees).

#### Unseen repositories (logistic-all, trained on the other repositories; goal 0.935 on each)

| repository | regressions | intended | AUROC |
|---|---|---|---|
| dapsiwow | 129 | 230 | 0.661 |
| el400 | 101 | 130 | 0.737 |
| eui | 3 | 24 | 0.576 |
| fluentui | 0 | 13 | n/a |
| fuselage | 2 | 26 | 0.481 |
| gravity-uikit | 2 | 16 | 0.688 |
| heartlines | 174 | 290 | 0.665 |
| livingwitharthritis | 114 | 293 | 0.729 |
| loyal-spark | 60 | 152 | 0.691 |
| metabase | 1 | 26 | 0.538 |
| milk-me-not | 72 | 255 | 0.720 |
| porsche | 0 | 39 | n/a |
| primer-brand | 2 | 63 | 0.659 |
| primer-react | 13 | 77 | 0.738 |
| primerate | 48 | 127 | 0.628 |
| pronghorn | 23 | 73 | 0.736 |
| retail-ui | 3 | 16 | 0.625 |
| skilla | 12 | 51 | 0.624 |
| spectrum-web-components | 0 | 9 | n/a |
| spectrum-web-components-2nd-gen | 1 | 15 | 0.933 |
| vkui | 1 | 13 | 0.615 |

Mean 0.693, lowest 0.624: 0 of 10 repositories with 5 or more of each are at the goal.

**Keeping the current model**: logistic-all did not pass the promotion gate: dapsiwow-held-out: mistakes flagged: 9 vs 13 of 25 (at most 1 fewer) / el400-held-out: mistakes flagged: 3 vs 10 of 20 (at most 1 fewer) / heartlines-held-out: mistakes flagged: 8 vs 10 of 31 (at most 1 fewer) / livingwitharthritis-held-out: mistakes flagged: 11 vs 15 of 20 (at most 1 fewer) / loyal-spark-held-out: mistakes flagged: 3 vs 9 of 11 (at most 1 fewer) / milk-me-not-held-out: mistakes flagged: 6 vs 8 of 16 (at most 1 fewer) / primerate-held-out: mistakes flagged: 1 vs 3 of 9 (at most 1 fewer).
