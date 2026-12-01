# Two verified pandas proposals on original tests and controlled native inputs

The library-only proposal corrected a reproducible range check in pandas 2.2.2. Of 4,860 bounded integer-range inputs, the release rejected 192 whose members all fit. The sealed program rejected 0 fitting ranges and accepted 0 out-of-range ranges. The real compiled export ran on all 4,860 checks. Both complete replays agreed.

In the public Series assignment panel, all four programs stored the requested values on all 96 cases. Of 48 assignments in which every member fit, the release retained the original dtype on 38 and the verified range patch retained it on 48. The per-input results record all 10 dtype transitions. Nonfitting ranges are a separate stratum. These controlled API calls were chosen from the frozen grid. They are distinct from the original held-out application workload.

The consumer-informed proposal independently chose to accelerate integer-dtype classification. Its computed answer matched the original public API and the NumPy integer-kind rule on 58/58 distinct descriptors, with 58 lookup calls. This measures correctness of the Python bridge on those descriptors. Runtime savings require their own comparison.

The unchanged pandas Series assignment module collected 1,874 cases. The release and both verified candidates each produced 1,466 passes, 399 skips and 9 expected failures. The informed export ran 2,729 times in 690 original cases per repeat. The library-only export ran 153 times in that module. This is pandas' own test suite. Independent application use is measured separately.

The original instrumentation bound generated callables at pandas import. The range helper loads its generated module lazily. A separately frozen observer bound the source and code object at the first real invocation. All initial records were retained. Every case decision and all measured native phase outcomes matched in the two observers. Pure pandas files were authenticated against the installed release RECORD. The 44 installed native extensions were independently matched to the registered runtime inventory.
