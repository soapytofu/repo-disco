# Native Python and verified Dafny on eight matched library additions

Final report. 8/8 jointly assigned pairs have hash-bound implementations and audited consumer-side terminal records. Each pair is a different library and one previously chosen first-draw addition. Both workflows received the same addition, provider source and attempt limits. GPT-6.2 Astra ran at medium effort with up to 900 seconds per call and one permitted repair. Both programs were generated anew. The earlier service-interrupted experiment remains separate.

| Workflow | Programs returned | Delivered through original provider gate | Passed both independent provider replays |
| --- | ---: | ---: | ---: |
| Native Python | 8/8 | 8/8 | 8/8 |
| Dafny compiled to Python | 8/8 | 6/8 | 6/8 |

The verifier ran on 8 of the eight formal assignments, and a verification attempt passed on 6. The formal workflow also requires code generation and caller binding. The comparison therefore measures the full workflow under a common budget.

## Independent application workloads

| Library | Native source and provider outcome | Dafny source and provider outcome | Native in application | Dafny in application |
| --- | --- | --- | --- | --- |
| JMESPath | Passed | Passed | zero entries | zero entries |
| toolz | Passed | Passed | no original direct calls | no original direct calls |
| JSON Schema | Passed | Passed | zero entries | zero entries |
| pyparsing | Passed | Passed | edit unobservable | zero entries |
| pluggy | Passed | Passed | zero entries | zero entries |
| attrs | Passed | source or binding invalid | zero entries | No delivered program |
| idna | Passed | Passed | zero entries | zero entries |
| Docutils | Passed | source or binding invalid | zero entries | No delivered program |

A changed statement qualifies when an unchanged consumer test enters it through its own production call into the library on both repeats. For trap confirmation, interrupting the same statement must fail the same originally passing case twice. All case statuses and captured output must match the unmodified application on intact runs. A zero applies to eligible changed statements on the registered workload. Guard-only edits and purely removed code can be unobservable.

| Matched endpoint | Both succeeded | Native only | Dafny only | Both unsuccessful | Indeterminate pairs | Native minus Dafny, possible count |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Delivered and repeated provider gate, all eight | 6 | 2 | 0 | 0 | 0 | 2 to 2 |
| Delivered and preserved application, strict six | 4 | 2 | 0 | 0 | 0 | 2 to 2 |
| Delivered and trap-confirmed changed statement, strict six | 0 | 0 | 0 | 5 | 1 | 0 to 1 |

A rejected returned program fails the end-to-end endpoint and has no conditional application measurement. A missing model call, technical failure or unsupported source attribution remains indeterminate. Bounds allow each missing cell to take either value. The JSON records complete discordance counts and exploratory exact two-sided sign tests where discordant pairs exist.

- pluggy, native. Exact capture, registered clock normalization and case statuses gave zero entries, zero entries and zero entries, respectively.
- pluggy, dafny. Exact capture, registered clock normalization and case statuses gave zero entries, zero entries and zero entries, respectively.

The six-library primary workload panel was frozen before generation. The toolz workload has no qualifying production call during an original case. Pluggy has an elapsed-time-dependent capture and is reported separately. A passing native suite and a trap-confirmed source entry each answer a different question from whether an independent application benefits.

- Native Python on the strict six. Of 6 delivered programs that passed both provider replays, 6 preserved the original application and 0/5 measurable outcomes had confirmed changed-statement dependence. 1 remained indeterminate.
- Dafny on the strict six. Of 4 delivered programs that passed both provider replays, 4 preserved the original application and 0/4 measurable outcomes had confirmed changed-statement dependence. 0 remained indeterminate.

## Original contributor assertions

The first draw matched two real contributions, JMESPath #372 and pyparsing #703. The toolz #661 match belongs to draw two and falls outside this recovery. A method diagnoses a defect here when the pinned release and the contributor’s parent fail it and the contributor’s fix passes it in both repeats. A method must pass under every registered configuration to count as recovered. Repeats and parser modes share the same feature.

