# Do the generated contracts reject a constant implementation?

Eight of 14 verified additions from the original 16 selection slots had an eligible return type and body. They came from six of eight libraries. Replacing the selected executable body with its registered constant triggered an unproved postcondition in all eight. Seven unchanged registered provider modules passed and never reached the affected export. On the eighth, the changed pluggy library stopped pytest during collection before any original case ran. All unchanged sources verified and reproduced the compiled Python and original native outcomes.

| Provider | Proposal | Export | Replacement | Provider cases | Original calls to export | Native result on constant | Dafny result |
| --- | --- | --- | --- | ---: | ---: | ---: | --- |
| jmespath | Library + A | JsonEqual | false | 44 | 0 | Passed | Postcondition rejected |
| jmespath | Library only | JsonEqual | false | 44 | 0 | Passed | Postcondition rejected |
| toolz | Library + A | InsertIfAbsent | false | 47 | 0 | Passed | Postcondition rejected |
| jsonschema | Library only | MissingIndexes | [] | 15 | 0 | Passed | Postcondition rejected |
| pluggy | Library + A | RetainedIndices | [] | 19 | 0 | Passed | Postcondition rejected |
| pluggy | Library only | RetainedIndices | [] | 19 | 3 | Collection failed | Postcondition rejected |
| attrs | Library + A | ChooseHashAction | 0 | 78 | 0 | Passed | Postcondition rejected |
| idna | Library + A | ContainsInClosedRange | false | 32 | 0 | Passed | Postcondition rejected |

The pluggy library-only integration returned a nonempty sequence on three original provider calls. With the constant empty sequence, pytest called the altered export twice and encountered an internal AttributeError during collection. The original run collected 19 cases and the changed run collected zero. No case-level assertion failure was observed. The toolz method also writes to its set adapter. Replacing its complete body removed this update as well as the conditional return. Its test module did not execute the method. The other substitutions have no declared state writes.

## Broader behavioral checks

Two previously frozen standards panels used three of these exact compiled originals. We ran both original and changed sources twice, keeping each integration’s own Python caller. Both JMESPath originals passed 892/892 language cases. Each always-false variant failed the same six formerly passing cases. The jsonschema original passed 273/273 case/draft observations. Its empty-index variant failed 24 formerly passing judgments. The three registered provider modules had accepted these same wrong binaries. JMESPath’s language data was already vendored by its repository. These broader tests supply concrete counterexamples for two libraries and do not count as additional held-out consumer projects.

The study tests one fixed body replacement per eligible addition. Two of the original 16 slots had no verified implementation, and six verified integrations had no supported unambiguous single-return declaration. The purpose-built provider modules were inexpensive slices of their upstream suites. Their passing a wrong program does not show that the entire upstream test suite would pass. Similarly, rejecting a fixed constant demonstrates a nontrivial consequence of the existing contracts for these substitutions. It does not measure completeness of those contracts or natural error rates.
