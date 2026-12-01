# Which range values did the released pandas tests actually use?

Five complete original modules collected 2,165 cases. Ninety cases directly or indirectly entered the changed check during their original test bodies. There were 198 invocations and 48 distinct input tuples. The accepted implementation, its neutral return control and the release received the same tuples, produced the same decisions on every one and had identical test outcomes in both fresh runs.

| Original module | Cases collected | Cases entering range check | Total calls | Distinct argument tuples | Release/patch decisions differ | False return broke passing cases | True return broke passing cases |
|---|---:|---:|---:|---:|---:|---:|---:|
| series/indexing/test_setitem.py | 1,874 | 81 | 153 | 8 | 0 | Both runs timed out | 0 |
| frame/indexing/test_setitem.py | 243 | 0 | 0 | 0 | 0 | 0 | 0 |
| copy_view/test_setitem.py | 9 | 0 | 0 | 0 | 0 | 0 | 0 |
| indexing/multiindex/test_setitem.py | 28 | 0 | 0 | 0 | 0 | 0 | 0 |
| dtypes/cast/test_can_hold_element.py | 11 | 9 | 45 | 40 | 0 | 9 | 6 |

The cast-focused original module distinguishes both a conservative rule that rejects every range and a permissive one that accepts them all. The Series module passed under the always-accept control and its two full always-reject runs exceeded 120 seconds. The zero substantive differences for the accurate candidate on these natural inputs make the coverage boundary concrete: the controlled panel contains 192 fitting inputs that the release rejected, while the real provider tests sampled different ranges. Individual case phases, constructor calls, timestamps and process hashes remain in the raw observations. [Controlled public Series assignments](../RESULTS.md)
