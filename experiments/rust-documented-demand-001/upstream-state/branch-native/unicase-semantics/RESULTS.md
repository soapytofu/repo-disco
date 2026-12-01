# Unicase’s complete public comparator on the dated branch

Across 6,817,376 directed comparisons per implementation, the generated consumer-A comparator disagreed with the original on 0; the library-only comparator disagreed on 0. Both repetitions returned identical complete aggregates. The formal rerun had admitted the consumer-A helper and failed the library-only helper. This check exercised the complete native comparators.

The corpus visited all 1,112,064 valid Unicode scalar values. The branch’s folding map changed 1,606 scalars. The three scalar templates compared each to its full fold, an empty string and the extended fold. Four templates tested each nonidentity mapping after equivalent ASCII prefixes of ten lengths. The ASCII grid contained all 8,256 unordered pairs, including identity pairs. Every assigned pair was run in both directions. Generated, repeated or reversed comparisons remain correlated.

| Comparator | Forward mismatches | Reverse mismatches | Pairs yielding asymmetric answers |
| --- | ---: | ---: | ---: |
| Clean branch versus expected | 0 | 0 | 0 |
| Library-only versus clean | 0 | 0 | 0 |
| Consumer-A versus clean | 0 | 0 | 0 |
| ASCII-only control versus clean | 17,380 | 17,380 | 0 |
| Premature-accept control versus clean | 43,542 | 43,542 | 0 |
| Always-false control versus clean | 1,128,278 | 1,128,278 | 0 |

The clean comparison shares the upstream folding data with the corpus generator. These results bound discrepancies on the registered inputs and provide no estimate of arbitrary string-pair equivalence, workload frequency or downstream benefit.
