### uihash learn · round 428 · 2026-12-16 01:24 UTC

| repository | commits checked | this round | labelled regression | labelled intended | no evidence yet | no findings | failed |
|---|---|---|---|---|---|---|---|
| el400 | 337 | +0 | 101 | 92 | 7 | 137 | 6 |
| livingwitharthritis | 558 | +0 | 115 | 278 | 83 | 82 | 589 |
| milk-me-not | 906 | +0 | 72 | 211 | 280 | 343 | 6 |
| loyal-spark | 683 | +0 | 60 | 114 | 9 | 500 | 5 |
| pronghorn | 1249 | +0 | 23 | 57 | 0 | 1169 | 11 |
| skilla | 310 | +0 | 12 | 44 | 6 | 248 | 2 |
| primerate | 1624 | +0 | 48 | 109 | 24 | 1443 | 85 |
| heartlines | 2567 | +0 | 172 | 217 | 36 | 2142 | 2 |
| dapsiwow | 939 | +0 | 129 | 159 | 30 | 621 | 103 |
| primer-react | 208 | +0 | 13 | 74 | 7 | 114 | 0 |
| eui | 109 | +0 | 3 | 21 | 41 | 44 | 9 |
| primer-brand | 119 | +0 | 2 | 61 | 30 | 26 | 0 |
| siemens-ix | 0 | +0 | 0 | 0 | 0 | 0 | 109 |
| vkui | 79 | +0 | 1 | 13 | 13 | 52 | 11 |
| gravity-uikit | 79 | +0 | 2 | 14 | 24 | 39 | 22 |
| fuselage | 35 | +0 | 2 | 24 | 1 | 8 | 3 |
| retail-ui | 49 | +0 | 3 | 15 | 4 | 27 | 3 |
| fluentui | 47 | +0 | 0 | 13 | 0 | 34 | 24 |
| spectrum-web-components-2nd-gen | 54 | +0 | 1 | 14 | 12 | 27 | 2 |
| spectrum-web-components | 15 | +0 | 0 | 9 | 0 | 6 | 1 |
| metabase | 90 | +0 | 1 | 25 | 19 | 45 | 7 |
| porsche | 49 | +0 | 0 | 39 | 1 | 9 | 0 |

Held out of training and judged on: 69 regressions, 358 intended changes, 71 mixed. Trained on 1859 labelled commits, no synthetic PRs.

Candidates (mean PR-level AUROC on the held-out commits, and on unseen repositories): logistic-all 0.706, unseen 0.687; logistic-local 0.674, unseen 0.686; trees-all 0.692, unseen 0.693 (chosen).

#### Promotion gate: FAIL

