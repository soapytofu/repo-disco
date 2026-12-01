# Structure and native verifier work on six additional mathematical tasks

All 24 matched reference repositories verified in both public closures and as complete repositories. All 72 reference, empty and single-body controls produced their expected outcomes. Fresh reruns reproduced every named solver batch and count in 72/72 closure comparisons. The six underlying tasks adapt ordinary public operations and theorem statements for minimum/maximum, remainder, nested slicing, concatenation, first-occurrence and a maximum-value witness.

| Matched change | Earlier six tasks, whole | New six tasks, whole | New Spec A closure | New Spec B closure | New whole-repo increases / decreases / ties |
|---|---:|---:|---:|---:|---:|
| Deep vs. shallow | +5.9% | +1.5% | -12.8% | -15.1% | 8 / 4 / 0 |
| Shared vs. separate | -12.2% | -3.0% | +0.0% | +13.7% | 0 / 12 / 0 |

Each median covers 12 matched comparisons across six mathematical tasks, two per family. Resource counts come from Dafny 4.9.1 and its configured solver at a fixed seed. The same nine-file scaffold and one or two editable bodies generate the structural manipulation. A single mathematical obligation contributes to both sharing comparisons and both depth comparisons.

| New task | Family | Median whole-repo change, depth | Median whole-repo change, sharing |
|---|---|---:|---:|
| indexfirst | witness | -0.4% | -2.3% |
| lastconcat | sequence | +2.1% | -1.9% |
| maxmember | witness | +2.4% | -6.6% |
| minmaxsum | arithmetic | +2.9% | -5.0% |
| modshift | arithmetic | +18.5% | -1.0% |
| slicenested | sequence | -4.4% | -7.9% |

During reference development, the general modulus proof initially hit the resource limit and the general nested-slice proof lacked an elementwise equality step. Explicit quotient bounds and slice extensionality resolved them under the original limits. Both first-run logs are preserved. The enrollment and public propositions were fixed before these repairs. The evaluated programs adapt the source definitions and specialize generic types; these are controlled reference proofs on one verifier, not proof-generation outcomes for either model.


