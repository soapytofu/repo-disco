# Which matched answers reached the verifier?

Across all 24 assignments, Qwen3.8-27B direct completed 18 whole repositories and Opus 5.5 completed ten. On the ten assignments where both models delivered a parseable answer, Opus completed all ten and Qwen direct completed five. These ten assignments came from only three of the six underlying mathematical tasks. Conditioning on delivery changes the task mix and cannot establish which model would have written better proofs on the other tasks.

| Same assigned tasks, original solver seed | Assignments | Distinct problems | Qwen direct specs | Opus specs | Qwen direct whole repos | Opus whole repos |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| All | 24 | 6 | 37/48 | 20/48 | 18/24 | 10/24 |
| Both delivered a parseable answer | 10 | 3 | 10/20 | 20/20 | 5/10 | 10/10 |
| Only Qwen direct delivered a parseable answer | 14 | 4 | 27/28 | 0/28 end to end | 13/14 | 0/14 end to end |

Opus returned twelve filtered responses without a final answer and two malformed answers. All ten of its parseable answers passed both specifications. Qwen direct delivered a parseable answer on all 24 assignments. One of its whole-repository successes in the third row exhausted the resource budget at solver seed 101. The jointly delivered row was identical at all four seeds. Qwen reasoning delivered parseable answers on two assignments from the same mathematical task and matched Qwen direct on both. One mathematical task supplied variants to both delivery strata.

This retrospective comparison reuses the archived answers and the common 1,536-token, 180-second generation budget. Its end-to-end denominator includes delivery failures. The conditional row describes which native proof checks succeeded when both answers could be checked. [Original classifications, tokens and proof failures](RESULTS.md)

Four of the five native whole-repository differences among jointly delivered answers came from the four structures of a single inverse-splice problem. The fifth concerned shared proofs on a shallow inventory task. In a retrospective code intervention, adding one library-lemma call made both shallow versions of the Qwen sequence proof pass. Removing that call broke all four Opus sequence proofs. [Direct proof-edit comparison](splice-intervention/RESULTS.md)
