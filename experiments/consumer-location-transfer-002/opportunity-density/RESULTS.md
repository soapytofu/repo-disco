# How often would a random public function be reached?

Among the six original libraries with stable ordinary consumer traces, a single function chosen uniformly from the original public index had a **4.7%** chance of direct execution on average, weighting each library equally. A separate five-library set gave **4.9%**. Both sets contained at least one workable public location at every library. The high probability of missing a particular workload reflects how few of the indexed functions it directly entered.

| Original workload measure | Six original libraries | Five additional libraries | New dateutil pair |
| --- | ---: | ---: | ---: |
| One uniform public function | 4.7% | 4.9% | 4.1% |
| Three distinct uniform public functions, at least one reached | 13.5% | 13.7% | 12.0% |
| One uniform file, then one uniform public function in it | 4.4% | 2.8% | 1.1% |
| One uniform function among those mentioned in the library packet | 14.4% | 10.0% | 0% |
| One uniform function among those mentioned in the library and consumer A packet | 31.1% | 16.7% | 0% |
| Fixed top lexical choice directly reached, library / with A | 2/6 · 2/6 | 1/5 · 1/5 | 0/1 · 0/1 |
| Original agent's chosen function directly reached, library / with A | 0/6 · 1/6 | 1/5 · 2/5 | 1/1 · 0/1 |

For the random rule, the probability of zero direct hits across the six fixed libraries is 74.5%. Across the five additional libraries it is 77.3%. These are exact calculations from the observed index overlap under independent uniform guesses. The agent could select private implementation methods and had to propose a useful verified edit. The direct-entry probability supplies context for location difficulty. It cannot predict the probability that a generated helper verifies, runs or improves an application.

The public candidate counts varied substantially. Sphinx called 93 of 2,227 indexed Docutils entries, and its two candidates with positive votes in the informed packet were both reached. At Pygments the consumer called three of 656 entries. Two of four positively voted entries in the informed packet were reached. The enrichment of the candidate pool did not change either panel's total number of hits from the fixed lexical first choice. One original pluggy workload had a timing-string mismatch. Including it raises the original single-function average to 10.2%. The Dask workload lacked an ordinary control and contributes no estimate. These frame and workload dependencies matter to the interpretation.

Dateutil provides a further example. Only four of 97 public entries appeared in the held-out workload's direct edges. The library-only model chose a private generator outside that index, `rrule._iter`. The native tracer recorded 1,672 direct entry or resumption events at that generator. The generated recurrence helper had zero entries in three scored runs. This is a measurable distinction between choosing a function that runs and selecting a particular branch that its consumer exercises. [Dateutil model and application results](../../consumer-transfer-021/RESULTS.md)

The two original pipeline outputs, both sets of frozen discovery prompts and the hidden native observations were authenticated against their saved digests. An independent exhaustive enumeration of every one- and three-entry choice on indexes of sizes 1 through 13 agreed with the formula. This analysis was designed after the earlier results were known. The 022 follow-up was registered before any model choices there.
