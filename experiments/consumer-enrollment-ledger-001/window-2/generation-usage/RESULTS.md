# Actual model use across all assigned library choices

The first choices at 28 libraries used **184 model requests**. The service returned usage for 181. In the 23 library pairs with final provider decisions and complete usage, the consumer-informed agent used a median of **660 fewer output tokens** than its library-only counterpart. The differences ranged from 4,958 fewer to 5,080 more. The informed agent used fewer output tokens at 16 of these libraries and more at seven. All requests used GPT-6.2 Astra, medium effort, a 900-second ceiling and the same maximum of four requests per arm.

| Panel and input | Assigned arms | Dispatched | Returned with token usage | Input tokens reported | Output tokens reported | Reasoning output field |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| First choice, library | 28 | 93 | 90 | 2,062,763 | 78,443 | 7,560 |
| First choice, library + A | 28 | 91 | 91 | 2,091,262 | 75,623 | 10,919 |
| Second choice, library | 13 | 45 | 45 | 943,736 | 41,760 | 3,600 |
| Second choice, library + A | 13 | 44 | 44 | 955,846 | 38,657 | 3,600 |

| First-choice stage | Library requests with usage / sent | Library output tokens reported | Informed requests with usage / sent | Informed output tokens reported |
| --- | ---: | ---: | ---: | ---: |
| Discovery | 28 / 28 | 7,382 | 28 / 28 | 7,867 |
| Selection | 26 / 28 | 15,969 | 28 / 28 | 18,181 |
| First implementation | 24 / 25 | 37,046 | 27 / 27 | 37,307 |
| Repair | 12 / 12 | 18,046 | 8 / 8 | 12,268 |

The three missing usage rows were library-only requests. One selection timed out, one selection was rejected for observed tool activity, and one initial implementation had a dispatch record without a terminal receipt. Their token costs remain unknown. Two further libraries have open provider decisions and are excluded from the final paired cost calculation even though their recorded calls have usage. The remaining 23 complete pairs consumed 72,033 output tokens on 79 library-only requests and 60,306 on 74 informed requests. The two arms can stop after different stages and choose different tasks. These are realized end-to-end generation resources, so the comparison cannot identify a causal token advantage from revealing consumer A.

Seven first-choice libraries admitted only the informed patch. Four have complete usage in both arms. The informed side used 4,958 fewer, 777 fewer, 40 fewer, and 5,080 more output tokens, respectively. At the two libraries that admitted only the library-only patch, the informed-minus-library differences were −962 and +1,374. All seven admitted informed-only patches had zero measured execution in their assigned applications. [Admission and execution by library](../paired/stages/RESULTS.md)

All 13 repeated library pairs had complete usage. The median difference was −269 output tokens, ranging from −4,763 to +3,000. Across first and second draws the audit matched 273 distinct dispatch records, 272 distinct reported service sessions and all 112 previously audited first-choice routing requests. The 71 calls covered by the original 002/004 accounting study matched its prompt and terminal hashes and earlier token fields. Cached input and reasoning output are separately reported service fields. No monetary or total wall-clock estimate follows from the token counts.
