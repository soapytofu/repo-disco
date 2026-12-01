# Why the two delivered sequence proofs differed

The task asks Dafny to prove that inserting a value into a sequence and then erasing it restores the original sequence. Qwen used a library lemma on the input. Opus also used it on the sequence after insertion. In the shallow repository, adding just that second call made both previously failing Qwen versions verify. Removing it from Opus broke every variant, even with its explicit slice equalities still present.

| Whole repository | Qwen original | Qwen with second call | Opus original | Opus without second call |
| --- | --- | --- | --- | --- |
| Shallow, shared proofs | Failed | Passed | Passed | Failed |
| Shallow, separate proofs | Failed | Passed | Passed | Failed |
| Deep, shared proofs | Failed | Failed | Passed | Failed |
| Deep, separate proofs | Failed | Failed | Passed | Failed |

In both deep variants, Dafny identified the precondition of the newly inserted call as the remaining error. The deep interface requires establishing readiness for the intermediate sequence. Opus supplied that step. This intervention uses one retrospectively selected mathematical task, four structural variants and the original solver settings. Only the original columns count as model results.
