# Do the verified additions produce the requested diagnostics?

On the original UUID reporter’s six inputs, both verified patches corrected **3/6** messages on UUID 1.29.0. The published 1.29.0 crate produced **0/6** requested messages. A later contributor provided one different input. The published crate returned 13 as the final group length, and both patches returned the requested 11. Each program produced identical output on two runs of the same binary. The six original inputs belong to one report. [Original issue](https://github.com/uuid-rs/uuid/issues/881) · [Later PR](https://github.com/uuid-rs/uuid/pull/922)

| Case from the report | Requested final group length | Released 1.29.0 output | Both model variants |
| --- | --- | --- | --- |
| URN with 15 trailing digits | 15 | Overall length 48 | Overall length 48 |
| URN with 8 trailing digits | 8 | Group length 17 | **Group length 8** |
| URN with 3 trailing digits | 3 | Invalid character at 0 | Invalid character at 0 |
| Braces with 15 trailing digits | 15 | Group length 17 | **Group length 15** |
| Braces with 8 trailing digits | 8 | Group length 10 | **Group length 8** |
| Braces with 10 trailing digits | 10 | Invalid character at 0 | Invalid character at 0 |
| Separate PR example with braces and 11 trailing digits | 11 | Group length 13 | **Group length 11** |

The original reporter used UUID 1.23.0, released March 27. Rebuilding that exact version reproduced **all six reported incorrect messages** and zero requested messages. On UUID 1.29.0, released October 23, native macOS and Linux returned identical release outputs. Its group-diagnostics branch ran for the three original inputs both patches corrected and for the contributor’s example. One original input exceeded the 45-byte error-detail limit. The other two were exactly 36 bytes, so the parser selected the hyphenated format and reported the first wrapper character. Instrumenting those three release branches confirmed each route while preserving every printed diagnostic. The six requested outputs were taken verbatim from the reporter. [Parser dispatch](https://github.com/uuid-rs/uuid/blob/4643e607d0ded1f2f95c1c427456e17bd5edf708/src/parser.rs#L147) · [Error handling](https://github.com/uuid-rs/uuid/blob/4643e607d0ded1f2f95c1c427456e17bd5edf708/src/error.rs#L61)

The existing library test exercised each new helper **five times per run** and passed twice. It called the parser on 28 inputs. All five assertions about an invalid group length used unwrapped inputs. The registered held-out application had **zero** helper entries for either patch. The separately selected public report exposed both a user-visible benefit and its scope: three of six requested messages corrected. These three evidence sources answer different questions about the same two patches.

The dashu report’s exact manifest, Rust program and expected outputs are frozen. Its three direct dependency versions resolved and all eleven public transitive/direct archives passed checksum verification. The reporter supplied no lockfile, so the separately frozen graph documents the transitive versions for this run. Execution awaits the original pair’s terminal provider decisions. [Original report](https://github.com/cmpute/dashu/issues/126)

By the time the agent chose its proposal, UUID 1.29.3 already contained an upstream correction. On the same seven public inputs, its output exactly matched both RepoDisco patches. Both changes therefore reproduce published behavior on the older 1.29.0 snapshot. [Release chronology and latest replay](../upstream-state/RESULTS.md)
