# Did the exercised patches make the contemporary applications faster?

**No patch demonstrated the prespecified 1% CPU saving in the original test calls.** The study ran 144 fresh processes in 48 complete three-condition blocks, 24 in each application. Every run passed the same 45 pymdown-extensions or 29 cltoolbox cases as the corresponding authenticated traced control. All six orders occurred four times per application. All scheduled cells met the source and outcome checks.

| Application and provider | Patch condition | Median change in test-call CPU | 95% interval | Blocks saving more than 1% |
| --- | --- | ---: | ---: | ---: |
| pymdown-extensions with Pygments | Library only | +5.5% | −2.3% to +8.5% | 8/24 |
| pymdown-extensions with Pygments | With consumer A | +3.5% | −4.3% to +9.4% | 9/24 |
| cltoolbox with docstring-parser | Library only | −3.5% | −8.3% to +6.1% | 14/24 |
| cltoolbox with docstring-parser | With consumer A | −2.1% | −8.7% to +7.5% | 12/24 |

Each percentage compares the patch with the release in the same block. Positive values mean more CPU time. All four intervals include both a saving and a slowdown. The one-sided sign tests for saving more than 1% also gave Holm-adjusted values of 1.00 across the four planned comparisons. These data leave room for modest gains or losses on this host.

For cltoolbox, the secondary whole-pytest CPU measure, which also includes collection, setup and teardown, increased by a median 5.1% with the library-only patch and 10.8% with the consumer-informed patch. The respective nominal intervals were +3.5% to +10.5% and +3.1% to +18.7%. Those estimates include work outside the assertions that use the helper. An attribution to any particular import or initialization path would require a separate measurement. Both Pygments whole-invocation CPU intervals included zero.

The applications were selected because earlier tracing found genuine dependence. Both parser patches were interrupted in the same 14 cases, and one Pygments patch was interrupted in one case. Across these two workloads, dependence is established and a primary CPU improvement remains unconfirmed. The timing blocks add precision about these particular versions and test modules. [Earlier downstream interventions](../RESULTS.md)
