# Same-budget generation by proof structure on six held-out tasks

Each row contains the same six mathematical problems, two arithmetic, two sequence and two witness. Each model answered each structural variant once, with at most 1,536 output tokens and 180 seconds per request. The first four success columns use the historical-equivalent local seed 0 scorer. The last column rescored the identical output at seed 101. The other two solver settings matched seed 0 in all cells. All output tokens include reasoning where the provider reported it.

| Model/mode | Structure | Output tokens | Valid format | Spec A | Spec B | Whole repo | Whole, seed 101 |
|---|---|---:|---:|---:|---:|---:|---:|
| Opus 5.5 | shallow, separate | 3,611 | 3/6 | 3/6 | 3/6 | 3/6 | 3/6 |
| Opus 5.5 | shallow, shared | 2,097 | 2/6 | 2/6 | 2/6 | 2/6 | 2/6 |
| Opus 5.5 | deep, separate | 3,488 | 2/6 | 2/6 | 2/6 | 2/6 | 2/6 |
| Opus 5.5 | deep, shared | 1,794 | 3/6 | 3/6 | 3/6 | 3/6 | 3/6 |
| Qwen3.8-27B direct | shallow, separate | 916 | 6/6 | 5/6 | 4/6 | 4/6 | 4/6 |
| Qwen3.8-27B direct | shallow, shared | 250 | 6/6 | 4/6 | 4/6 | 4/6 | 4/6 |
| Qwen3.8-27B direct | deep, separate | 694 | 6/6 | 5/6 | 5/6 | 5/6 | 4/6 |
| Qwen3.8-27B direct | deep, shared | 434 | 6/6 | 5/6 | 5/6 | 5/6 | 5/6 |
| Qwen3.8-27B reasoning | shallow, separate | 9,074 | 1/6 | 1/6 | 1/6 | 1/6 | 1/6 |
| Qwen3.8-27B reasoning | shallow, shared | 9,049 | 1/6 | 1/6 | 1/6 | 1/6 | 1/6 |
| Qwen3.8-27B reasoning | deep, separate | 9,216 | 0/6 | 0/6 | 0/6 | 0/6 | 0/6 |
| Qwen3.8-27B reasoning | deep, shared | 9,216 | 0/6 | 0/6 | 0/6 | 0/6 | 0/6 |

| Model/mode | Within-task comparison at seed 0 | Mean whole-repo difference | Tasks positive / tied / negative | Difference after dropping one task |
|---|---|---:|---|---:|
| Opus 5.5 | shared minus separate | +0.0 pp | 0 / 6 / 0 | +0.0 to +0.0 pp |
| Opus 5.5 | deep minus shallow | +0.0 pp | 0 / 6 / 0 | +0.0 to +0.0 pp |
| Qwen3.8-27B direct | shared minus separate | +0.0 pp | 1 / 4 / 1 | -10.0 to +10.0 pp |
| Qwen3.8-27B direct | deep minus shallow | +16.7 pp | 2 / 4 / 0 | +10.0 to +20.0 pp |
| Qwen3.8-27B reasoning | shared minus separate | +0.0 pp | 0 / 6 / 0 | +0.0 to +0.0 pp |
| Qwen3.8-27B reasoning | deep minus shallow | -16.7 pp | 0 / 5 / 1 | -20.0 to +0.0 pp |

The two differences average over the other factor within each of the six tasks. Leave-one-task-out ranges are sensitivity summaries. They are not confidence intervals. The small numbers, one sample per cell, and large differences in final-answer delivery limit claims about deep dependencies or sharing. At seed 101, the direct Qwen answer for deep, separate Bézout exceeded the resource limit on spec B and the full project, as did the previously supplied reference. No other answer changed its native disposition. [Format, provider stops and native failures](RESULTS.md)
