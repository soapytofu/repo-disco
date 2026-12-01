# Precision of the first-choice execution comparison

Among 26 libraries with both first-choice outcomes determined, the informed choice alone entered generated code at one library and the library-alone choice alone entered it at one. Both entered at one and neither at 23. The estimated informed-minus-library difference is **0.0 percentage points**, with the paper’s conservative model-based **95% interval of −22.1 to +22.1 points**. The exact paired test gives *p* = 1.00. Terminal nonadmissions count as end-to-end zeros.

**Missing outcomes and sampling uncertainty answer different questions.** Both arm outcomes remain unknown at two of 28 enrolled libraries. Their 16 labeled binary completions give a sharp **finite-panel difference of −7.14 to +7.14 points**. Applying the same interval procedure to each completed 28-library dataset gives an outer envelope of **−30.78 to +30.78 points**. Every completed interval contains zero. The six distinct discordance patterns and their multiplicities appear below. The multiplicities do not assign probabilities to the missing outcomes.

| Informed-only / library-only | Completions | Difference (points) | Completed-data conservative 95% interval (points) |
| --- | ---: | ---: | ---: |
| 1 / 3 | 1 | −7.14 | −30.78 to +18.98 |
| 1 / 2 | 4 | −3.57 | −25.97 to +20.11 |
| 1 / 1 | 4 | 0.00 | −20.67 to +20.67 |
| 2 / 2 | 2 | 0.00 | −25.40 to +25.40 |
| 2 / 1 | 4 | +3.57 | −20.11 to +25.97 |
| 3 / 1 | 1 | +7.14 | −18.98 to +30.78 |

**Original cohort.** The eight original Python libraries had zero discordances and an interval of −42.18 to +42.18 points. The comparable six give −51.83 to +51.83. Omitting either member of their documented cross-site owner overlap gives −58.37 to +58.37 on five. The audit reproduced the existing six- and five-library results. The previous 27-library ledger, before one new Python enrollment, had 25 determinate pairs and an interval of −22.89 to +22.89.

**Source owners.** The ledger authenticates 27 distinct upstream repository owners among all 28 enrollments. All 25 determinate, upstream-owner-authenticated libraries have different upstream owners. Restricting to these 25 retains both discordances and gives −22.89 to +22.89 points. One Python provider has only a distribution identity. The six determinate Rust pairs have public upstream identities and masked consumer identities, so a complete cross-role ownership partition of the 26 is unavailable.

Nineteen determinate Python sites have identified owners in all three roles. Linking sites whenever any of their three source-repository owners coincide yields 15 groups, four containing two sites. Taking one site per group in every possible way yields 16 panels. Eight have zero discordances, difference 0.00 and interval −25.33 to +25.33. Eight retain one informed-only discordance, difference +6.67 and interval −25.25 to +35.65. The sole informed-only site shares an owner with a concordant site. This sensitivity weights each group once and excludes incomplete ownership records. Additional overlap through masked owners could alter the groups.

**Interpretation and replay.** The method forms two 97.5% equal-tailed exact binomial intervals on the two discordant fractions, using all determinate pairs in each denominator. Subtracting opposing endpoints gives simultaneous coverage of at least 95% under independent library pairs with a common outcome distribution. For each direction on the 26, the component interval is 0.048% to 22.150%. The enrollment rules provide no population sampling probabilities. These convenience and eligibility-conditioned libraries cannot establish population prevalence or a population-wide policy effect. Extending the complete-case result to unresolved libraries would also require assumptions about missingness.

Run `python -B audit.py` to authenticate source records and reproduce the JSON with the standard library. Add `--scipy-check` to check every interval endpoint against independent beta quantiles and each conditional test against SciPy.
