# Evidence by independently enrolled library

Each row counts different library tasks. Each library supplies paired model conditions, with the same unseen application used to evaluate both. The two fractions in each stage give library alone and then library with consumer A. The denominator includes paired libraries with both dispositions resolved for that stage. An arm that fails to produce a verified integration has zero delivered use. Its underlying hypothetical performance after a successful retry is unknown.

| Enrollment frame | Nominated | Enrolled | Verified, library alone | Verified, with A | Original consumer used addition, library alone | Original consumer used addition, with A |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Python, original | 20 | 8 | 6/8 | 8/8 | 0/8 | 0/8 |
| Python, independent package sample | 100 | 3 | 1/3 | 3/3 | 0/3 | 0/3 |
| Python, single-case Rich sample | 12 | 1 | 1/1 | 1/1 | 0/1 | 0/1 |
| Python, documented integrations with sufficient baseline work | 10 | 2 | 2/2 | 1/2 | 0/2 | 0/2 |
| Python, documented integrations sharing a caller | 18 | 2 | 1/2 | 2/2 | 0/1 | 0/1 |
| Rust, first sample | 9 | 4 | 3/4 | 2/4 | 1/4 | 0/4 |
| Rust, category sample | 24 | 4 | 1/2 | 2/2 | 0/1 | 0/1 |

**Reading these counts.** The original eight-site Python sample includes one import-only baseline. Removing it leaves 5/7 and 7/7 verified, and 0/7 use in both arms. A model request was interrupted in the independent three-library Python sample. It delivered no patch, but its counterfactual success is unobserved. The four-library Rust sample’s single original-use case entered the new helper and then delegated to its existing implementation. Multiple extra modules, repeat selections, return-path controls, mutants and additional applications for a frozen patch do not add independent libraries to these rows.

The Python comparisons use compiled Dafny library integrations. The single-case Rich workload had one original passing test, three replays and one attributed Python line per replay. The registered minimum saving was 100 lines. Its single provider regression also had narrower coverage. Applying the historical owner exclusion from the earlier cohorts leaves this frame empty. Rust uses Verus and native Cargo tests. Recruitment frames, model-facing inputs and execution mechanisms differ. These counts support within-cohort contrasts. The independent Rust continuation has 18 new nominations in the same category snapshot. Its results are added as pairs are released. This table has no aggregate significance test combining the cohorts.

Separate evidence on genuinely new projects, the follow-up conditional on a reached Python source line, and  measure different questions.

The shared-caller cohort enrolled tomlkit and Pygments. Only tomlkit has a determinate outcome in both arms under the original exception-marker rule. In Pygments the consumer-informed helper ran in all three processes, and a registered follow-up changing one returned mapping reproducibly broke two original rendering cases. The effect on original attributable lines was −5.64%, below the 10% benefit threshold.
