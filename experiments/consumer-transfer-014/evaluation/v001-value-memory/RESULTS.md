# Two verified additions lower peak allocation on one existing application

Both docstring-parser additions returned the same winning parse as the original library on every observed AUTO call. In this application each addition reduced the largest case’s peak Python allocation by 14,112 bytes (15.32%). This is a secondary measurement registered after both changes missed the primary Python line-count threshold. The independent sample is one library and one held-out application.

## What Dafny proved

The library-only variant passed verification on its first attempt. The consumer-informed variant passed on its second. The informed first attempt declared the running best score without an explicit type. Dafny inferred a natural number from the other branch and rejected the empty-prefix sentinel −1. The accepted revision explicitly typed this variable as an integer. The formal results cover the compiled score comparator and a ghost fold selecting the first maximal score. The application results below test the Python caller, its use of the compiled return value, the selected object and its memory behavior.

## What the original application exercised

Fourteen of its 29 original cases each called the AUTO parser once. Four style parsers returned candidate objects per call. The original implementation retained the candidates and sorted them to choose the earliest maximum score. Both additions updated a current winner, using a formally verified compiled boolean decision at all 56 candidate returns. Three observers agreed on the relationship. The original provider and application source checksums matched, dynamic frames linked application production through the staged parser to each compiled comparator, and perturbing comparator decisions changed unchanged application assertions.

| Comparator condition, symmetric across both additions | Winning parse differs from original | Original application tests failing |
| --- | ---: | ---: |
| Correct strict comparison | 0/14 | 0/29 |
| Equivalent integer comparison | 0/14 | 0/29 |
| Prefer the later candidate on a tied score | 7/14 | 0/29 |
| Always prefer the latest successful candidate | 14/14 | 7/29 |

All seven equal-maximum opportunities changed the full returned parse fingerprint under the tie control. These differences escaped the original assertions. Both semantic repetitions agreed exactly on all 14 input, candidate, winning identity and returned-value fingerprints. A comment-only sham reproduced the original results. Earlier, the separate entry exception changed 14 passing cases per arm. The controlled return results above show that a less intrusive wrong decision also matters to the application.

## Retention and allocation

For every AUTO call, peak co-live nonwinning candidate objects fell from 3 to 1 in both intact arms. The summed shallow sizes of those shells fell from 144 to 48 bytes. Fourteen observed sorts became zero. Weak references let the discarded results die without extending their lifetime. These counts capture objects at style-return and parser boundary events. Nested metadata and strings are excluded from the shell measure.

In five separate randomized blocks, tracemalloc recorded peak tracked Python allocation during each unchanged test’s call phase. Original and sham had identical peak summaries. The table gives the median over blocks. All five paired blocks returned these same two reductions.

| Peak tracked allocation | Original | Library only | Library plus visible application A |
| --- | ---: | ---: | ---: |
| Largest single-case peak, same case in every condition | 92,086 B | 77,974 B | 77,974 B |
| Median peak among the 14 AUTO cases | 6,389 B | 6,237 B | 6,237 B |

The second row is a 152-byte (2.38%) decrease in the median. A post-analysis case check confirmed that all 14 AUTO cases had lower peaks and all 15 other cases had unchanged peaks in every block. Each trial measured one case including its Python test-call plumbing. Interpreter startup, native allocator behavior and process RSS have different scopes.

## Time and primary score

In eight separate randomized blocks, the original module’s 29 test-call phases used a median 3.609 ms of CPU in total. Within-block median CPU differences from the original were −0.051 ms (−1.34%) for library only and +0.025 ms (+0.69%) with visible A. The sham difference was −0.005 ms (−0.12%). The two arms do not show a consistent time improvement on this small workload. Both intact arms increased the preregistered number of Python line events (4,560 original, 4,714 library only, 4,700 informed). The observations support reduced application peak allocation under both proposals. They give no advantage for access to visible consumer A at this site.

The registered design, run order, aggregate and paired block receipts,  and  retain the distinction between endpoints. All 72 conditions and repetitions completed with matching source bindings, collection and offline controls. 72 runs represent one consumer project.
