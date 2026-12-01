# README-generated brace matchers supplied values to an independent package

Both verified builds passed **9/9 unchanged minimatch assertions** in the released package's dedicated brace-expansion test, twice each. In each run, the original production code used 80 generated range values across 49 distinct inputs. Replacing those in-domain values with an absent match broke **6/9** assertions. This shows that the generated values can support behavior an independently maintained consumer's tests require. It measures compatibility with an existing operation. [Original native test at its release revision](https://github.com/isaacs/minimatch/blob/7bba97888a27a6162983056bcce2a6e28f668712/test/brace-expand.js)

| Program or intervention | Original assertions passed in each replay | In-domain range calls | Off-domain calls forwarded to original |
| --- | ---: | ---: | ---: |
| Published dependency graph, original code | 9/9 | 80 | 4 original |
| Neutral routing to the unchanged range | 9/9 | 80 | 4 |
| README build with supplied specification | 9/9 | 80 | 4 |
| README build with agent-written specification | 9/9 | 80 | 4 |
| In-domain range always reports no match | 3/9 | 17 | 4 |

For example, minimatch's original assertion that `a{00..05}b` expands to six strings from `a00b` through `a05b` passed with either program. The independent package's production `braceExpand` called `brace-expansion`, which called the public `balanced-match` function. Its original caller converted the generated indices into the prefix, body and suffix. A no-match answer prevented expansion and broke that assertion. The adverse intervention also changed later control flow, explaining its smaller call count.

Six assertions used eligible generated outputs on every dependency call. The other three used both generated answers and the original algorithm on an off-domain internal string. Both builds matched every original call argument, returned object and final expansion array across the nine assertions. None of the 49 eligible strings matched the five acceptance examples for either build or the literal single-brace examples in the input README. Two, the empty string and `x`, occurred in the earlier package-local evaluation.

This is one independent consumer and one complete nine-assertion module. The original generation experiment yielded two accepted builds from four brace-matcher attempts. Both accepted builds used the archived compiled programs; the two other slots had no accepted build to replay. npm lists distinct maintainers for minimatch and balanced-match. The intermediate package lists both maintainers, forms part of the traced real production path, and contributes no additional independent consumer. The investigator routed the native range lookup through the compiled results. The test leaves voluntary adoption, new functionality, running time and arbitrary malformed inputs open. [Immutable release lock](https://github.com/isaacs/minimatch/blob/7bba97888a27a6162983056bcce2a6e28f668712/package-lock.json)

The frozen implementation first ran the original test under its authentic TAP harness, then collected two executions per mode. One provisioning preflight reported a missing source-map dependency before test collection. Restoring its three exact locked npm runtime packages brought the total to 27 package locations. The successful runs needed no installation scripts or network service. Recalculate the table with `python3 -B audit.py` using the saved per-process receipts and call traces.