| set | PRs | AUROC current | AUROC candidate | 95 % interval of the difference | regressions flagged | deliberate left alone | mixed: mistake flagged | mixed: deliberate left alone | verdict |
|---|---|---|---|---|---|---|---|---|---|
| dapsiwow-held-out | 63 | 0.537 | 0.713 | 0.053 to 0.303 | 4 → 3 | 19 → 23 | 9 → 7 | 0 → 2 | mistakes flagged: 10 vs 13 of 25 (at most 1 fewer) |
| el400-held-out | 42 | 0.765 | 0.790 | -0.061 to 0.114 | 5 → 2 | 9 → 10 | 5 → 5 | 1 → 1 | mistakes flagged: 7 vs 10 of 20 (at most 1 fewer) |
| eui-held-out | 4 | 0.750 | 0.500 | -0.500 to 0.000 | 0 → 0 | 1 → 1 | 1 → 0 | 0 → 0 | pass |
| fluentui-held-out | 1 | n/a | n/a | n/a | 0 → 0 | 1 → 1 | 0 → 0 | 0 → 0 | pass |
| fuselage-held-out | 5 | n/a | n/a | n/a | 0 → 0 | 0 → 0 | 0 → 0 | 0 → 0 | pass |
| gravity-uikit-held-out | 4 | n/a | n/a | n/a | 0 → 0 | 1 → 1 | 0 → 0 | 0 → 0 | pass |
| heartlines-held-out | 85 | 0.670 | 0.663 | -0.087 to 0.072 | 6 → 7 | 30 → 33 | 4 → 2 | 2 → 3 | pass |
| livingwitharthritis-held-out | 81 | 0.633 | 0.569 | -0.198 to 0.044 | 7 → 7 | 23 → 26 | 8 → 6 | 1 → 2 | mistakes flagged: 13 vs 15 of 20 (at most 1 fewer) |
| loyal-spark-held-out | 38 | 0.634 | 0.719 | -0.031 to 0.245 | 2 → 1 | 12 → 12 | 7 → 3 | 1 → 1 | mistakes flagged: 4 vs 9 of 11 (at most 1 fewer) |
| metabase-held-out | 3 | n/a | n/a | n/a | 0 → 0 | 2 → 2 | 0 → 0 | 0 → 0 | pass |
| milk-me-not-held-out | 60 | 0.681 | 0.711 | -0.083 to 0.154 | 2 → 2 | 12 → 12 | 6 → 4 | 1 → 4 | mistakes flagged: 6 vs 8 of 16 (at most 1 fewer) |
| porsche-held-out | 8 | n/a | n/a | n/a | 0 → 0 | 3 → 3 | 0 → 0 | 0 → 0 | pass |
| primer-brand-held-out | 13 | n/a | n/a | n/a | 0 → 0 | 2 → 2 | 0 → 0 | 0 → 0 | pass |
| primer-react-held-out | 13 | 0.818 | 0.955 | 0.000 to 0.364 | 2 → 2 | 3 → 3 | 0 → 0 | 0 → 0 | pass |
| primerate-held-out | 39 | 0.534 | 0.547 | -0.258 to 0.324 | 1 → 1 | 21 → 24 | 2 → 1 | 2 → 2 | pass |
| pronghorn-held-out | 17 | 0.735 | 0.853 | 0.000 to 0.294 | 0 → 0 | 5 → 5 | 1 → 1 | 0 → 0 | pass |
| retail-ui-held-out | 3 | n/a | n/a | n/a | 0 → 0 | 1 → 2 | 0 → 0 | 0 → 0 | pass |
| skilla-held-out | 8 | 0.214 | 0.286 | 0.000 to 0.375 | 0 → 0 | 0 → 0 | 0 → 0 | 0 → 0 | pass |
| spectrum-web-components-2nd-gen-held-out | 5 | 0.800 | 1.000 | 0.000 to 0.600 | 0 → 0 | 1 → 2 | 1 → 1 | 0 → 0 | pass |
| spectrum-web-components-held-out | 2 | n/a | n/a | n/a | 0 → 0 | 0 → 0 | 0 → 0 | 0 → 0 | pass |
| vkui-held-out | 4 | n/a | n/a | n/a | 0 → 0 | 0 → 0 | 0 → 0 | 0 → 0 | pass |

Cross-validation on the training data (variant all; whole operators or repositories held out): AUROC 0.657 (logistic), 0.652 (trees).

#### Unseen repositories (trees-all, trained on the other repositories; goal 0.935 on each)

| repository | regressions | intended | AUROC |
|---|---|---|---|
| dapsiwow | 129 | 230 | 0.660 |
| el400 | 101 | 130 | 0.728 |
| eui | 3 | 24 | 0.535 |
| fluentui | 0 | 13 | n/a |
| fuselage | 2 | 26 | 0.558 |
| gravity-uikit | 2 | 16 | 0.656 |
| heartlines | 172 | 295 | 0.656 |
| livingwitharthritis | 115 | 346 | 0.723 |
| loyal-spark | 60 | 152 | 0.687 |
| metabase | 1 | 26 | 0.269 |
| milk-me-not | 72 | 255 | 0.729 |
| porsche | 0 | 39 | n/a |
| primer-brand | 2 | 63 | 0.627 |
| primer-react | 13 | 78 | 0.707 |
| primerate | 48 | 127 | 0.619 |
| pronghorn | 23 | 73 | 0.763 |
| retail-ui | 3 | 16 | 0.698 |
| skilla | 12 | 51 | 0.657 |
| spectrum-web-components | 0 | 9 | n/a |
| spectrum-web-components-2nd-gen | 1 | 15 | 0.933 |
| vkui | 1 | 13 | 0.615 |

Mean 0.693, lowest 0.619: 0 of 10 repositories with 5 or more of each are at the goal.

**Keeping the current model**: trees-all did not pass the promotion gate: dapsiwow-held-out: mistakes flagged: 10 vs 13 of 25 (at most 1 fewer) / el400-held-out: mistakes flagged: 7 vs 10 of 20 (at most 1 fewer) / livingwitharthritis-held-out: mistakes flagged: 13 vs 15 of 20 (at most 1 fewer) / loyal-spark-held-out: mistakes flagged: 4 vs 9 of 11 (at most 1 fewer) / milk-me-not-held-out: mistakes flagged: 6 vs 8 of 16 (at most 1 fewer).
