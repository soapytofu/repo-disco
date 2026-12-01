# Real hashmap comparisons at an alternative call site

The helper at the model's original location had **0 and 0 entries** on the two complete case_insensitive_hashmap test runs. In this subsequent diagnostic, a value-preserving observer applied that unchanged helper to the arguments passed to the branch’s existing wrapped-key equality method. The method continued to return the result of its original match expression. All 32 original consumer tests matched the clean branch and intact model patch on both runs. [Original placement](../RESULTS.md)

| Observed at the wrapped-key equality method | Run 1 | Run 2 |
| --- | ---: | ---: |
| Comparisons | 27 | 28 |
| Nonzero common ASCII prefix | 27 | 27 |
| Common prefix covered both entire inputs | 27 | 27 |
| Entire inputs matched and were nonempty | 27 | 27 |
| Original named tests with a positive comparison | 16 | 16 |

The same 16 named cases had exercised the prior trait-entry observer. One additional comparison in `tests::partial_eq` had zero common prefix on run 2. Four known comparisons calibrated the categories, and both empty-test starts produced zero counts. The result identifies an opportunity to place the helper where these inputs occur. Application adoption and a speed change would require a separately implemented and measured change.
