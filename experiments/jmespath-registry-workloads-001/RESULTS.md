# Two new applications called JMESPath in their own tests

Nodestream and BYOC reached JMESPath through their original application code. Neither application's selected tests compared JSON containers. Across two processes per build, the release and all three frozen model patches produced the same individual test verdicts and exactly the same per-case call counts.

| Consumer and upstream workload | Original case results per build | Passing cases entering JMESPath through application code | Compiled searches from application code | Entries into any verified equality helper |
| --- | ---: | ---: | ---: | ---: |
| Nodestream 0.12.4, three original transformation and value-provider modules | 15 passed | 10/15 | 17 | 0 |
| BYOC 0.32.0, three original configuration modules | 95 passed, 1 failed | 1/95 | 1 | 0 |

Nodestream's original tests fetched a team's name and the tags on a project. Six additional compiler calls came directly from test code. BYOC used its configuration parameter to retrieve a nested value. Its existing inherited-parameter exception test failed on all eight runs, including both unmodified releases. The test reported that an exception lacked a direct cause. It made no JMESPath call. In all, 111 distinct original tests ran on each of four installations, with two repetitions. Eleven passing cases went through the actual projects into JMESPath. The tests provide independent application workloads for the same previously studied library and feature. They supply no additional independent library choices.

The two public dependency indexes supplied 100 sampled entries each and 188 distinct names. Screening the first 60 in frozen hash order produced five compatible metadata candidates. Three were excluded during subject review for remote operations or administrative services. The remaining two supplied runnable original tests and different first-party repositories. The two release wheels matched all 141 Nodestream and 19 BYOC production modules. Nodestream's original tests came from the corresponding release tag and BYOC shipped its tests in the source distribution.

The same observer detected the known defect in both real applications when given one previously published contributor input as a separate calibration. In each application the released provider treated `[true]` and `[1]` as equal. All three integrations returned the contributor-expected `false` and called the verified helper twice. This comparison held on both repetitions. The calibration input contributes zero original application tests. [Calibration receipts](calibration/RESULTS.md)

The first static source inspection incorrectly read both archived tar streams at end of file after testing their format. It reported zero files from each, before any native run. The corrected reader rewinds the streams and rejects empty archives. The same two nominations, release files and test-selection rule then produced the recorded native runs.
