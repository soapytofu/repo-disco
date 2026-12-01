# Effects of an incorrect parser tie rule on published docstrings

Both accepted integrations and their equivalent controls reproduced the released parser on every successfully parsed input. The two independently compiled wrong variants also agreed on every input. The table compares accepting equal scores with the released choice of the earliest maximum.

| Input stratum | Inputs | Successful parses | Tied maximum | Style tag alone changed | Structured payload changed | Typed metadata changed | Descriptions changed | Default-rendered text changed |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Uniform | 576 | 576 | 359 | 357 | 2 | 2 | 2 | 2/576 |
| Enriched | 450 | 450 | 106 | 104 | 2 | 2 | 2 | 2/450 |

The uniform stratum used up to 96 hash-ranked, multiline docstrings from each of six releases. The enriched stratum sampled the remaining inputs with a documentation-section marker. Neither measures the natural frequency of these inputs across Python users. Each parsed input was run through the released package and the complete library-only and consumer-informed integrations. Results count one selected parser change applied to documentation from six projects.

| Project | Release | Eligible unique literals | Uniform payload / render changes | Enriched payload / render changes |
| --- | --- | ---: | ---: | ---: |
| numpy | 1.26.4 | 1,577 | 0 / 0 of 96 | 0 / 0 of 96 |
| pandas | 2.2.2 | 2,934 | 0 / 0 of 96 | 0 / 0 of 96 |
| sympy | 1.14.0 | 7,316 | 0 / 0 of 96 | 0 / 0 of 96 |
| matplotlib | 3.9.2 | 2,383 | 1 / 1 of 96 | 1 / 1 of 96 |
| click | 8.2.1 | 175 | 0 / 0 of 96 | 1 / 1 of 47 |
| docutils | 0.18.1 | 517 | 1 / 1 of 96 | 0 / 0 of 19 |

The source ledger contains 1,026 enrolled occurrences and 1,026 byte-distinct docstrings across projects. Repeating the release produced identical outcome records. Both generated accepted controls and both equivalent controls preserved all 1,026 successfully parsed results. Unexpected changes on a unique maximum were zero. The actual field changes are attributable to the tie rule relative to the release. The workload projects supply original inputs; this experiment provides no evidence that those projects depend on docstring-parser or prefer the released formatting. · [Original held-out application and its field-level audit](../evaluation/v001-field-semantics/v001-RESULTS.json)

A post-outcome inspection retained all four content-changing source locations. In Click’s original _OptionParser class docstring, both tied strategies extracted one metadata entry. The released first-match choice returned a parameter entry. Choosing the later strategy returned a deprecation entry and changed the composer’s text. In Matplotlib, equal-score choices gave different metadata types in Slider and Artist.set_animated. The fourth case came from Docutils’ RSTState.check_subsection. These labels describe the two actual parses and do not adjudicate which annotation a maintainer intended.