| Contributor suite | Diagnosing methods | Original release | Contributor parent | Contributor fix | Native Python | Dafny |
| --- | ---: | --- | --- | --- | --- | --- |
| JMESPath #372, original module | 2 | 1/3 methods (1/3 checks) | 1/3 methods (1/3 checks) | 3/3 methods (3/3 checks) | 3/3 methods (3/3 checks) | 3/3 methods (3/3 checks) |
| pyparsing #703, complete PR module | Release incompatible | Could not collect | 3/7 methods (18/42 checks) | 7/7 methods (42/42 checks) | Could not collect | Could not collect |
| pyparsing #703, original methods in release harness | 4 | 3/7 methods (18/42 checks) | 3/7 methods (18/42 checks) | 7/7 methods (42/42 checks) | 3/7 methods (18/42 checks) | 3/7 methods (18/42 checks) |

For pyparsing the release-harness run transplants the seven byte-identical contributor methods into the pinned release’s original test class. Each method runs under six parser configurations. The same later complete test module is also retained above. The score counts an unavailable suite separately from a completed original assertion that fails.

- JMESPath. Native Python recovered 2/2 diagnosing methods, with 0 unresolved and 0 previously passing methods regressing. Dafny recovered 2/2 diagnosing methods, with 0 unresolved and 0 previously passing methods regressing.
- pyparsing. Native Python recovered 2/4 diagnosing methods, with 0 unresolved and 2 previously passing methods regressing. Dafny recovered 2/4 diagnosing methods, with 0 unresolved and 2 previously passing methods regressing.

| Contributor method or behavior | Release | Native Python | Dafny | Contributor fix |
| --- | --- | --- | --- | --- |
| JMESPath `test_filter_rejects_nested_boolean_number_matches` | Fail | Pass | Pass | Pass |
| JMESPath `test_nested_booleans_are_not_numbers` | Fail | Pass | Pass | Pass |
| JMESPath `test_nested_equality_preserves_json_semantics` | Pass | Pass | Pass | Pass |
| pyparsing `testWordBodyCharExclusionControls` | Pass | Pass | Pass | Pass |
| pyparsing `testWordExcludingAllBodyChars` | Fail | Pass | Pass | Pass |
| pyparsing `testWordExcludingAllBodyCharsAsKeywordEnd` | Pass | Fail | Fail | Pass |
| pyparsing `testWordExcludingAllBodyCharsAsKeywordEndWithSpace` | Pass | Fail | Fail | Pass |
| pyparsing `testWordExcludingAllBodyCharsAsKeywordStart` | Fail | Fail | Fail | Pass |
| pyparsing `testWordExcludingAllBodyCharsAsKeywordStartWithSpace` | Fail | Fail | Fail | Pass |
| pyparsing `testWordExcludingAllBodyCharsWithMinimumLength` | Fail | Pass | Pass | Pass |

Both contribution records predate the original autonomous choices. The archived pull requests were open and unmerged, and both contributors disclosed AI assistance. The team identified the matches retrospectively in the earlier study and fixed both cases before this fresh implementation comparison. They supply real external expectations for these two selected features. A pull request alone supplies no evidence of maintainer or downstream adoption. [JMESPath #372](https://github.com/jmespath/jmespath.py/pull/372) · [pyparsing #703](https://github.com/pyparsing/pyparsing/pull/703)

## Scope of the result

On the six prespecified applications with stable output and a genuine production call, the downstream test confirmed 0 of 5 measurable delivered native changes and 0 of 4 measurable delivered formal changes. Both workflows used the same frozen applications. Scoring is conditional on its own delivery and observable source structure; these denominators can differ. The paired end-to-end counts above retain each assigned library and all missing measurements.

Only two first-draw proposals had preregistered, independently authored regression cases. Those cases can establish behavior on specific inputs even when a held-out application misses the changed path. A trap confirms execution on that workload, including execution of behavior the old library already provided. This experiment measures neither new user adoption nor net application benefit in the wild.

## Provenance

The evaluation reuses the eight original pairs of unchanged consumer runs and the original contributor parent/fix controls pinned before generation. The post-seal synthesis independently checks artifact hashes, intact case collections, captures, observed changed statements, paired interruption failures, provider outcomes and contributor assertions. Recompute locally with `python3 -B synthesize.py --check` from this directory. The machine-readable report retains terminal statuses, both repeats and evidence digests. Private participant names and test paths are omitted from the report.
