# What verification caught on the Pygments index

Two deliberately wrong implementations passed all 65 original application cases in both repeats. The Dafny verifier rejected both. The release registry distinguished one of those two implementations from the correct index.

| Implementation | Dafny result | Missing aliases | Wrong rows among returned aliases | PyMdown failures / 59 | Sphinx failures / 5 | nbconvert failures / 1 |
|---|---|---:|---:|---:|---:|---:|
| Original | verified | 0 | 0 | 0 | 0 | 0 |
| Equivalent guard | verified | 0 | 0 | 0 | 0 | 0 |
| Retain the last matching row | proof failure | 0 | 0 | 0 | 0 | 0 |
| Keep just the first alias in each row | proof failure | 315 | 0 | 0 | 0 | 0 |
| Return row zero for every alias | proof failure | 0 | 896 | 3 | 1 | 1 |

The accepted contract requires the first row containing an alias. The last-match variant would return row 1 for two rows that both contain the same alias. Every one of the 897 aliases in the published 2.18.0 registry occurred once, so even comparing every shipped alias to the original lookup missed this error. The first-alias-only variant omitted 315 of the 897 shipped aliases; the three existing application workloads exercised enough of the correct subset to pass.

Both correctness controls verified, matched the complete registry and passed every native case. Dafny rejected all three wrong programs on loop invariants with no timeout or parsing error. Each rejected program was compiled separately with verification disabled to measure what running tests alone would have accepted. All 30 native processes had the expected original test identities, matched source origins and actual calls to the generated helper.

The investigator chose the variants after observing the original registry’s uniqueness. This establishes concrete differences in what the checks can detect. Estimating how often a model produces these errors requires naturally sampled candidates.


