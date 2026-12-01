# Second prospective Rust library and consumer comparison

Each pair uses one library and two independently maintained real applications. The agent chooses its own addition and caller. The library-only condition sees the library. The other condition also sees consumer A. A separate custodian measures the final implementations on B’s original test twice.

| Provider | Arm | Verifier outcomes in order | Provider admission | Held-out native test preserved twice | Held-out helper entries |
| --- | --- | --- | --- | --- | --- |
| unicase | library only | verifier frontend or unsupported, proof failure | Closed without admission | — | — |
| unicase | with consumer A | verified | Admitted | Yes | 0, 0 |
| uuid | library only | verified | Admitted | Yes | 0, 0 |
| uuid | with consumer A | verified | Admitted | Yes | 0, 0 |
| dashu-int | library only | verifier frontend or unsupported | Repair submitted (64995157) | — | — |
| dashu-int | with consumer A | verified | Admitted on the first attempt | — | — |
| crossbeam-queue | library only | verified | Admitted on the first attempt | — | — |
| crossbeam-queue | with consumer A | verifier frontend or unsupported | Repair submitted (64995176) | — | — |

Provider admission applies to the individual arm. The paired table includes only sites with both decisions sealed for that endpoint. Held-out measurements become available after both arm decisions close.

| Outcome | Completed pairs / enrolled | Library only | With A | With A minus library only, conservative 95% interval |
| --- | ---: | ---: | ---: | --- |
| verified | 2/4 | 1/2 | 2/2 | +50.0% (-88.2% to +99.4%) |
| reach | 2/4 | 0/2 | 0/2 | +0.0% (-88.8% to +88.8%) |
| dependence | 2/4 | 0/2 | 0/2 | +0.0% (-88.8% to +88.8%) |

Dashes preserve pending or unmeasured outcomes. An unverified arm cannot deliver an end-to-end use, and has no conditional native measurement. A nonzero entry count establishes use in the selected application. Dependence also requires the registered entry trap to break its test. These outcomes measure neither project-wide adoption nor speed. Intervals use the original paired analysis and independent libraries as units.
