# All four previously unavailable workload modules ran in their recovered environments

The primary study measured 40/44 assigned application modules and 57/64 patch–module comparisons. A separately registered environment recovery measured the remaining **4/4 modules and 7/7 comparisons**. All 140 unique original cases in the four modules passed on the release and every applicable patch, in both fresh repetitions. Across 22 new offline processes, the observer recorded zero helper entries and zero child-process or network attempts. Each invocation had the original 120-second cap.

| Application and selected module | Environment recovery | Passing cases per build and repetition | Direct calls from the application into the provider | Calls to the added helper |
| --- | --- | ---: | ---: | ---: |
| Parsel 1.12.1, `tests/test_selector_csstranslator.py` | Compatible pytest 8.4.2 collected all concrete translator classes using its built-in handling of abstract classes. | 70/70 | 0 | 0 |
| Dask 2026.11.0, `dask/array/tests/test_sparse.py` | The release’s Python 3.12/macOS lock pins sparse 0.19.3. Its public wheel ran against the original numeric environment. | 66/66 | 390 | 0 |
| cltoolbox 4.0.4, `tests/test_google.py` | The project’s standard pytest import path loaded the original `tests/capture.py` shipped in its published source. | 2/2 | 0 | 0 |
| cltoolbox 4.0.4, `tests/test_numpy.py` | The same published helper loaded from the authenticated project checkout. | 2/2 | 0 | 0 |

The primary results retain their original missing outcomes. Combining primary and recovered measurements as a sensitivity analysis gives 44/44 observed modules and 64/64 observed patch–module comparisons. Three comparisons in two modules reached the selected helper and had an assertion that depended on it. All three had already been detected in the primary workload runs.

| Selection policy | Primary modules measured | Modules after recovery | Primary patch–module comparisons measured | Comparisons after recovery | Dependent comparisons after recovery |
| --- | ---: | ---: | ---: | ---: | ---: |
| Uniform | 28/31 | 31/31 | 44/50 | 50/50 | 3/50 |
| Provider-informed | 27/31 | 31/31 | 43/50 | 50/50 | 3/50 |

The policies overlap. Their counts describe alternative allocations of modules within the same applications. Complete measurement of these assigned modules resolves the four environment failures while the number of independent applications stays fixed.
