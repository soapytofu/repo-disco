# Independently sampled contributor regressions

Thirty historical pull requests from six Python libraries were screened in a frozen order independent of the model proposal wording. Two merged pull requests supplied three changed, runnable test functions. Two functions distinguished their true pull-request base from head. One of those two functional regressions could also be scored on the frozen release used by RepoDisco.

| Contributor regression | Actual PR base → head | Frozen release and RepoDisco integrations |
| --- | --- | --- |
| pyparsing remembers where a match starts after leading whitespace, including for alternation | Assertion failed at offset 0 instead of 3 on the base, then passed on head | The complete donor module imported a warning class absent from the older release. A standalone native replay of the identical test, assertion mixin and original setup reproduced base and head. The release and all three admitted integrations reported offset 0 and failed twice. None entered a compiled helper. The fourth model choice had no admitted patch. [Contributor PR](https://github.com/pyparsing/pyparsing/pull/638) |
| pluggy removes a distribution entry when its plugin is unregistered | Contributor assertion failed twice on base and passed twice on head | The release and all four integrations lacked the contributor test's newer public distribution-listing method. Their exception prevents a behavioral score. [Contributor PR](https://github.com/pytest-dev/pluggy/pull/767) |
| pluggy leaves an already-blocked registration blocked | Both base and head passed twice | The release and all four integrations passed twice. The assertion does not distinguish the contributor change. [Contributor PR](https://github.com/pytest-dev/pluggy/pull/767) |

This is one assessable historical behavior on the releases actually used for generation, with zero fixes among three measured proposals. It complements the proposal-guided search that identified genuine corrections in other features. Its sampling loss is large. Open pull requests, nonfunctional changes, excluded topics and APIs missing on the older releases do not count as unsuccessful model choices. These are authentic upstream tests and add no human ballot or independent model draw.

