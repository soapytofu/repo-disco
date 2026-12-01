# Why the verified recurrence helper never ran in icalendar

The agent chose `rrule._iter`, a generator that icalendar actually used in eight of its 39 original tests. Across one full suite it started 30 generator executions and resumed them from a yield 1,642 times. This accounts for all 1,672 direct trace events at the chosen function. Each time dateutil tested whether the rule requested particular positions, the requested-position list was empty and the time set was nonempty. **The guard was evaluated 1,672 times, and the selected branch was entered zero times.** The second run reproduced the complete per-test counts.

| Native workload | Original cases | Generator initializations | Position-branch guard evaluations | Evaluations with a nonempty position list | Line events at the selected expression |
| --- | ---: | ---: | ---: | ---: | ---: |
| Hidden icalendar module | 39 | 30 | 1,672 | 0 | 0 |
| Dateutil's monthly position test | 1 | 1 | 2 | 2 | 252 |
| Dateutil's yearly position test | 1 | 2 | 6 | 6 | 8,784 |
| Dateutil's minutely position test | 1 | 1 | 2 | 2 | 16 |

The three existing upstream tests provide positive controls for the same observer and released function. Each executed the chosen expression on both runs. Its line-event counts include repetitions from the comprehension. The previous opcode experiment measured actual scanned day entries and found that the generated implementation halved those scans on the same tests. Every original hidden case outcome and captured output, direct edge, per-case entry count and total attributed line event matched the original baseline with the new observer. [Opcode measurement and calibration](../RESULTS.md)
