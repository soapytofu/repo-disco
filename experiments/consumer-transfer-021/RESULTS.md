# Two verified dateutil additions on one previously unseen application

RepoDisco chose two different changes to python-dateutil 2.9.0.post0. Both passed Dafny and the original provider checks. All 39 original tests from the separately maintained icalendar application passed with either patch in three scored repetitions. Each original workload executed 1,781 direct application-to-dateutil calls. Neither compiled addition was called in any repetition. The independent observational unit is one new library.

| Input offered to the agent | Chosen behavior and location | Formal and provider admission | Compiled calls on the hidden 39-case suite |
| --- | --- | --- | --- |
| Library only | Avoid re-filtering the daily candidate list for each requested recurrence position, in `rrule._iter` | First proof failed, one repair passed | 0, 0, 0 |
| Library and a Plone date-parsing example | Reject minute fields of 60 or more in explicit numeric UTC offsets, in `parser._parse` | Passed on first attempt | 0, 0, 0 |

## What the additions actually changed

The original Plone function interpreted both `+01:75` and `+0175` as an offset of 8,100 seconds, the same as `+02:15`. With the parser patch the public parser raised `ParserError`, and Plone's existing handler returned `None` for both malformed inputs. All three control offsets kept their original values, including −1,800 seconds for `-00:30`. The other verified patch preserved the baseline values. These boundary cases came from the proposal. Their behavior demonstrates a change in a real function that the model saw during selection. The registered held-out workload did not exercise it.

Three original dateutil recurrence tests cover monthly, yearly and minutely rules. All three passed in every condition. Across those tests, the library-only helper ran 10 times and the Python day-filter loop visited 2,253 day entries, down from 4,506 on the original release. Both repetitions agreed exactly. The parser-only patch kept the original count of 4,506. In five small timing blocks the median paired time ratios to baseline were 0.65 for the recurrence patch and 0.61 for the parser-only control. The unrelated change also appeared faster, so the timings do not isolate a latency gain. The loop counts identify the specific avoided work. A three-item calibration exposed a CPython 3.12 opcode-tracing issue. The corrected six count runs are separately recorded alongside all 27 initial observations.

## Enrollment and reproducibility

Six provider slots were frozen. Two lacked enough eligible distinct consumer owners at the metadata gate. Pint failed full source-tree parity. PyVO remained outside offline admission after a separately registered environment repair exposed an attempted socket bind. Isodate passed its own tests with an explicit pytest root, but no independent pair qualified in its frozen frame. Pint's exact wheel also shipped upstream tests identical to its source distribution. Its separately reported wheel check qualified the provider but yielded no application pair. Archive and dependency limits apply to those dispositions. They count as enrollment losses.

The held-out package shares its name with the iCalendar standard. The original dateutil public text mentions RFCs and the format. The custody audit retained the original wording, inspected each occurrence and rejected any unresolved software-project reference. The model input exposes the public protocol name.

The full result, first and repaired attempts, native traces, original regression names and blockwise counters can be checked with `python -B summarize.py` from this directory.

