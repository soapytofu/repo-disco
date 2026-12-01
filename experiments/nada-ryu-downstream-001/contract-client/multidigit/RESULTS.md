# Multi-digit lengths in original Rust serialization tests

The published Palette HSLuv color test checked the exact JSON for hue 120.0, saturation 80.0 and lightness 60.0. In both native repeats, the original pinned Ryū source and the projected calculation reported the same three calls: mantissa 12 with two digits, then 8 and 6 with one digit each. Both versions passed the application assertion. The other selected test checked a hue string of `10.2` and passed in both conditions without a recorded f32 digit-count call. A source numeric literal alone was therefore insufficient to establish use of this specific helper.

| Real source of the multi-digit input | Input to the helper | Returned digits | Agent contract | Supplied exact contract | Range-only | Vacuous |
|---|---:|---:|---|---|---|---|
| Palette HSLuv hue `120.0` | 12 | 2 | Proved | Proved | Proof failed | Proof failed |
| serde_json’s original float map key `1.23` | 123 | 3 | Proved | Proved | Proof failed | Proof failed |
| serde_json’s original f32 round trip `7.038531e-26` | 7038531 | 7 | Proved | Proved | Proof failed | Proof failed |

The source screen covered 122 authenticated Palette Rust source files. It found 21 lexically eligible named serialization tests in 19 files, including the three earlier primary cases. Three additional functions had a concrete decimal-point literal with more than one significant decimal digit. We executed the first two in the registered path order and retained the third as untested. This targeted lexical count omits macro-generated tests, nonliteral computations and serializer aliases. The new Palette measurement represents one exploratory additional reached test from the same previously studied application. The two serde_json observations came from the frozen primary serializer assay, whose author also maintains Ryū.

Each row generated four source-bound static proof clients with the same real mantissa and expected count. All 12 returned normal verifier judgments. These new clients link the archived contracts to multi-digit values observed in native execution. The prior general proof already covered the numeric domain. This supplement leaves the original three-case Palette result intact.

 ·
