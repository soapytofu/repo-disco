# Four autonomous choices reproduced a change pluggy maintainers shipped

When a plugin registers a hook under an alternate name, the hook's owner can differ from what a Python attribute lookup suggests. All four previously frozen RepoDisco choices for pluggy 1.0.0 proposed filtering hook implementations according to their registered owners or inclusion masks. An independently submitted upstream fix addressed precisely this case. A different account merged the upstream change on September 18, 2026, before any of the four model choices. The merge is an ancestor of the 1.7.0 release tag. [Upstream PR 695](https://github.com/pytest-dev/pluggy/pull/695)

The contributor's original assertion registered three plugins and asked for all implementations of one hook except the alternate-name owner's. The expected return was `[2]`. We ran the unchanged test function with its original fixture body directly against the actual library packages. This keeps versions of pluggy used internally by pytest outside the test. The original PR base and study release both failed twice. The contributor head passed twice. Each of the four model integrations also passed twice.

| Subject tested | Original assertion | After forwarding the generated result intact | After retaining all indices instead |
| --- | --- | --- | --- |
| Enrolled pluggy 1.0.0 / PR base | Both failed | — | — |
| PR head | Passed | — | — |
| First draw, library only | Passed | Passed | Failed |
| First draw, with consumer A | Passed | Passed | Failed |
| Second draw, library only | Passed | Passed | Failed |
| Second draw, with consumer A | Passed | Passed | Failed |

Each model's Dafny-generated helper returned `[1]` for two registered implementations. Substituting both indices restored the assertion failure. Two implementations also processed an empty wrapper list. The four choices represent one library and one historical need. Its original held-out consumer workload had zero entries for all four additions. Twelve archived discovery, proposal and implementation prompts contained zero explicit mentions of the PR identifier, URL, title, test name, author or commit hashes. Prior model exposure to public source remains possible.

The original two-record audit missed PR 695. A different later PR in the supplemental search cited it when discussing a subsequent live-registration regression. We followed that citation retrospectively and checked the original source, test and release. The four results supply additional evidence outside the primary top-two reviewer panel. They demonstrate agreement with a change the upstream project shipped. Maintainers reviewed their own contributor's implementation.
