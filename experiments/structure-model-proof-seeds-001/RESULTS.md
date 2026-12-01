# Can solver perturbations change verdicts on the same generated proof?

All 72 archived assignments were retained. The 36 assignments that delivered an eligible answer supplied 108 native closures. We reran each closure under four fixed configurations (432 native checks). Output tokens count once per model condition. These are six original mathematical problems with four structures each.

| Model and output mode | Original attempts | Output tokens | Eligible whole repos | Solver seed | Specs passed | Whole repos passed |
|---|---:|---:|---:|---:|---:|---:|
| Opus 5.5 | 24 | 10,990 | 10 | 0 | 20/48 | 10/24 |
|  |  |  |  | 13 | 20/48 | 10/24 |
|  |  |  |  | 37 | 20/48 | 10/24 |
|  |  |  |  | 101 | 20/48 | 10/24 |
| Qwen3.8-27B direct | 24 | 2,294 | 24 | 0 | 37/48 | 18/24 |
|  |  |  |  | 13 | 37/48 | 18/24 |
|  |  |  |  | 37 | 37/48 | 18/24 |
|  |  |  |  | 101 | 36/48 | 17/24 |
| Qwen3.8-27B reasoning | 24 | 36,555 | 2 | 0 | 4/48 | 2/24 |
|  |  |  |  | 13 | 4/48 | 2/24 |
|  |  |  |  | 37 | 4/48 | 2/24 |
|  |  |  |  | 101 | 4/48 | 2/24 |

Seed 0 on the fixed Mac host disagreed with 0 archived pass/fail verdicts. Across the three perturbations there were 2 closures with a changed disposition. The machine-readable evidence identifies the task and closure for every difference.

Opus had 14 provider-filtered responses: 12 contained no final answer and two had nonempty text that failed the answer format. Qwen reasoning had 22 responses that hit the output cap before delivering an answer. Every direct Qwen answer passed the format and scope gate. Six direct answers failed native whole-repository verification on the historical run. The native reruns consumed zero model tokens. Comparing Qwen modes uses the existing paired, interleaved generation run. Comparing Qwen with Opus also reflects their different serving conditions. [Reference-proof sensitivity](../structure-reference-seeds-001/RESULTS.md)
