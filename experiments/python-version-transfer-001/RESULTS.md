# Did the original additions work on software available when the agent picked them?

Of 33 originally admitted Python integrations across 20 libraries, **14 applied unchanged** to the compatible release available at selection, spanning nine libraries. All 14 regenerated their original compiled helpers byte-for-byte. Eight held-out applications supplied native measurements for 13 of those integrations. They reached **three patches across two libraries**. For each of the three, selectively raising an exception inside the verified helper caused at least one previously passing application test to fail.

The cohort contains all 40 first-choice slots, including seven without an admitted patch. Every receiver release was newer than the original study version. The unchanged textual edits failed exact context matching in 18 cases. One NumPy target module was absent from the wheel. All 33 edits reproduced their accepted file on the original source. Git's three-way merge recovered one additional Rich integration. Its existing Cookiecutter workload made one direct Rich call, preserved its single passing case and never entered the recovered helper in either run.

| Selection-time library | Original held-out application | Original cases collected | Helper calls per run, library alone | Helper calls per run, with consumer A |
| --- | --- | ---: | ---: | ---: |
| jmespath 1.1.0 | Parsel | 4 | 0 | 0 |
| toolz 1.2.0 | Dask | 94 | — | 0 |
| jsonschema 4.26.0 | nbformat | 50 | 0 | 0 |
| six 1.17.0 | Patsy | 1 | 0 | 0 |
| Rich 15.0.0 | Cookiecutter | 1 | — | 0 |
| Pygments 2.21.0 | pymdown-extensions | 59 | 0 | 1 |
| docstring-parser 0.18.0 | cltoolbox | 29 | 56 | 56 |
| pandas 3.1.2 | dask-expr | 0 | Unmeasured | — |
| python-dateutil 4.0.0 | icalendar | 39 | — | 0 |

A dash marks a slot without an exact transfer. Each native condition ran twice. Across the eight measurable applications, release and patched builds reproduced identical recorded case and phase verdicts on 277 cases, counted once per application. Both Pygments builds retained two failures also seen on the release. The nbformat suite skipped two cases. Dask skipped one and unexpectedly passed one marked as an expected failure. For dask-expr, the original test module failed to collect when importing Dask dataframe dependencies against the newer pandas. The wrapper exited normally after recording the inner collection failure. This cell has no measured execution outcome.

A separate compatibility replay staged authenticated NumPy, Matplotlib, SciPy and PyArrow distributions alongside the pandas releases. At the longer registered limit all 17 original dask-expr indexing cases passed on both repetitions of both conditions. Each process recorded the same three direct pandas entries. Both patched processes authenticated the compiled helper and recorded zero entries. Combining this supplemental cell with the 13 primary measurements gives three reached additions among all 14 transfers over 294 collected cases in nine original application workloads. [Bounded recovery, original and extended budgets](native/pandas-consumer-compat/RESULTS.md)

In pymdown-extensions, interrupting the consumer-informed Pygments helper caused one additional failure among the 57 previously passing cases. In cltoolbox, interrupting either docstring-parser change caused the same 14 of 29 tests to fail. Each result reproduced twice. Test dependence alone does not establish a benefit over the release. These are follow-ups on the original applications and choices, so the study gains evidence on version sensitivity without increasing the number of independent selections.

The fresh Dafny builds reported 48 verified obligations summed over 14 isolated helpers with zero errors. With the original library tests, 13 integrations at eight providers preserved every observed test outcome. These include the six suite, where a subprocess restriction produced one failure on the unchanged and patched builds, and JMESPath, with two original skips. Docstring-parser required pytest importlib collection for the same five tests. The pandas provider suite failed to collect even after staging a compatible NumPy version.

Run `python -B summarize.py` from this directory to recheck the native receipts, both matched repetitions and the selective interventions against the machine-readable result.
