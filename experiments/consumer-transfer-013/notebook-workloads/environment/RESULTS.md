# Exporting published data-science notebooks with the frozen Pygments addition

The official nbconvert HTML exporter rendered original, unexecuted notebooks in fresh offline processes. An initial environment run stopped on all eight baseline processes because the exporter also inspects its installed templates. The recovery authenticated all 50 installed files against the shipped upstream copies and allowed reading only that additional directory.

| Published input collection | Notebooks | Original code cells | Ordinary lexer lookup calls | Index builds | Original lookup lines | Verified lookup lines | Python index lines | Highlighted code preserved |
|---|---:|---:|---:|---:|---:|---:|---:|---|
| Python Data Science Handbook | 3 | 66 | 7 | 1 | 30322 | 51585 | 29710 | Yes |
| Python for Data Analysis | 3 | 339 | 0 | 0 | 0 | 0 | 0 | Yes |
| 100 NumPy Exercises | 1 | 101 | 5 | 1 | 24994 | 45805 | 23930 | Yes |
| JuliaAcademy tutorials | 3 | 79 | 112 | 1 | 90899 | 59964 | 38089 | Yes |

Each collection ran as one batch in one exporter process. Counts cover the registered public lookup and its Pygments/runtime descendants. A zero reflects a real exporter route bypassing the indexed function. Document authors and book chapters provide independent inputs to one application; they do not add independent upstream libraries. Rendered code-cell fingerprints and complete HTML byte hashes were recorded separately.

The first eligible collection, Python Data Science Handbook, had 6/6 valid unprofiled blocks. The compiled index met the simultaneous 10% CPU and elapsed-time threshold against both controls in 0/6 blocks; the Python index did so in 0/6.
The verified version's median within-block change relative to the original was -1.08% CPU and -1.90% elapsed time.
The python version's median within-block change relative to the original was -0.38% CPU and -0.54% elapsed time.


