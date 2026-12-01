# Nada’s existing-Rust task in a native JSON serializer

Two original serde_json tests executed the archived, verified Ryū decimal-length implementation on real f32 values. Both tests passed with the exact executable projection and a return-identity sham. Both rejected a wrong, valid JSON numeric string substituted after formatting. A third original numeric comparison passed throughout and never entered the formatter. Each case repeated twice in all six conditions (36 executions). The unit here is one downstream project.

| Full, unchanged upstream test | Correct body and sham, per repeat | Wrong completed return, per repeat |
|---|---|---|
| Float32 round trip | Passed. The formatter used 7 digits for mantissa 7038531 and returned `7.038531e-26`. | Substituting `1.0` failed the original round-trip assertion at line 989. |
| Float map key | Passed. Three actual calls each used 3 digits for mantissa 123 and returned `1.23`. | The first changed return failed the original comparison at line 93. |
| Numeric partial equality | Passed. No formatter or projection call. | Passed. No replacement activated. |

The published serde_json 1.0.143 lock with Ryū 1.0.20 and its compatible override to pinned Ryū 1.0.23 each passed all three tests twice. The observed original, projected body and identity sham also passed all three twice. All 48 registry dependency archives in the original lock were hash-checked. The override preserved every other dependency resolution. Each test ran in the real, complete Cargo integration target with the original fixtures and source. The eligible calls had both the real serde_json serializer and native Ryū float32 formatter on the stack. Every numeric buffer calculation used the correct digit count. The altered condition changed an already completed safe string and therefore identifies dependence on the formatted return. Isolating numerical dependence on a deliberately incorrect internal buffer size would require a different experiment.

The original experiment supplied the executable digit-count body and asked Claude for its contract and proof. The archived local and client Verus receipts report 1 and 2 verified items respectively, both with zero errors. A previous port control matched 3,114 inputs. This study establishes use of that fixed verified body under its domain bound in a real downstream project. It does not demonstrate a new feature, a faster formatter or a proof of the entire serializer. The serde-rs/json and dtolnay/ryu repositories share listed author David Tolnay, so the primary result is a separate-project, same-author integration.



The [independently maintained Palette follow-up](extra-application/RESULTS.md) exercised the same implementation through a second dependency edge. To audit both reports offline, run `python3 -B summarize.py` and `python3 -B extra-application/summarize.py` here with Python 3.11 or later. These commands check the native event receipts and file hashes and compare repetitions. The original Cargo measurements are saved in each study’s receipts directory. The acquisition and native runners record the entire original study recipe, including its November 30 stop time.
