# Both workload-selection rules found the same three patches

Two rules each selected 31 additional native test modules from eight held-out application releases. Both detected three of the original, already-frozen patches across the same two libraries. One Pygments patch supplied the alias index while PyMdown ran its general block-rendering test. Both docstring-parser patches ran while cltoolbox exercised four command-line tests that use functions without decorators. Interrupted helpers caused those five previously passing cases to fail on both repetitions. A separately registered return substitution then broke one assertion in each application. The other three parser tests still passed with changed returns. [Returned values and original assertions](returned-values/RESULTS.md)

| Additional modules, original released applications | Uniform selection | Selection informed by provider references |
| --- | ---: | ---: |
| Eligible application releases supplying additional modules | 8 of 9 | 8 of 9 |
| Assigned modules | 31 | 31 |
| Modules with a measurable release–patch comparison | 28 | 27 |
| Measurable patch–module comparisons / assigned | 44/50 | 43/50 |
| Distinct cases collected on the measurable release runs | 786 | 5,584 |
| Cases reaching the call phase / ordinary passes | 780 / 769 | 5,421 / 5,401 |
| Modules detecting any patch / distinct patches detected | 2 / 3 | 2 / 3 |
| Libraries with any helper execution / libraries with matched observations in both allocations | 2/8 | 2/8 |
| Cumulative process CPU / elapsed time | 701 s / 650 s | 1,065 s / 1,018 s |

The complete source screen found 421 eligible modules after exclusions. The allocations shared 18 modules, including both that detected a generated helper. Each had 13 modules unique to that allocation. On those assignments, neither policy detected an additional helper. Different module sizes and test parametrization made the provider-informed allocation exercise over seven times as many ordinary passing cases. Each allocation accounts for 168 invocations including controls. Shared invocations appear in both columns. Across their union, 222 fresh processes tested 44 distinct modules. Forty modules returned matched observations, covering 5,906 collected cases and 5,712 ordinary passes on the release. Fifty-seven of 64 assigned patch–module comparisons were measurable. Every allocation profile refers to the same original model choices.

In `test_superfence_block`, selectively interrupting the consumer-informed Pygments helper broke the original assertion. The general-block module was separate from the earlier syntax-fixture module. In cltoolbox, the four affected tests covered all commands together and the Google, NumPy and reStructuredText docstring forms individually. The two parser patches affected the same four tests. These workloads provide additional assertions in the same existing applications; a single underlying behavior can account for several tests.

Four modules supplied missing measurements under the frozen environment. Parsel's abstract translator test base could not be instantiated during collection, Dask's sparse-array module collected no cases, and two cltoolbox modules could not import a test helper. The contemporary dask-expr release had zero eligible modules. No timeout or unstable data replaced an observed zero. All eight runnable sites had at least one matched comparison under each allocation. Five had every assigned comparison measured under both allocations, including Pygments, where detection agreed. The full observable subset and the incomplete sites both have limited ability to distinguish the two selection rules.

Run `python -B score.py --save` in the native study environment to check the saved score against both original processes, source locks, raw observations and recorded outputs. CPU and elapsed time are sums over fresh invocations.

Restoring the original project test helpers or pinned optional dependencies made all four missing modules measurable in a separately registered environment sensitivity. All 140 additional cases passed with zero helper entries. Each selection rule then had 50/50 measured patch–module comparisons and the same three dependent comparisons. [Recovery methods and original failures](recovery/RESULTS.md)
