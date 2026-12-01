# How large would a prospective test of the value of consumer context need to be?

The observed panel had 26 determinate end-to-end library pairs, with one unshared execution for each condition. A future study seeking to detect a 10-percentage-point advantage would need **122 independent, fully scored library pairs** for 80% power if 15% of all pairs were discordant. Under that assumption, 12.5% favor the consumer-informed arm and 2.5% favor the library-only arm. The same 10-point advantage with 25% discordance requires 207 pairs. These are planning scenarios for an advantage whose true magnitude is unknown. [Observed panel](../RESULTS.md)

| Assumed difference in end-to-end execution | Assumed fraction discordant | Power at 26 pairs | First sample size with 80% power |
| --- | ---: | ---: | ---: |
| 5 percentage points | 10% | 0.7% | 337 |
| 5 percentage points | 15% | 1.4% | 498 |
| 10 percentage points | 15% | 5.9% | 122 |
| 10 percentage points | 25% | 7.4% | 207 |
| 15 percentage points | 25% | 17.9% | 92 |

The calculation assumes one prespecified binary endpoint, independent and exchangeable library pairs, and a two-sided exact McNemar test at 5%. It averages the conditional rejection probability over possible numbers of discordant pairs. Code checks the exact null size, symmetry on reversing the arms, and independent direct enumeration at 26 pairs. A runnable verifier, more test cases on the same project, or another timing block adds a different kind of evidence. A new randomly sampled and completely scored library supplies a new pair. A calendar date cannot guarantee statistical significance.
