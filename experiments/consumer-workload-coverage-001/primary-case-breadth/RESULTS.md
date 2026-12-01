# How many of the four observed entries would a smaller case sample retain?

The original workloads contained four physically entered first-draw patches among 41 measured patches. If each provider contributed **one uniformly sampled passing case from its recorded workload**, the expected count would be **1.98 of those four hits (4.84% of 41)**. With up to three distinct passing cases per provider it would be **2.80 hits (6.83%)**. The full workloads yielded 9.76%. All calculations condition on the cases and execution histories already observed.

| Original measured patch | Passing cases with a physical entry / passing cases | Chance of retaining entry with one case | With up to three cases |
| --- | ---: | ---: | ---: |
| Pygments, with consumer A | 1/59 | 1.7% | 5.1% |
| docstring-parser, library alone | 14/29 | 48.3% | 87.5% |
| docstring-parser, with consumer A | The same 14/29 | 48.3% | 87.5% |
| unicode-width, library alone | 1/1 | 100% | 100% |

Pygments ran its generated index builder once in each of three original intact repetitions. All 59 cases passed. Three cases made direct calls into Pygments, of which one entered the generated builder. A lookup can use a previously constructed index without entering the builder again. For each docstring-parser arm, all three primary repetitions recorded 56 generated calls. The primary observer retained only three example stacks. Two subsequent intact semantic replays of the same workload recorded all 56 compiled calls by case. Those 14 cases were all the ones with any direct call into docstring-parser, and the same 14 failed under each original entry trap. The Rust helper entered its fallback path in the sole assigned case. These are counts of generated-code entry, with each distinct patch contributing at most one hit. [Primary endpoint definitions](../../consumer-enrollment-ledger-001/window-2/RESULTS.md) · [Parser replay](../../consumer-transfer-014/evaluation/v001-value-memory/RESULTS.md)

## Baseline exposure

Across the 20 Python providers, original passing case counts ranged from **1 to 98** with a median of **16**. The number of passing cases with a recorded direct application-to-provider call ranged from **0 to 59** with a median of **6**. Distinct observed provider entry points ranged from **0 to 103** with a median of **3.5**. The medians summarize three different distributions. Giving providers equal weight, one passing case had a 67.0% chance of containing a recorded direct call and up to three cases had an 81.0% chance. After excluding the documented import-only Dask site, these were 70.5% and 85.2% across 19 providers. Excluding the pytest elapsed-output discrepancy as well gives 68.8% and 84.4% across 18.

Workload size and breadth differed even within the oldest cohort. Three Sphinx cases entered 103 distinct Docutils callee identities and the one measured patch never ran. Ninety-eight referencing cases yielded two distinct attrs targets and the one measured patch never ran. On a later provider, the 59-case Pygments workload entered three direct targets and one of two measured patches ran. One Rust case sufficed to observe a physical entry. Test count alone does not determine how much of the provider is exercised.

| First-draw stratum | Enrolled providers | Providers with a measured patch | Physical hits / measured patches | Unmeasured prospective slots |
| --- | ---: | ---: | ---: | ---: |
| One passing case, Python and Rust | 10 | 7 | 1/12 | 8 |
| Multiple passing cases, Python and Rust | 18 | 18 | 3/29 | 7 |
| Python, at most one passing case with a direct call | 3 | 3 | 0/6 | 0 |
| Python, multiple passing cases with a direct call | 17 | 17 | 3/27 | 7 |
| Python, zero or one distinct direct target | 5 | 5 | 0/9 | 1 |
| Python, multiple distinct direct targets | 15 | 15 | 3/24 | 6 |
| Rust, direct-target and direct-call-case measures unavailable | 8 | 5 | 1/8 | 8 |

Read each pair of strata as a separate partition. Every Python provider had at least one measured arm. The three Python hits came from two providers, with two from the same 14 parser cases. Fifteen of the 56 prospective slots lacked a measured patch, and three of 28 providers had neither arm measured. The sampler makes no claim about those missing outcomes. The Rust enrollment assay required one exact original test to pass twice with consumer and provider execution above a zero-test startup control. Six providers have local case-level qualification receipts. Two unresolved providers have masked public enrollment attestations. Rust source-region coverage supplies no count of Python-style immediate call targets. [Arm availability](../../consumer-enrollment-ledger-001/window-2/RESULTS.md)

## Interpretation and reproduction

For a provider with N passing cases and h cases entering the addition, the chance of observing at least one of those entries in a sample of k cases is 1 − C(N−h,k)/C(N,k), using k = min(budget,N). The calculation gives both arms the same case sample and sums the expected patch detections. No independence between arms is needed. The other 37 measured patches recorded zero entries on their complete workload. The calculation cannot uncover a new hit among them. Rerunning cases in isolation can change process state, cache contents, and test ordering. A broader workload could reach previously missed additions. Its yield is unknown.

The Python counts use ordinary call-phase events within each archived observer's coverage. The first eight sites use one strict trace with an untraced reference, compared to the original primary case identities and outcomes. The other twelve use two agreeing enrollment traces. The 018 observer filters synthetic and local callee names. The 020 observer distinguishes whole-provider entry from entry into the single model-facing component; the table counts the whole provider. Distinct direct callees can lead to many different internal paths. Native/C execution, unobserved paths and the number of callable targets in an entire package have no common denominator here. The case totals count original runner IDs and include distinct parameterizations. The Dask row excludes one unexpected pass and one skip, leaving 92 ordinary passes and zero ordinary direct calls. At 013/w001, one skipped case made one direct call. Excluding that case leaves 5,303 calls across 12 passing cases. These workloads were selected under different criteria, so the breadth strata describe this cohort and do not identify an effect of adding tests.

Run `python3 -B analyze.py --check` from this directory in the full archive to verify the saved result. Running `python3 -B analyze.py` regenerates it. The extractor reads qualification and original-workload receipts, checks source digests and agreeing baseline measurements, then verifies every enrolled arm's original count against the frozen execution ledger. The published per-provider output uses masked IDs and receipt hashes. No model, external service or application rerun is required.
