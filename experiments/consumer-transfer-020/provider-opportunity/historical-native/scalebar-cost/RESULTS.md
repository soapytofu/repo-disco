# Did the 12 avoided Matplotlib binds make ScaleBar faster?

54 of 54 original rendering processes reproduced the **same 22,294-byte PNG**. Each of 18 randomized blocks used the released Matplotlib 3.7.0, the verified interval, and the same integrated patch with its interval emptied. Cases ran without a Python profiler, using a fresh font cache and one numerical thread. Times refer to this Mac and this workload.

| Endpoint | Release median (ms) | Intact median (ms) | Intact saving vs release, paired median [95% interval] | Intact saving vs empty, paired median [95% interval] |
| --- | ---: | ---: | ---: | ---: |
| Original example CPU | 843.01 | 838.33 | +0.57% [-0.23%, +1.23%] | -0.29% [-0.82%, +0.48%] |
| Original example elapsed | 843.57 | 839.36 | +0.55% [-0.26%, +1.37%] | -0.07% [-0.67%, +0.79%] |
| Whole process CPU | 1553.30 | 1560.44 | -0.55% [-0.97%, +0.02%] | +0.07% [-0.41%, +0.25%] |
| Whole process elapsed | 1557.05 | 1566.12 | -0.57% [-1.07%, +0.07%] | +0.07% [-0.35%, +0.45%] |

The primary endpoint was CPU time for the original rendering example, including its own imports and image generation. The upper bound was below the registered 5% material speedup. Positive savings denote lower cost with the intact patch. The earlier intervention showed that the application avoided all twelve targeted signature binds. The timing interval quantifies the effect on the complete rendering workload. Blocks are repeated measurements of one historical application example.

The order-statistic intervals use the exact binomial distribution for a median. Absolute medians and paired savings are calculated separately. No trial on a project maintainer’s machine or production deployment was observed. [Binding interventions](../REPORT.md)
