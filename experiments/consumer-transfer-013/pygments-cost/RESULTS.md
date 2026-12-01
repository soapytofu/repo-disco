# The cached Pygments index saved Python instructions across lookups, with no observed end-to-end speedup

Across the same 69 PyMdown Extensions lexer requests, the verified Pygments patch reduced executed Python bytecodes from 4,270,860 to 4,133,171, a 3.22% reduction. The requested aliases, originating application sites and resulting lexer types or exceptions matched at every call. The full sequence and counts repeated exactly in two fresh processes for each implementation. All 59 original renderer cases kept their outputs. The cold index build occurred on the second request, the first nonempty alias.

| Original application lookups | Original bytecodes | Verified patch bytecodes | Difference |
| --- | ---: | ---: | ---: |
| First call, an empty alias | 10 | 10 | 0% |
| Remaining 68 calls | 4,270,850 | 4,133,161 | −3.22% |
| Second call alone, first nonempty alias | 31,734 | 148,142 | +366.82% |
| Last 67 calls after index construction | 4,239,116 | 3,985,019 | −5.99% |

Six unprofiled blocks each ran the original source, a byte-identical control and the verified patch in a different ordering. All 18 native runs preserved the original cases. Relative to the original source, median test-body CPU increased 3.01%, test-body elapsed time increased 3.45%, and full command wall time increased 2.30%. Against the byte-identical control the changes were +2.22%, +2.61% and +2.84%. The test-body wall-time changes against the original ranged from −2.19% to +5.64%. Zero of six blocks met the registered requirement for a 10% reduction in both CPU and wall time against both controls. These local timings describe one application workload; they cannot establish a universal speed difference. The original formal evaluation recorded a 5.64% reduction in attributable line events.

The first opcode counter captured only 2/69 calls with zero counted instructions and failed its completeness gate in all four replays. The final counter accepted the real application's string and null alias inputs and requested opcode tracing at installation as required by the host Python 3.12 interpreter. It matched 69/69 calls in all four replays and retained the tracer in every test body. The timing measurements used the preregistered unprofiled instrument throughout.
