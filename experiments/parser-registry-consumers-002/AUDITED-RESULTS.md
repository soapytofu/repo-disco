# Two more real applications exercised the verified parser choice

The same two frozen docstring-parser integrations ran inside two additional real applications. Each integration preserved the original parse and every registered test in both applications. Replacing the comparison rule with a deliberately wrong return broke 15 of the 18 previously passing CycloneDX editor-validator tests (19 collected, one skipped) twice for each integration. The same intervention broke zero of ten original tempren tests even though 20 parsed values changed.

| Original workload | Tests | AUTO parses per run | Compiled comparator calls per intact patch per run | Tests that failed when the last candidate always won | Tests that failed when only tie handling changed |
| --- | ---: | ---: | ---: | ---: | ---: |
| CycloneDX editor-validator | 19 | 448 | 1,792 | 15 | 0 |
| tempren | 10 | 20 | 80 | 0 | 0 |

CycloneDX exercised AUTO parsing in 15 tests. All 15 failed under the always-take-latest intervention and passed with both intact features and neutral controls. The failure set and its intersection with cases with a changed compiled return were identical across repeats. Changing tie handling alone changed 420 aligned parse values without failing an assertion. In tempren, seven tests exercised AUTO parsing and 20 aligned values changed under either intervention. All ten tests still passed.

Neither patch reached the preregistered memory threshold of a reduction of at least 1,024 bytes and 5% in each of five blocks. The median paired change in the largest affected CycloneDX case was −1,499 bytes for one patch and −1,415 for the other, about 0.25% and 0.23%. The tempren change was −448 bytes for both. These workloads add two independent application implementations evaluated against the same prior selection. They add zero new model decisions. The counterfactual establishes dependence on the selected parse. The released parser already passed the original tests.

The two applications qualified in a separately recorded environment recovery. The raw ledger includes the earlier source and environment losses. Each application contributed 72 registered observations across semantic interventions, memory blocks and timings, plus two staged baseline checks. The analysis authenticated each native observation, compared the two exact failure sets and retained the intact and neutral controls.


A 42,439-byte offline packet reconstructs every affected case, changed return and the five memory comparisons from anonymized observations. A clean extraction reproduced the exact failure identities for both arms in both repetitions and retained the original skipped case.
