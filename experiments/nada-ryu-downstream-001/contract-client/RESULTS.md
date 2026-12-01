# Can Claude’s contract prove the lengths seen in Palette?

Yes. Verus proved the exact digit length for all five distinct mantissas observed in the original Palette color tests using only Claude’s archived postcondition. The supplied reference contract also proved all five. Replacing either with a range-only guarantee or a vacuous guarantee left every exact length unproved. Each of the four provider implementations verified against its own guarantee.

| Contract available to the blind proof client | Exact observed lengths proved | Provider reverified |
|---|---:|---|
| Claude’s archived bucket-bound guarantee | 5/5 | Yes |
| Original supplied exact-length guarantee | 5/5 | Yes |
| Weakened guarantee of 1 through 9 digits | 0/5 | Yes |
| Archived vacuous guarantee | 0/5 | Yes |

The three contributor-authored Palette tests made 18 calls per repeat. The distinct mantissas were 1, 2, 3, 5 and 8, with 5, 1, 2, 8 and 2 calls respectively. Every observed count was one digit. The unchanged original Ryū calculation, the verified projection and the identity sham produced identical sequences of mantissas, counts and output spellings in both native repeats. These observations cover one digit-length bucket in one downstream project.

Each proof client was newly constructed from one recorded mantissa, called an opaque provider, and asserted only the observed result. The concrete client had no body to inspect and no proof hints. The independently supplied fixed implementation was reverified in separate Verus inputs. Claude’s contract requires an output between 1 and 9 and associates every possible output with its input interval. On these inputs, all outputs above 1 are inconsistent with the contract. As a check, Verus explicitly rejected the deliberately wrong statement that mantissa 1 returns 2. All 25 registered verifier invocations completed with ordinary proof outcomes.

The earlier  already verified the exact bucket formula for arbitrary inputs in the numeric domain. The five new checks connect that result to executed application values and expose what each weakened contract loses.

The Palette tests are original application tests. The five formal clients are researcher-authored checks constructed from those real inputs. The earlier safe string intervention measured application sensitivity to the final formatted value. All native numeric buffer calculations used their original correct lengths.

 ·

A [later, targeted multi-digit screen](multidigit/RESULTS.md) observed a two-digit mantissa in an additional Palette test. It reports that finding and the separate three- and seven-digit serde_json cases outside this five-input panel.
