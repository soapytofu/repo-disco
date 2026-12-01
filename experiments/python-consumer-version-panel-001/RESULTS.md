# Did the applications still use those additions after both sides were updated?

**Yes for the same three patches.** Updating both the provider and its authentic held-out consumer preserved all three previously observed uses at Pygments and docstring-parser. The full eligible frame comprised 14 frozen edits at nine Python libraries. Eight contemporary applications shipped the registered test module and supplied measurements for 13 edits. On 293 collected cases across those eight applications, every intact patch had the same case and phase verdicts as its release control. No application gained a passing assertion under these ordinary tests.

| Contemporary application | Cases collected | Direct provider calls per control run | Verified helper calls per patched run |
| --- | ---: | ---: | --- |
| Parsel 1.12.1 | 14 | 19 | Both JMESPath patches, 0 |
| Dask 2026.11.0 | 101 | 210 | Consumer-informed toolz patch, 0 |
| nbformat 5.11.1 | 54 | 448 | Both jsonschema patches, 0 |
| Patsy 1.0.3 | 1 | 0 | Both six patches, 0 |
| Cookiecutter 2.7.1 | 10 | 2 | Consumer-informed Rich patch, 0 |
| pymdown-extensions 13.1.2 | 45 | 214 | Library-only Pygments patch, 0. Consumer-informed patch, 1 |
| cltoolbox 4.0.4 | 29 | 28 | Both docstring-parser patches, 56 each |
| dask-expr 2.0.0 | Module absent | Unmeasured | Unmeasured |
| icalendar 7.3.2 | 39 | 3,259 | Consumer-informed python-dateutil patch, 0 |

Pymdown's consumer-informed patch ran during the `compare38` case. Interrupting its verified helper changed how a code block was rendered and broke that previously passing assertion. Neither intact build failed this case. The interrupted run also reached the helper later in `compare41`; that second entry arose under altered control flow. In cltoolbox, interrupting either verified helper broke the same 14 previously passing cases. Both interventions reproduced.

The positive inputs themselves persisted. Pymdown renamed the parameterized case from `compare49` to `compare38` during collection. Its Markdown input, expected HTML and extension configuration were byte-identical across releases. In cltoolbox all 14 dependent case IDs recurred, and the parameter values and expected results in both corresponding test tables had identical syntax trees. The update supplies evidence of persistence on the same inputs.

Patsy's historical native case made 28 direct six calls. On the newer Patsy release, the same test name still ran and reached Patsy's own code but made zero direct calls to six. The contemporary wheel also dropped the six dependency declaration. Dask's earlier workload made six direct toolz calls; the new version made 210 without reaching the selected change. These runs show how library exposure can change independently of whether a particular generated addition is used. [Earlier provider-only updates](../python-version-transfer-001/RESULTS.md)

**Controls and failures.** Both matched repetitions had identical case/phase outcomes, per-case direct provider calls and attributed helper entries. In Dask, internal application call counts varied across repetitions. Requiring identical counts for every internal application function leaves 12 of 13 measurements and the same three observed uses. Dask retained one failed assertion involving a subprocess restricted by the sandbox. Cookiecutter retained three failures on release and patched builds. Two nbformat cases skipped during setup. Dask and Cookiecutter needed their declared pytest plugins, and icalendar needed the interpreter's time zone files staged inside the read-only sandbox. Original configuration failures remain in the study record. The dask-expr release no longer shipped the original module. Its absence has no execution outcome.

The observations concern the same original selections after version changes. Running additional cases and repetitions does not add independent library selections. `python -B score.py` verifies both matched repetitions and their raw receipt digests locally.
