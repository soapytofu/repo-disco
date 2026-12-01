# A toolz proposal met the reporter's need and missed the merged contract

A toolz user reported that a progress bar advertised seven items but yielded five. The original 0.12.0 library added two spurious strings to the last batch. Given the reporter's unchanged example, the frozen RepoDisco integration returned precisely the five real integers on both repetitions. Its compiled helper ran once per repetition. The upstream fix took another approach. It raised `LookupError` for an inconsistent length, and the project merged that policy in October 2025. The model patch failed the contributor's test requiring the exception. [Original user report](https://github.com/pytoolz/toolz/issues/602) · [Merged policy and unchanged test](https://github.com/pytoolz/toolz/pull/603)

| Authentic workload | Enrolled release | Frozen integration | Original PR base | Contributor head |
| --- | --- | --- | --- | --- |
| User's example, five actual values and an estimate of seven | Five values plus two padding strings | Exactly the five values | Five values plus two padding strings on PR 603 base | Raised `LookupError` on PR 603 head |
| PR 603, full `test_partition_all` | Failed | Failed at required exception | Failed | Passed |
| PR 639, full `test_partition_all` | Failed | Passed its literal-sentinel cases, then failed at required exception | Failed | Passed |
| PR 639, full `test_partition` | Failed | Failed explicit padding case | Failed | Passed |

PR 639 also concerns a literal input string that happens to equal toolz's internal padding marker. Its `partition_all` test tries two inputs as both sequences and iterators. The candidate reached the later assertion for invalid length after those four checks passed. Its change to `partition_all` leaves the adjacent `partition` API's explicit padding failure in place. PR 639 was open at retrieval. [Upstream PR 639](https://github.com/pytoolz/toolz/pull/639)

We imported the contributor's unmodified test modules and invoked all three changed test functions. The separate issue example ran verbatim with tqdm 4.66.5. Two repetitions on six real provider builds produced 48 workload observations over one frozen model proposal. Another eight diagnostic observations measured helper entry. One earlier collection attempt exited before the coordinator saved the observation because it expected the wrong process-receipt field. It remains archived and outside the outcome counts.
