# Two later Pygments cases built the index when run alone

Running each original test in a fresh interpreter raised the number of PyMdown cases entering the generated Pygments index builder from **1/59 to 3/59**. The full suite built the index on the first of three cases that directly called Pygments and reused it in the other two. All three cases built their own copy under isolation. The separate library-only Pygments patch remained uncalled. In cltoolbox, the same 14/29 cases entered each generated parser comparator under both execution modes. All original test verdicts and per-phase captured output hashes matched the original suite for all three builds in both repetitions.

| Original first-choice patch | Full-module cases entering helper | Isolated cases entering helper | Full-module / isolated helper calls |
| --- | ---: | ---: | ---: |
| Pygments, library only | 0/59 | 0/59 | 0 / 0 |
| Pygments, with visible consumer | 1/59 | 3/59 | 1 / 3 |
| docstring-parser, library only | 14/29 | 14/29 | 56 / 56 |
| docstring-parser, with visible consumer | 14/29 | 14/29 | 56 / 56 |

Each ordinary PyMdown case imported the authentic application. Eight imported the pinned Pygments provider, three made direct calls into it, and the other 51 never loaded the provider in the isolated process. Its verified library-only helper was never loaded during these individual runs. Every cltoolbox case imported the authenticated provider. Fourteen made direct calls to it and exercised the generated comparator, accounting for the 56 verified-helper calls per arm.

The checks used **528 single-case processes and 12 full-suite controls** across two held-out applications. Both native repetitions agreed, including the controls' original per-case direct-call counts and total helper counts. There were no unmeasured cases or missing selections. The conditional probability of finding the informed Pygments helper by uniformly choosing one real test and launching it alone was 3/59 in these runs. A uniformly sampled trace from the existing shared-process suite gave 1/59. This changes the estimated visibility of one existing patch. It adds two independently run tests on its path and no new library or application.

The sample included the two Python sites with first-choice helper entry. The original third positive site used Rust and had one registered test. No count here estimates isolated-case detection across all 28 libraries. Run `python -B analyze.py --save` to authenticate the raw process archives and reproduce the score. Python 3.9.6 and 3.12.2 produced the same stored JSON.
