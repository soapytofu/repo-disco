# The original application suites executed three of 35 altered source lines

Eight held-out applications supplied 293 original cases across 16 fresh processes. All case identities, outcomes, authenticated module bindings and direct consumer-to-library call counts matched their earlier unmodified releases. The main coverage measure uses the 285 ordinary passing cases. The ninth application, dask-expr, omitted its assigned test module from the contemporary release and stays outside the native denominator.

Between the release used for generation and the release available at selection, 17 of 278 comparable functions changed in the files that received the model edits. Four of the eight measurable libraries contributed those 17 functions. The original tests entered six of the 17 functions and executed a changed statement in three; all three were in dateutil. Each of the 35 eligible changed lines had an executable line mapping in the release's compiled Python code.

| Released library and original held-out application | Original cases collected / ordinarily passed | Changed functions entered / eligible | Changed statements entered / eligible lines | Stable functions entered / eligible |
| --- | ---: | ---: | ---: | ---: |
| JMESPath / Parsel | 14 / 14 | — / 0 | — / 0 | 9 / 39 |
| toolz / Dask | 101 / 98 | 0 / 4 | 0 / 14 | 3 / 36 |
| jsonschema / nbformat | 54 / 52 | 0 / 1 | 0 / 1 | 14 / 60 |
| six / Patsy | 1 / 1 | — / 0 | — / 0 | 0 / 35 |
| Rich / Cookiecutter | 10 / 7 | 0 / 4 | 0 / 11 | 0 / 15 |
| Pygments / PyMdown Extensions | 45 / 45 | — / 0 | — / 0 | 2 / 24 |
| docstring-parser / cltoolbox | 29 / 29 | — / 0 | — / 0 | 1 / 3 |
| dateutil / icalendar | 39 / 39 | 6 / 8 | 3 / 9 | 23 / 49 |
| pandas / dask-expr | Missing module | Unmeasured / 9 | Unmeasured / 73 | Unmeasured / 22 |

Sixteen original icalendar cases reached each of the three changed lines. One replaced a text-type alias with Python's built-in string type. Two used the newer zero-argument spelling of `super()`. The suite also entered three other functions with historical changes while skipping their altered lines. These source edits establish that the observer can detect execution of actual release changes; the measurement makes no causal benefit claim for the three substitutions.

Sixteen of 17 historically changed functions in measurable applications had a stable comparator chosen before tracing from the same file and visibility category. Of these 16 pairs, the changed function alone ran in four, the stable function alone in one, both in two and neither in nine. The comparisons share four libraries, and a single application produced all of the changed-function hits.

The 13 measured transferred model edits had 11 slots with an existing host visible to the source index. Five of those 11 slots had their host entered by a passing test. Only three of those five had previously observed generated-helper execution. The additional two were the consumer-informed toolz and dateutil additions. The two edits in six targeted a nested implementation excluded from the direct-function index. The pandas transfer had an indexed host but no contemporary workload. An existing function can run while the edit inside it goes unused. [Earlier scored application and helper results](../python-consumer-version-panel-001/RESULTS.md)

This comparison uses first-choice files that accepted the original diff on a newer release. It omits new or deleted functions, nested implementation bodies, non-Python code, untransferred files and setup/collection work. The unit for counting coverage is an original function or statement location in this selected file set. The eight applications supply no new library-selection decisions. Recompute using `inventory.py` and `score.py` under the recorded CPython 3.12 release environment.
