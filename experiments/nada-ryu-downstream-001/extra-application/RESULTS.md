# An independently maintained Rust color library used the verified projection

Palette 0.7.6’s original color-serialization tests took the full path from Palette’s production alpha serializer through serde_json’s `write_f32` and Ryū’s float formatter to the archived decimal-length body. All three selected tests passed twice with the intact projection and identity control. All three failed their own original assertions twice when the safe, completed numeric return was replaced. Palette lists Erik Hedvall as author and belongs to the Ogeon GitHub owner, distinct from the direct Ryū/serde_json integration’s shared author.

| Original Palette test | Correct source-bound component calls per repeat | Effect of replacing the completed return |
|---|---:|---|
| Serialize an RGBA color | 4 | Its expected JSON contained 0.3, 0.8, 0.1 and 0.5. The altered result had 1.0 in all four fields. Original assertion failed at line 1200. |
| Round-trip the same RGBA color | 4 | The decoded color had four 1.0 fields. The original typed color equality failed at line 1238. |
| Round-trip several alpha-wrapped types | 10 | The first unit-valued color decoded with alpha 1.0 instead of 0.5. The original assertion failed at line 1295; execution stopped after one changed call. |

Five preregistered outer release archives were authenticated. The first ranked candidate qualified and the study stopped after that one project. The other four releases did not receive a native assessment. A complete original Palette Cargo unit-test target was built per condition with its original default features plus its declared `serializing` feature. Execution was restricted to the three preregistered native tests. All three passed twice on Palette’s original release lock (serde_json 1.0.116, Ryū 1.0.17) and on the pinned project chain (serde_json 1.0.143, Ryū 1.0.23). The compatibility lock added memchr 2.7.5, which the later serde_json requires. All other resolved dependency versions stayed the same. There were 30 case executions across five conditions. The two RGBA tests use the same color, and all three tests belong to one project.

The stack, input, digit count and returned text were matched individually at each event. Correct returns were identity-preserving; a safe replacement ran only when the same authentic formatting call had executed the in-domain projection. The experiment establishes runtime use of the fixed verified calculation and sensitivity to the outward-facing formatting result. The numerical buffer calculation stayed correct in all arms. These tests exercise an existing feature and do not measure a new benefit from proof generation.



A [separate opaque-client Verus check](../contract-client/RESULTS.md) tested whether the archived agent contract implied the exact lengths observed in Palette.
