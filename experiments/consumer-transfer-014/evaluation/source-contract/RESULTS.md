# The earliest-winner contract catches a real tie that the application tests accept

Both independently generated implementations passed Dafny and preserved all 29 cases in the same held-out application. When the score comparator accepted equal scores, seven of the 14 automatic parses selected a different parser result and returned a different fingerprint of its fields. All 29 original cases still passed. We obtained the same result by editing and recompiling each actual Dafny source and by the earlier intervention on the compiled return. Each of the ten fresh application runs confirmed 56 calls to its own compiled comparator.

| Source applied separately to each arm | Programs that verified | Held-out cases preserved per arm | Different winners and returned values per arm |
| --- | ---: | ---: | ---: |
| Original strict comparison and full contract | 2/2 | 29/29 | 0/14 |
| Equivalent strict comparison with operands reversed | 2/2 | 29/29 | 0/14 |
| Accept equality, keep the original contract | 0/2 | 29/29 | 7/14 |
| Accept equality and update the local comparator contract, retain earliest-maximum guarantee | 0/2 | 29/29 | 7/14 |
| Also weaken earliest-maximum to allow any maximum | 2/2 | 29/29 | 7/14 |

With the local comparator contract updated, Dafny identified an unprovable strict inequality about preceding scores in the library-only implementation. In the consumer-informed version it identified the earliest-winner postcondition on the recursive return path. Giving up that guarantee let the same faulty tie behavior verify in both. The two programs establish a property of the abstract score sequence. The real test executions connect their emitted comparators to the surrounding Python loop and its returned objects. A subsequent field audit localized all seven changes to the style tag. The descriptions, metadata and default-rendered text stayed identical. [Field and rendering audit](../v001-field-semantics/v001-RESULTS.json)

This is a targeted test of one library, one application and a known tie condition. Its source edits were frozen after the earlier compiled-return results were known. Two model proposals, ten native runs and repeated test cases do not provide independent estimates of how often formal verification prevents an error. [Earlier semantic and memory results](../v001-value-memory/RESULTS.md)
