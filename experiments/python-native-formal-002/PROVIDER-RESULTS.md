# Provider delivery in the eight-library replication

Native Python delivered patches for **8/8** registered tasks. The Dafny workflow delivered verified, compiled and bound patches for **6/8**. The two workflows received the same first-draw library proposal and selected caller for each library. Each accepted patch passed the unchanged registered provider regression.

Of 8 jointly sealed pairs, 6 delivered both patches, 2 delivered only native Python, 0 delivered only Dafny and 0 delivered neither.

| Library | Native Python | Dafny | Native output tokens | Dafny output tokens |
|---|---|---|---:|---:|
| pyparsing | pass on 1 | pass on 1 | 457 | 1,129 |
| attrs | pass on 1 | source or binding invalid | 279 | 3,582 |
| jsonschema | pass on 1 | pass on 1 | 600 | 1,369 |
| toolz | pass on 1 | pass on 2 | 1,165 | 5,378 |
| Docutils | pass on 1 | source or binding invalid | 614 | 5,625 |
| pluggy | pass on 1 | pass on 1 | 981 | 1,402 |
| JMESPath | pass on 1 | pass on 2 | 871 | 3,822 |
| idna | pass on 1 | pass on 2 | 1,145 | 4,640 |

## Recorded model usage

| Workflow | Dispatched calls | Valid answers | Deliveries on first attempt | Output tokens | Included reasoning tokens | Calls with token counts |
|---|---:|---:|---:|---:|---:|---:|
| Native Python | 8 | 8 | 8 | 6,112 | 923 | 8 |
| Dafny | 13 | 13 | 3 | 26,947 | 3,222 | 13 |

Token sums use the service’s actual output-token field for all available attempts, including unsuccessful candidates and repairs. The service reports reasoning tokens separately as a component of output. A missing usage receipt contributes no estimate.

## Gate failures and repairs

- attrs, dafny, attempt 1. verification failed. verifier resource limit.
- attrs, dafny, attempt 2. source or binding invalid. contract recognizer rejected an attributed declaration with explicit postconditions.
- toolz, dafny, attempt 1. source or binding invalid. called export lacked a contract recognized by the binding check.
- Docutils, dafny, attempt 1. verification failed. 33 Dafny parse errors.
- Docutils, dafny, attempt 2. source or binding invalid. contract recognizer rejected an attributed declaration with explicit postconditions.
- JMESPath, dafny, attempt 1. verification failed. compiler warning treated as an error after 2 verified, 0 errors.
- idna, dafny, attempt 1. source or binding invalid. Python edit did not uniquely match the selected source.

## Scope and record validation

This replication measures delivery under two complete implementation workflows. Its first-draw library tasks are shared with the interrupted study. One library contributes one pair. The original registered provider suite may cover only a subset of a package. Passing that suite establishes compatibility on its recorded nodes. Proof, adapter semantics, the intended feature behavior and performance have different scopes.

The byte-level audit checked the preregistration and its mirrored inputs, all eight selected source files and frozen proposals, initial and repair prompt reconstruction, distinct tool-disabled sessions, dispatch limits, patched Python and recorded build and provider-test receipts. Each delivered patch matches its returned edits and every observed provider node retained its original outcome. Joint hashes and every file in each sealed arm validated. The JSON report carries attempt-level service counts, gate statuses and handoff digests.

Preregistration SHA-256 is `23aa9a44d1beb0bdd1261a7006cf321264958b1234c4814d52735a5b9c8a8ee4`. Reproduce with `python3 -B provider_audit.py` from this study directory.
