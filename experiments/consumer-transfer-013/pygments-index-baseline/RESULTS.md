# Cost of the same alias index in three real applications

Both cached implementations preserved all 68 original test outcomes across the three applications and both process repeats. The Python control used the same first-occurrence algorithm and lazy cache as the accepted Dafny patch.

| Application | Original cases | Original scan | Verified index | Python index | Verified vs. original | Python vs. original |
|---|---:|---:|---:|---:|---:|---:|
| PyMdown Extensions | 59 | 219,267 | 206,908 | 185,033 | -5.64% | -15.61% |
| Sphinx | 5 | 65,477 | 89,574 | 67,699 | +36.80% | +3.39% |
| nbconvert | 4 | 99,135 | 121,928 | 100,053 | +22.99% | +0.93% |

The columns count executed Python lines within attributed original-library calls, including the generated runtime. Both repeats agreed exactly. The verified implementation executed 21,875 more lines than the conventional Python index in each workload. The two shorter workloads incurred a smaller setup cost with the Python index. Only PyMdown Extensions saved work with either implementation.

The two constructors returned the same earliest row for every one of the 897 aliases in the 584-row registry. Over six matched fresh processes per implementation, median isolated wall time was 13.354 ms for the compiled Dafny constructor and 0.191 ms for the handwritten Python constructor. The median within-block time ratio was 69.2× (range 68.3–71.5×). Median constructor CPU time was 13.348 ms and 0.191 ms, respectively. This ratio covers one-time registry construction only.

The compiled runtime updated an immutable map 897 times. The old dictionaries at entry grew from 0 to 896 entries, totaling 401,856 entries presented to first copies. The conventional Python builder inserted rows into one mutable dictionary. This identifies one concrete source of work for this implementation on this release. Whole-process timing for PyMdown showed no consistent speedup.

 ·  · [Whole-process timing](../pygments-cost/RESULTS.md)
