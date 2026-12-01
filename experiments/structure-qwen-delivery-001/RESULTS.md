# Direct answers changed Qwen's proof delivery under the same budget

Qwen3.8-27B verified 18/24 whole repositories in direct-answer mode and 2/24 in medium-reasoning mode. All 24 direct answers reached the format checker and passed it. Its six unsuccessful whole repositories reached Dafny and failed proof. In medium mode 22/24 attempts consumed the output allowance before a final answer appeared. Neither mode had a missing scored slot. Both verified all six separate calibration and confirmation slots.

| Same 24 scored slots | Direct answer | Medium reasoning |
| --- | ---: | ---: |
| Spec A verified | 19/24 | 2/24 |
| Spec B verified | 18/24 | 2/24 |
| Both client scores combined | 37/48 | 4/48 |
| Whole repository verified | 18/24 | 2/24 |
| Final answer correctly formatted | 24/24 | 2/24 |
| Output cap reached without a final answer | 0/24 | 22/24 |
| Whole-repository native proof failure | 6/24 | 0/24 |
| Total generated output tokens | 2,294 | 36,555 |
| Median output tokens | 51.5 | 1,536 |

| Underlying mathematical task | Direct whole repos / 4 | Medium whole repos / 4 |
| --- | ---: | ---: |
| Bézout identity | 4 | 0 |
| Borrow | 3 | 0 |
| Sequence inventory after overwrite | 3 | 0 |
| Parity path | 4 | 0 |
| Polarization | 4 | 2 |
| Splice inverse | 0 | 0 |

Two paired slots verified in both configurations, 16 in direct mode alone and six in neither. Direct mode improved the aggregate whole-repository rate by 66.7 percentage points and improved five of six underlying task totals. The original medium run and the fresh medium run matched in all 24 whole-repository decisions and all 24 output-token counts. Its output count includes all generated tokens before the final answer.

The modes used the same frozen prompts, random seed within pair, BF16 checkpoint, A100 GPU, sampling parameters, 1,536-token limit and 180-second limit. Pair and mode order were fixed before inference and interleaved on the same loaded model. The direct template disables thinking. This tests a delivery policy under a tight budget on six previously studied tasks, with four correlated structures each. The earlier Opus result on these exact slots was 20/48 specs and 10/24 whole repositories with 10,990 tokens. Its generation was a separate run. A deterministic rule subsequently passed 40/48 specs and 20/24 whole repositories. These results make the chosen interface and output policy consequential for model comparisons.

Cannon inference job 64808297 completed in 52 minutes 1 second. Native scoring job 64808298 completed in 4 minutes 1 second. The 60 response and native receipts, the positive/negative/one-spec controls, the remote row hash and the frozen code hashes were checked after retrieval. ·
