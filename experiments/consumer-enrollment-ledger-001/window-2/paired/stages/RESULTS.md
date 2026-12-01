# Where consumer context changed the first choice

Seven of the 26 fully determined library pairs delivered a verified addition only when the agent saw consumer A. All seven received a native assessment in consumer B, and none ran. Two pairs delivered a verified addition only when the agent saw the library alone. Both received native assessments and one ran. Across all 26 pairs each condition had one exclusive execution and the same library ran both additions. These are retrospective transitions in the original first-choice cohort.

| First-choice outcome | Pairs with known outcomes in both conditions | Both | Only library | Only library + A | Neither | Possible excess for library + A among all 28 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Proposed an addition | 28 | 24 | 1 | 3 | 0 | +2 |
| Passed provider checks | 26 | 16 | 2 | 7 | 1 | +4 to +6 |
| Delivered a patch with a consumer measurement | 26 | 16 | 2 | 7 | 1 | +3 to +7 |
| Ran in the assigned consumer workload | 26 | 1 | 1 | 1 | 23 | −2 to +2 |

Provider checks include integration, proof, compilation and the required provider tests. Each condition could choose its own task. A terminal failure to deliver is zero for the end-to-end execution outcome. Pending provider or consumer observations stay missing. The ranges in the last column enumerate every admissible completion of the enrolled library panel. For the 26 determinate pairs the admission difference was +19.2 percentage points, with a conservative paired 95% interval of −17.7 to +49.9 under exchangeability. The end-to-end execution difference was zero, with an interval of −22.1 to +22.1. The eligibility screen and shared owners limit population inference. [Original paired analysis and uncertainty](../precision/RESULTS.md)

| Second choices at 13 of the original libraries | Both | Only library | Only library + A | Neither |
| --- | ---: | ---: | ---: | ---: |
| Proposed an addition | 13 | 0 | 0 | 0 |
| Passed provider checks | 7 | 3 | 3 | 0 |
| Delivered a patch with a consumer measurement | 7 | 3 | 3 | 0 |
| Ran in the assigned consumer workload | 0 | 1 | 3 | 9 |

Of the three second choices admitted exclusively in the informed condition, one ran. None of the three second choices admitted exclusively in the library-only condition ran. The draws reused the same libraries and workloads. Run `python3 -B stages.py` from this directory to authenticate the stage records and reproduce the tables.
