# Current coverage of the paired consumer study

The numbered paired experiments now cover **28 distinct libraries**, 20 Python and eight Rust. Thirteen of the Python libraries received a second selection with the same visible and hidden consumers. This gives 41 library–draw pairs. Seventeen distinct libraries have both arms measured together on the original hidden workload in at least one draw. Three earlier pilot libraries bring the historical total to 31 across the two study designs.

| Scope | Distinct libraries | Library–draw pairs | Expected arm slots | Usable proposals | Provider-verified integrations | Patches measured on their assigned hidden workload |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| First draws in numbered cohorts | 28 | 28 | 56 | 52 | 43 | 41 |
| First and second draws in numbered cohorts | 28 | 41 | 82 | 78 | 63 | 61 |
| Earlier feasibility study, separate design | 3 | 3 | 6 | 6 | 6 | 6 |

The additional library is python-dateutil. Both verified integrations preserved the hidden calendar suite and neither helper ran there. The new parser and UUID consumer workloads use previously frozen choices. Additional application tests can establish genuine use, but each of those choices still belongs to the same library and draw. No enrolled site had a newly completed primary arm decision beyond dateutil at this update.

## Did the originally assigned consumer enter the generated code?

Of the 26 first-draw libraries with both end-to-end results determined, only the informed choice ran at one, only the library-alone choice ran at one, both ran at one and neither ran at 23. Two enrolled Rust libraries have unresolved outcomes in both arms. A subsequent independently enrolled Colorama pair has an original native baseline and a prospective lexical prediction. Its model choices are outside the 28-library snapshot below. [Paired analysis and missing-outcome bounds](paired/RESULTS.md) · [New enrollment](../../consumer-transfer-023/RESULTS.md)

| Scope | Library alone | With consumer A | Both arms combined | Distinct libraries with any entry / any native measurement |
| --- | ---: | ---: | ---: | ---: |
| First selections | 2/18 | 2/23 | **4/41** | **3/25** |
| Second selections | 1/10 | 3/10 | **4/20** | **4/13** |
| All selections | 3/28 | 5/33 | **8/61** | **5/25** |

On seven first-choice pairs, only the consumer-informed addition passed the provider checks. All seven were measured and none ran in the assigned application. Only the library-alone choice passed on two pairs, and one of those additions ran. [Paired progression from proposal to use](paired/stages/RESULTS.md)

Each fraction counts patches with a traced generated-code entry among the verified integrations that received a native measurement on their originally assigned consumer. Across first draws, 15 of 56 prospective arm slots lacked this measurement. Across all draws, 21 of 82 lacked it. The sets of measured libraries differ by arm. Counting measurements alone cannot establish which policy is better.

On the first draw, the informed Pygments choice ran in PyMdown, both docstring-parser choices ran in their hidden application, and a Rust unicode-width helper ran but then fell back to the released computation. On the second draw the informed jmespath and Docutils choices ran, the informed Pygments choice ran again, and the library-only docstring-parser choice ran. The original marker test was inconclusive on both Pygments draws. This accounts for eight directly observed entries and six positive results under the respective registered reach criteria. Later tests that change a returned value or measure resource use answer stronger questions about particular patches.

The November 30 snapshot used 243 source files. Of these, 242 still matched its archived hashes exactly. The single changed file is a progress report for a Rust recruitment frame. All earlier model-arm decisions remained identical in the live rebuild. The original snapshot's own file digest and all new dateutil decisions, provider results and the committed held-out outcome were authenticated. [Original edition](../REPORT.md)
