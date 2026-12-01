# What did it cost the verifier to check the same adapted proof?

The deeper repository required a median **+4.14% more verifier work at seed 0**, giving each of the six mathematical tasks equal weight. The direction held across the four seeds at the task-median level. Individual programs and tasks varied, including reversals. Every resource count comes from the complete dependency closure of a proof that initially verified in both structures.

| Solver seed | Source and adapted both pass | Distinct paired programs | Tasks with higher / equal / lower deep median | Median deep vs shallow work across tasks | Lowest to highest task median |
| ---: | ---: | ---: | ---: | ---: | --- |
| 0 | 30/30 | 29 | 6 / 0 / 0 | +4.14% | +1.42% to +12.13% |
| 13 | 30/30 | 29 | 5 / 0 / 1 | +4.16% | -1.28% to +7.16% |
| 37 | 30/30 | 29 | 5 / 0 / 1 | +3.15% | -0.31% to +11.33% |
| 101 | 29/30 | 28 | 6 / 0 / 0 | +3.29% | +0.72% to +35.57% |

| Underlying task | Distinct pairs at seed 0 | Seed 0 median (individual range) | Seed 13 median | Seed 37 median | Seed 101 median |
| --- | ---: | ---: | ---: | ---: | ---: |
| Normalized Bézout witness | 4 | +12.13% (+9.51% to +14.48%) | +7.16% | +2.10% | +0.72% |
| Radix borrow | 3 | +4.07% (-3.62% to +4.27%) | +4.12% | +2.21% | +4.81% |
| Sequence inventory | 7 | +2.39% (-8.02% to +4.61%) | +1.18% | -0.31% | +0.82% |
| Anchored parity path | 4 | +4.20% (+1.97% to +7.36%) | +4.20% | +4.21% | +4.20% |
| Quadratic polarization | 7 | +12.04% (+4.45% to +73.84%) | +5.12% | +11.33% | +35.57% |
| Sequence-splice inverse | 4 | +1.42% (+0.46% to +1.99%) | -1.28% | +4.09% | +2.38% |

At seed 0, the 30 source answers generated 29 distinct matched shallow/deep program pairs across the six mathematical problems. All 30 local source-diagonal replays reproduced the earlier local receipt’s resource count in **every named verification batch**. The table below reports the actual direction of the source answer and its opposite-depth adaptation. Each change is computed within an answer before taking its median.

| Source to adapted | Seed 0 successful pairs | Median source resources | Median adapted resources | Median paired change | Paired change range |
| --- | ---: | ---: | ---: | ---: | --- |
| Shallow to deep | 15 | 90,066 | 106,019 | +4.61% | -8.02% to +73.84% |
| Deep to shallow | 15 | 111,523 | 97,860 | -3.20% | -20.51% to +3.75% |

At seed 101, the direct Qwen answer originally generated on deep, separate Bézout exhausted its original resource limit. Its adapted shallow counterpart passed. The earlier supplied reference also exhausted the limit on that deep structure at seed 101. This one source-side failure removes the pair from that seed’s cost-ratio denominator, while remaining visible in its 29/30 joint-success count. All 30 adapted target assignments passed at all four seeds. [Earlier model and reference sensitivity](../../structure-model-proof-seeds-001/STRUCTURE-RESULTS.md)

The unit is Dafny’s reported solver resources, summed across each named verification obligation in the whole repository. The depth change moves a readiness requirement from inside a shallow facade into an explicit caller-side lemma step. The measure therefore combines the changed proof code, imports and supporting verifier obligations. The 30 pairs were selected for successful transfer at seed 0. Models, four seeds and multiple programs on one mathematical task supply repeated measurements. These results describe those six tasks and this specific API design. Wall-clock speed and generalization to other repositories require separate measurements.

 · · [Proof success and API changes](../RESULTS.md)
