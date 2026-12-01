# Can the same model-written proof survive a change in repository structure?

**No delivered proof verified after a depth change on these six tasks.** Swapping depth while holding sharing fixed yielded zero passes for each client and for the whole repository across 36 answers. Thirty of those answers had verified the whole repository in their original structure. Changing only sharing preserved all 15 previously successful separate→shared proofs for which A could be reused. The reverse transfer lacked an independent B body. Each answer contributes once per type of structural change.

| Source model or mode | Change to target | Spec A | Spec B | Whole repository | Whole still passing / originally passing |
| --- | --- | ---: | ---: | ---: | ---: |
| Opus 5.5 | Same structure | 10/10 | 10/10 | 10/10 | 10/10 |
| Opus 5.5 | Depth only | 0/10 | 0/10 | 0/10 | 0/10 |
| Opus 5.5 | Sharing only | 10/10 | 5/5 | 5/5 | 5/5 |
| Opus 5.5 | Both factors | 0/10 | 0/5 | 0/5 | 0/5 |
| Qwen direct | Same structure | 19/24 | 18/24 | 18/24 | 18/18 |
| Qwen direct | Depth only | 0/24 | 0/24 | 0/24 | 0/18 |
| Qwen direct | Sharing only | 19/24 | 10/12 | 10/12 | 9/9 |
| Qwen direct | Both factors | 0/24 | 0/12 | 0/12 | 0/9 |
| Qwen reasoning | Same structure | 2/2 | 2/2 | 2/2 | 2/2 |
| Qwen reasoning | Depth only | 0/2 | 0/2 | 0/2 | 0/2 |
| Qwen reasoning | Sharing only | 2/2 | 1/1 | 1/1 | 1/1 |
| Qwen reasoning | Both factors | 0/2 | 0/1 | 0/1 | 0/1 |

The first three ratios use all label-compatible, native-tested placements for the relevant endpoint, including those rejected by the target’s name resolver. The last column follows the same previously successful proof through the change, limiting the denominator to target placements with all required body labels. Each row has 24 assigned source/target pairs when undelivered answers and missing labels are retained. The numerators above can also be read over 24 for this all-assigned measure.

## What failed when the structure changed

- **Shallow to deep, with sharing fixed.** Of 19 native whole-repository checks, 0 passed, 0 failed on an unavailable target API, and 19 failed proof. 18 proof failures reported a callee precondition. These counts pool delivered answers descriptively across the three model conditions. The same tasks and some proof bodies recur.
- **Deep to shallow, with sharing fixed.** Of 17 native whole-repository checks, 0 passed, 17 failed on an unavailable target API, and 0 failed proof. 0 proof failures reported a callee precondition. These counts pool delivered answers descriptively across the three model conditions. The same tasks and some proof bodies recur.
- **Separate to shared, with depth fixed.** Of 18 native placements, 16 passed. The original B proof was unused because the target already contains B’s specialization of A. The counts were 15 pass→pass, 0 pass→fail, 1 fail→pass and 2 fail→fail.
- **Shared to separate, with depth fixed.** All 18 delivered A-only answers lacked the target’s independently editable B proof. Their A closures verified in 15/18 native checks. B and whole-repository verification were undefined for these transfers.

The untouched response text passed the target’s original format-and-scope checker on 0/72 cross-sharing placements. The projected results above explicitly transfer labeled bodies. Exact label-set comparisons cover only unchanged sharing. No individual proof statement was edited.

## Source coverage and audit

| Model or mode | Source slots | Passed original format and scope | No final answer | Nonempty format error | Distinct labeled answer maps | Distinct body strings |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Opus 5.5 | 24 | 10 | 12 | 2 | 10 | 15 |
| Qwen direct | 24 | 24 | 0 | 0 | 24 | 31 |
| Qwen reasoning | 24 | 2 | 22 | 0 | 2 | 2 |

All 216 unchanged-structure endpoint dispositions matched the archive. The 72 archived source answers produced 288 ordered placements and 864 endpoint rows. There were 360 executable closure placements, represented by 246 unique entry-plus-transitive-source hashes. Across the three conditions the original accepted submissions contain 35 distinct labeled answer maps and 47 distinct extracted body strings. Of those distinct native checks, 105 verified, 83 failed proof and 58 failed during name resolution. All completed within the registered process and solver budgets.

All comparisons reuse the same mathematical tasks, claims, frozen scaffolds and previously generated answers. No model generated additional tokens. Source-to-target direction changes the available names, preconditions or required number of proof bodies. These results establish the extent of literal portability on this corpus. Measuring adaptation would require giving the model the changed interface, and generalization would require fresh independent problems.

 ·
