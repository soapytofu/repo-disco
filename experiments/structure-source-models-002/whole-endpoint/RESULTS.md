# What whole-repository scoring catches beyond the two individual specifications

In all 24 deep reference repositories, the two individual specification checks still passed after removing the readiness call from the facade. Whole-repository verification detected the resulting precondition error in **24/24**. In all 24 shallow versions, each individual client also included that facade, so both individual checks and the whole check detected it. All 96 failing verifier invocations pointed to the modified facade. The underlying panel contains twelve mathematical problems.

| Fixed reference programs with one dependency regression | Spec A passed | Spec B passed | Whole repository passed |
| --- | ---: | ---: | ---: |
| Shallow | 0/24 | 0/24 | 0/24 |
| Deep | 24/24 | 24/24 | 0/24 |

The import graph explains this result. In the shallow repositories, the union of the two client closures already contains every whole-repository proof obligation. In the deep repositories, direct imports bypass the facade. The whole entrypoint also includes it and checks its correctness and, where applicable, well-formedness. The registered perturbation removed the same preparation call in all 48 programs while preserving every public specification and all model-editable reference proofs. The setup wrapper initially needed its per-case working directories created before Dafny could start. All 144 planned native checks subsequently completed.

In the ordinary, unaltered model data from the original cohort, all 36 native-eligible answers had whole-repository pass exactly when both individual specs passed at the original seed and each of the three sensitivity seeds. The same agreement held for all 48 unaltered reference variants at all four seeds, including the resource failure. The injected regression demonstrates what whole verification can detect. Its occurrence rate says nothing about how often a model causes that regression, and the scored proof prompts protect the facade from model edits. ·
