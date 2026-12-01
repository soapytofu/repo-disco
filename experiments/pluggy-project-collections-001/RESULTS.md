# What pytest collected from real projects with the four pluggy integrations

Pytest listed 138 tests from ten original modules across five measured projects. All four frozen pluggy changes preserved the exact inventories twice at every measured project, giving 20 project–patch comparisons. The two library-only integrations each ran in cookiecutter, Sphinx and SQLAlchemy. On every registered call the helper retained the full index sequence. Forcing it to return all indices therefore supplied exactly the same values. This control had zero opportunities to test dependence on a different return.

| Workload supplied to pytest 7.4.4 | Original collection | Collected tests | Generated calls in each library-only draw | Generated calls in each consumer-informed draw |
| --- | --- | ---: | ---: | ---: |
| Sphinx 7.3.7 | Passed | 5 | 21 | 0 |
| nbconvert 7.16.4 | Passed | 19 | 0 | 0 |
| traitlets 5.14.3 | Passed | 3 | 0 | 0 |
| cookiecutter 2.6.0 | Passed with its declared freezegun test dependency | 14 | 28 | 0 |
| SQLAlchemy 2.0.34 | Passed with a private writable working directory for SQLite | 97 | 3 | 0 |
| menuinst 2.1.2 | Original conda lookup requested a subprocess. Setting its supported conda root allowed collection, but a socket attempt still failed the offline admission rule. | Unscored | Unscored | Unscored |

Of 521 cached archives, nine projects met the source criteria and six distinct owners enrolled. Three had usable original collections in the primary environment. Two more qualified after a separately registered change to the test environment. Pytest is the same application in all five. The different inputs broaden the workload sample without increasing the number of independent application implementations.

Pytest's original directory regression supplied a different filtered return and caught the wrong result. By comparison, none of these successful real project collections exercised an exclusion that removed an index. · [Directory regression](../pluggy-pytest-workloads-001/RESULTS.md)
