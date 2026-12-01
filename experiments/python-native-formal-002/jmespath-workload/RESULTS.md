# JMESPath nested equality in the fresh implementation pair

**Both fresh programs repaired the same two contributor regressions.** Replacing a targeted equality return in either program made both original assertions fail again. The already-correct JSON semantics method kept passing. All four installations agreed on all 892 official language cases, and no timing contrast reached the registered 5% threshold.

## Official corpus

Each installation matched the expected value or exact named error on 892/892 cases in each of two fresh processes. This includes 742 result cases and 150 expected errors. Every actual result fingerprint and error outcome matched the original release, including the byte-identical sham. All 892 input/query/expected fingerprints match cases vendored in the Python 1.0.1 tag. The 16 unscored benchmark rows stayed outside the denominator.

| Installation | Original equality caller reached | New helper reached | New helper calls per corpus pass |
|---|---:|---:|---:|
| Original 1.0.1 | 70/892 | 0/892 | 0 |
| Byte-identical sham | 70/892 | 0/892 | 0 |
| Fresh native Python | 70/892 | 6/892 | 12 |
| Fresh Dafny | 70/892 | 12/892 | 36 |

The native helper accepts same-kind exact built-in containers and iterates internally. The formal adapter can dispatch pairs of different built-in container kinds and its compiled helper calls itself recursively. The official runner retains its OrderedDict inputs and output options. These boundaries affect reach and make raw helper-call counts architecture-dependent. Full per-case results, including all five named-error categories, are retained in each of the eight official observation files.

## Original contributor tests

| Contributor method | Release and sham | Both intact programs | Both neutral wrappers | Both targeted substitutions |
|---|---|---|---|---|
| Nested Booleans versus numbers | Assertion failed | Passed | Passed | Assertion failed |
| Filter with a nested Boolean and number | Assertion failed | Passed | Passed | Assertion failed |
| Preserve existing JSON equality semantics | Passed | Passed | Passed | Passed |

All outcomes repeated twice using the unchanged contributor method bodies. For the native program, the return substitution occurs after the iterative helper compares an entire container pair. It changes a genuine false to true only when Python equality would equate that pair and a corresponding nested Boolean and number have the same numeric value. For the formal program, the wrapper intercepts the recursive compiled helper on matching Boolean/number scalar arguments. It substitutes at the leaf and lets the genuine parent computation propagate the result. The two tests each reverted after one actual substituted return per method and run. The semantics control had zero eligible substitutions. The neutral versions preserved all 20 eligible false returns in the nested comparison method and the one in the filter method.

The first instrumentation attempt assigned a code object to the substitution predicate's name, causing both wrapper modes to raise before measuring a return. All original records were retained. A separately registered one-name correction replayed the full contributor panel in 16 processes. Unwrapped results were identical to the initial run. The original corpus and timing workers were independent of this instrumentation.

## Unprofiled end-to-end timing

Each of 12 balanced blocks used four fresh processes, three warmup sweeps and sixteen timed sweeps per process. Every sweep executed all 892 public queries. Each process reproduced the expected output fingerprint before and after measurement. Time excludes process startup, fixture construction and output scoring. The following values are medians across processes of their within-process median sweep times.

| Installation | Milliseconds per 892-query sweep |
|---|---:|
| Original 1.0.1 | 14.415 |
| Byte-identical sham | 14.497 |
| Fresh native Python | 14.504 |
| Fresh Dafny | 14.853 |

| Within-block ratio | Median | Block range | Balanced-square bootstrap 95% interval | Numerator slower |
|---|---:|---:|---:|---:|
| Sham / release | 1.0025 | 0.9795–1.0176 | 1.0012–1.0071 | 7/12 |
| Native / release | 1.0095 | 0.9847–1.0318 | 0.9967–1.0214 | 7/12 |
| Dafny / release | 1.0290 | 1.0044–1.0559 | 1.0270–1.0310 | 12/12 |
| Dafny / native | 1.0220 | 1.0007–1.0361 | 1.0159–1.0304 | 12/12 |

Dafny took longer than native Python in all 12 blocks. The median paired difference was 2.20%, below the registered 5% threshold. Median sham drift was 0.25%. Most corpus queries never reached the changed caller. The intervals resample three complete balanced squares on one host and describe only this workload and run.

This study compares two programs on one library. The contributor methods supply the behavioral evidence. The official corpus supplies compatibility evidence. Repeated processes and vendored copies add no libraries. The final machine-readable record and both original registrations are available alongside this report.
