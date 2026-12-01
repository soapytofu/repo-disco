# Where sharing changes reference-proof verification cost

Across the twelve tasks, both depth settings and four verifier seeds, **all 95 complete comparisons gave exactly the same resource count to every verification batch outside HelperB**. The shared and separate repositories emitted the same named batches in every complete comparison. The entire observed difference came from the cost of proving the second helper, which either rebuilt its proof or called the first one. In each of the 24 unique task/depth source pairs, HelperB.dfy was the only changed file.

| Mathematical cohort | Passing matched variants and seeds | Shared version used fewer units | Mean whole-repository saving | Portion from HelperB | Portion from all other batches |
| --- | ---: | ---: | ---: | ---: | ---: |
| First six tasks | 47/48 | 43/47 | 12.60% | 12.60 percentage points | 0.00 percentage points |
| Six public-source-based tasks | 48/48 | 48/48 | 4.02% | 4.02 percentage points | 0.00 percentage points |

First compute the relative changes against each separate version's whole-repository cost. Then average within each mathematical task and give the six tasks equal weight. Those means are different summaries from the earlier per-seed medians. In the one incomplete comparison, separate deep Bézout exhausted the solver resource allowance at seed 101 while its shared version passed. In the four completed comparisons where sharing increased total cost, the increase also arose entirely in HelperB.

This isolates the effect of proof reuse in the controlled reference scaffold. The twelve tasks, 95 matched seed/structure observations and 1,020 compared batch totals refer to different units of analysis. No model answer or new model generation enters this calculation. [Earlier verification and solver seeds](../../structure-reference-seeds-001/RESULTS.md)

## Which obligations change with repository depth?

In the follow-up analysis, all 95 passing deep–shallow comparisons also had identical named obligations and exactly equal costs in every batch outside the edited helpers. When the second proof reused the first, only HelperA changed, and HelperB's cost stayed identical at both depths in every completed comparison. In the separate condition both helper files changed.

| Cohort | Complete depth pairs | Deeper version used more units | Mean whole change | HelperA contribution | HelperB contribution | All other batches |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| First six tasks | 47/48 | 36/47 | +5.02% | +3.26 percentage points | +1.75 percentage points | 0.00 percentage points |
| Source-based six tasks | 48/48 | 37/48 | +3.78% | +2.93 percentage points | +0.86 percentage points | 0.00 percentage points |

All percentages use the shallow whole-repository cost as the denominator within a pair and give each mathematical task equal weight. Rounding can affect the sum of displayed contributions. These benchmark results measure work in the proof methods that the structural manipulation changes. The unchanged downstream methods contributed zero change in both cohorts at these four seeds.
