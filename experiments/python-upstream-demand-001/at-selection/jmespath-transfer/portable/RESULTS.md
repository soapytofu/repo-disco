# Portable native replay results

CPython 3.12.2 and 3.13.5 reproduced every registered application outcome on macOS arm64. Each interpreter ran 28 fresh processes. The table reports one repetition on either interpreter. The second repetition gave the same values.

| JMESPath 1.1.0 build used by jsonfmt 0.2.8 | Original CLI tests passed | Compiled equality helper calls in original tests | Correct outputs on contributor inputs | Correct with real answer forwarded | Correct with release answer restored |
| --- | ---: | ---: | ---: | ---: | ---: |
| Released library | 28/28 | 0 | 8/29 | — | — |
| Draw 1, library only | 28/28 | 0 | 29/29 | 29/29 | 8/29 |
| Draw 1, with consumer A | 28/28 | 0 | 29/29 | 29/29 | 8/29 |
| Draw 2, library only | 28/28 | 0 | 29/29 | 29/29 | 8/29 |

Five ordinary tests reached JMESPath from jsonfmt. Three ran eight compiled queries. None performed container equality. Captured stdout and stderr matched across all builds and repetitions for 27/28 original tests. After replacing only transient working-directory paths, all 28 matched.

The portable runner recovered all 29 input/query/expected-value triples from the three selected methods in the contributor’s published test module. Each transferred patch reached its generated equality helper 68 times on these inputs. Substituting the release answer at the 21 disagreements exactly restored **every** release output. Each patch was a separate implementation of the same JMESPath correction. The contributor cases show the effect on jsonfmt’s actual CLI under those targeted inputs. The ordinary tests provide the measurement of existing application workload coverage.

Dafny 4.9.1 reverified the three original source files at their original limits and regenerated **15/15 byte-identical Python files**. The candidate verification summaries reported 3, 3 and 9 verified batches. [CPython 3.12.2 process receipts and proof rebuild](RUN-3.12.json) · [CPython 3.13.5 process receipts](RUN-3.13.json) · [Archived comparison endpoints](EXPECTED.json)
