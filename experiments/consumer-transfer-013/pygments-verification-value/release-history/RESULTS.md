# Did any historical Pygments release require tie-breaking?

**None of the 35 sampled registries had an alias shared by two different lexer rows.** The earliest-match contract proved a stronger property than these published data exercised. Both the compiled correct implementation and the proof-rejected last-match implementation returned the same first row for every alias in every registry.

The fixed sampling rule enrolled the first and last non-yanked stable source release in each 2.x minor line by the cutoff. All 35 qualified, spanning 22 minor lines from 2.0 through 2.21.0 and including 34 registries outside the original 2.18.0 experiment. Tables ranged from 354 to 602 lexer rows and 568 to 927 distinct aliases. Each release's published lookup returned at the first matching row in its runtime iteration order. The measurement preserved the table's source order, authenticated each release against its PyPI source digest and evaluated data without executing release code. The absence of cross-row collisions makes first-versus-last equality independent of historical dictionary ordering.

The other two faults had concrete consequences on every sampled release. Keeping only the first alias in each row omitted 214–327 shipped aliases per release. Assigning every entry to row zero returned 567–926 incorrect rows per release. Both correct controls agreed with every published table. These historical snapshots describe one evolving library. The sample does not establish what an external plugin or a future release will do.

 ·  · [Application tests and verification](../RESULTS.md)
