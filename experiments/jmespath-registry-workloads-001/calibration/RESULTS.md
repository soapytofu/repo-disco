# The original observer detected the equality fix through both applications

Nodestream 0.12.4 and BYOC 0.32.0 each returned the JSON boolean `true` with released JMESPath 1.1.0 and `false` with each of the three frozen verified integrations. The contributor expected `false` for the query `a == b` on `{"a":[true],"b":[1]}`. Both fresh-process repetitions agreed for every application and build.

| JMESPath build | Nodestream returned | BYOC returned | Compiled JsonEqual entries per application per repetition |
| --- | --- | --- | ---: |
| Release 1.1.0 | true | true | 0 |
| First draw, library alone | false | false | 2 |
| First draw, with consumer A | false | false | 2 |
| Second draw, library alone | false | false | 2 |

Each of the 16 processes recorded exactly one application-attributed query compilation, one compiled search, one equality comparison, one container comparison and one input on which Python's released equality disagreed with typed JSON equality. Each patched query produced two compiled-helper calls during that one comparison. The source and compiled-module digests matched the corresponding original workload condition. All processes exited successfully in the primary study's deny-network sandbox.

The calibration uses the contributor's existing query and document. Nodestream constructs a real `ProviderContext` with `ProviderContext.fresh`, builds the query with `JmespathValueProvider.from_string_expression`, and extracts the result through `single_value`. BYOC follows its own configuration test's integration pattern. A `Config` yields the document as a `DictLayer`, and accessing an object's `param` descriptor evaluates `Key(Config, jmes(query))`. The two API invocations have no pytest dependency. A separate one-case pytest wrapper activates the unchanged primary worker's call-phase observer, saves the original result and its type to scratch, and checks that the returned value is a boolean. The scorer compares that value with the contributor's expected result outside the sandboxed process.

Both real application paths can surface the correction on this targeted input, and the original observer detects it on both paths. The applications' original tests supplied different inputs. They made no container comparisons in the initial native runs. This diagnostic adds one contributor-authored workload per application to a separate calibration and leaves the ordinary outcomes intact.

Run `/opt/anaconda3/bin/python3.12 -B run.py score` in this directory to verify the saved table and raw process and output hashes. The `freeze` and `run` commands bind the local source and dependency inputs and launch missing measurements, respectively. The runner requires the primary study's recorded interpreter and native macOS sandbox for new runs.
