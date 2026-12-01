# Did two more real applications call either verified pandas addition?

Both applications used the original pandas component extensively in their native tests. Neither compiled addition was observed in any completed run. Three of the four application-by-addition comparisons produced stable zeros in the registered primary. One informed-arm repeat timed out. A separately registered observer recovery completed that fourth comparison and again found zero calls.

| Additional application | Original native tests | Original component-function entries per repeat | Immediate application → component entries per repeat | Library-only primary | Informed primary |
| --- | ---: | ---: | ---: | --- | --- |
| C1 | 2 | 90,557 | 0 | Both runs preserved all tests; zero raw entries | First run preserved all tests with zero raw entries; second reached 60 seconds |
| C2 | 48 | 2,728 | 6 | Both runs preserved all tests; zero raw entries | Both runs preserved all tests; zero raw entries |

C1's component use occurred within synchronous calls from original application production code into pandas. C2 used the component both immediately and through other original pandas functions. The two source projects were selected independently of the additions. Out of 2,323 reverse-dependency records, the curator ranked 180, identified 18 eligible releases, found tests in 13, registered 17 modules across 10 projects and attempted four modules across three projects. Two distinct applications qualified. Their original package and isolated staged baselines agreed twice each. This measures transfer of two fixed additions at **one upstream library**.

The C1 recovery ran two fresh originals and both accepted programs twice using one Python tracing stream. It kept the complete original suite, captures and the 60-second limit. All five previously completed primary observations matched across original case phases, source-attributed entries and counts, captured-output hashes and compiled return records. Both recovered informed runs completed with zero raw calls. The first C1 timeout remains a missing primary measurement. No additional application had a qualifying compiled return to perturb. ·
