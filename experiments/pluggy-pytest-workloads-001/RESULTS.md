# A different original pytest workload depends on all four pluggy additions

In pytest's own regression, a directory's local plugin tells pytest to ignore tests in that directory. Pytest should still collect three tests in neighboring directories. All four frozen RepoDisco implementations preserved that behavior. When their compiled helpers deliberately returned every hook index, pytest also applied the local exclusion to two neighbors. It collected one passing test instead of three. The original, unchanged pytest assertion failed twice per implementation.

| Frozen pluggy 1.0.0 integration | Ordinary pytest calls into the target function | Calls into the compiled helper | Calls that filtered at least one index | Original, neutral return, and incorrect return |
| --- | ---: | ---: | ---: | --- |
| First draw, library alone | 66 | 66 | 4 | Passed, passed, failed |
| First draw, with consumer A | 66 | 8 | 4 | Passed, passed, failed |
| Second draw, library alone | 66 | 66 | 4 | Passed, passed, failed |
| Second draw, with consumer A | 66 | 8 | 4 | Passed, passed, failed |

Counts refer to one intact repetition and reproduced exactly in the second. The wrong-return controls delivered a different selection twice before the application stopped early. The original 1.0.0 release also passed the assertion. This workload establishes that pytest consumes the selected indices and that their values matter. It supplies no improvement over the release for these inputs.

We screened the pinned pytest source for original tests involving conftest hooks or a direct reference to the hook proxy, excluding the previously used test module. The rule found 47 functions and enrolled 12 in frozen order. Those expanded to 19 parameterized cases. All 19 passed twice on the untouched release and on each of the four integrations. Only this one case reached the compiled helpers through the application path. The study used 136 isolated native processes, one previously studied application, and no new independent consumer. The original designated test module had an unstable elapsed-time capture and zero observed helper entries. Both results remain visible. [Original pytest regression](https://github.com/pytest-dev/pytest/blob/7.4.4/testing/test_conftest.py#L723-L742)

A separate contributor test on the pluggy library exposes an actual alias-handling defect in the old release. All four implementations correct that defect. The pytest test above instead measures use by a downstream application. [Published upstream defect and original regression](../python-upstream-demand-001/ranks-three-to-five/pluggy-695/RESULTS.md)
