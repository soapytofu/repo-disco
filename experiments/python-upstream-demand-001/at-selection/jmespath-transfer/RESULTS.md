# Three frozen JMESPath corrections transferred to the release available at selection

JMESPath 1.1.0 still failed the two nested Boolean-versus-number cases from contributor PR 372. All three model edits made against 1.0.1 applied to 1.1.0 using their unchanged, uniquely matching patch hunks. Their original Dafny proofs verified again at the original resource limits. All three repaired both failing contributor tests and preserved the full 892-case official language corpus. Both repetitions agreed. These are three implementations of one correction in one library.

| JMESPath 1.1.0 build | Contributor methods passed | Official language cases passed | Compiled helper calls during the contributor / official replay |
| --- | ---: | ---: | ---: |
| Released provider | 1/3 | 892/892 | 0 / 0 |
| First draw, library only | 3/3 | 892/892 | 68 / 36 |
| First draw, with consumer A | 3/3 | 892/892 | 68 / 144 |
| Second draw, library only | 3/3 | 892/892 | 68 / 24 |

The older and newer installations came from authenticated releases. Replay accepted only an unchanged diff with unique original context and retained all other newer source. The contributor regressions motivated this follow-up, and the 892 official cases had also been evaluated on 1.0.1. [Patch and proof receipts](INTEGRATIONS.json) · [Native comparisons](PROVIDER-RESULTS.json) · [JMESPath 1.1.0 release](https://pypi.org/project/jmespath/1.1.0/)

## An application that explicitly requires JMESPath 1.1.0

jsonfmt 0.2.8 had been ineligible for the original experiment because it required JMESPath 1.1.0 or later. The original public source matched the distributed Python modules, and each of its seven runtime dependencies matched the application's own lock. Its unchanged CLI module passed **28/28** tests with the release and each transferred patch, twice. Five tests entered JMESPath production through jsonfmt. Three of those tests ran eight compiled queries. None compared two containers or entered the generated equality helper. Captured output matched exactly in 27/28 cases across all eight intact processes and in 28/28 after normalizing only the temporary root.

Using the same real CLI with the contributor's 29 public inputs exposed the difference. The release returned correct typed JSON for **8/29**, and all three transferred patches returned **29/29**. In each patch, forwarding its real result preserved every answer. Substituting the release's answer at 21 eligible comparisons reproduced every original release output and took accuracy back to **8/29**, even as the helper continued to execute. The two workloads provide different evidence about use. The application's own ordinary cases missed the corrected behavior. The explicitly defect-targeted inputs demonstrated its effect on that application's actual CLI. [Outcome summary and original process receipt hashes](CONSUMER-RESULTS.json) · [Published jsonfmt 0.2.8, pinned dependencies and source parity](APP-INPUTS.json)

The standalone archive includes the application and contributor tests, the three proofs, the compiled helpers, and a runner that can repeat the CLI comparisons and rebuild the proofs with Dafny 4.9.1. [Frozen protocol](PROTOCOL.md) · [Replay instructions](portable/README.md) · [Replay archive](portable/jmespath-jsonfmt-replay.zip)
