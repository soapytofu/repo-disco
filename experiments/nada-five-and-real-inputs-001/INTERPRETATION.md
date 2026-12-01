# RepoDisco experiments following the November 24 meeting

The five-repository study and both multi-project pilots ran on Cannon on November 25, 2026. All five direct extension chains verified, 4/12 README runs passed end to end after the evaluator correction, and 6/6 Rust trials verified with an independent caller. Claude Opus 4.5 returned 33 responses (10 for direct extensions, 17 for READMEs and 6 for Rust), totaling 60,334 tokens with zero provider retries.

## Extending the five repositories

On each repository, Claude implemented a first addition at a chosen location and then received the verified source for a second addition. The second addition called the first in all five cases. Dafny verified both additions together with the selected upstream component.

| Repository | First addition | How the second addition reused it |
| --- | --- | --- |
| Dafny libraries | Clamp a value between two bounds | Clamp two values and sum them |
| AWS Encryption SDK | Serialize two 16-bit words | Call the pair serializer and append a third word |
| EVM in Dafny | Read a padded window from an integer sequence | Combine two adjacent windows |
| Verified BetrFS | Split off the last sequence item | Call the split twice to extract the last two items |
| IronFleet | Remove a key from a map | Call the removal operation twice |

Each row represents one predefined task chain. The BetrFS and IronFleet additions are specification functions. AWS verification covered the SDK serialization module against its imported dependency contracts.

## Implementing a feature from a README

The model received a real README, a specified subset of its behavior and a common public interface. Each of three projects had two runs with a supplied helper design and two with a model-chosen design. A successful run had to verify both modules, call the exact saved helper and pass independent executable examples.

| Project | Supplied design | Model-chosen design | Outcome after correcting brace handling |
| --- | ---: | ---: | --- |
| `array-move` | 0/2 | 0/2 | Both supplied-design proofs exhausted the solver budget. Both model-chosen proofs contained an assertion Dafny could not prove. |
| `leven` | 0/2 | 2/2 | Both supplied-design responses omitted the required postcondition. Both model-chosen runs verified and passed all five capped edit-distance examples each. |
| `balanced-match` | 1/2 | 1/2 | Two clients called their saved helpers and passed all five examples each. One client contained a syntax error. One helper had unproved recursive preconditions. |

The two `leven` clients both called `H.LevenshteinCapped(a, b, limit)`. Dafny proved the public result was at most `limit`. The five held-out examples checked the distance on specific inputs. Across all three projects, 3/6 model-chosen and 1/6 supplied designs passed. Each project had only two trials per design.

The original evaluator counted quoted brace characters as syntax and reported 2/12 end-to-end successes. Replaying the four original `balanced-match` helpers with the same proof budget and warning checks verified **3/4**. This brought the verified first stages to **5/12** across all three projects. Only the three previously skipped clients received new requests. The two passing clients invoked `H.FindBalancedRange(s)` and `H.ComputeRange(s)` respectively. The third wrote `if openIdx == -1 {` where Dafny expected `then`, so it never reached behavior testing.

## Verifying existing Rust components

The three components came from TheAlgorithms/Rust (first-occurrence linear search), itertools (combining iterator size hints) and Ryū (counting decimal digits). Each received a Verus-compatible adaptation with a fixed executable body. For each component, one run supplied the postcondition and another asked Claude to write it. Claude also supplied any required proof annotations.

All six implementations verified on the first response. All six held-out callers also verified. For example, the generated linear-search contract let the caller prove that a returned index is the **first** match and that returning `None` means the key is absent. As a control, replacing the postcondition with `true` still let each implementation verify locally and made each caller fail. The caller therefore measures whether another component can rely on the stated behavior.

## Implication for the research question

RepoDisco can now measure two parts of repository growth on real inputs. It can check whether a new component actually uses an earlier verified addition, and whether a model-written contract gives a separate caller enough information to prove a required property. The README results also show why evaluation should distinguish generation errors, solver limits and evaluator errors.

To test how dependency depth or proof sharing affects completion, the next comparison could hold the public behavior and model budget fixed and vary one structural feature across several projects. For example, the same two callers could depend on a single shared helper in one condition and on separate equivalent helpers in the other. Whole-component verification and model calls to completion would give comparable outcomes.

