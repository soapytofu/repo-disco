# Could a simple rule have located the code that real applications used?

On five additional libraries, a fixed lexical rule named a directly called function on its first guess at **1/5 sites** from the library alone and **1/5** when given consumer A. The two hits occurred at different libraries. Allowing three guesses gave **1/5** and **2/5**, respectively. All five source indexes contained an entry called by the hidden application. Each entry count reproduced in both original workload runs.

| Provider | Direct B-to-provider calls per run | First lexical choice, library only | First lexical choice, with A | First agent-selected location directly called, library only / with A |
|---|---:|---|---|---|
| Babel | 3 | Abstained | `write_mo`, 0 | No / no |
| Marshmallow | 210 | `Nested.__init__`, 6 | `ValidationError.__init__`, 0 | No / no |
| TOMLKit | 5,303 | Abstained | `comment`, 0 | No proposal / no |
| Pygments | 145 | Abstained | `get_lexer_by_name`, 69 | No / yes |
| docstring-parser | 28 | Abstained | Abstained | Yes / yes |

On Pygments the informed model and the informed lexical rule both found the public lexer entry. The independently implemented and verified model proposal subsequently supplied lexer choices to multiple applications. On docstring-parser both model arms selected the original parser function, which the held-out workload called directly 14 times. Neither lexical arm cast a vote there. On Marshmallow the library README alone identified an entry, and A's second and third lexical guesses also reached that application. Neither model chose one of its directly called entries.

Counting every assignment, the first-draw model selected a directly used location at **1/5** sites from the library and **2/5** with A. One first-draw library-only session had no foreground proposal. The agent had to propose a verifiable addition as well as name a location. The lexical rule only named a location. These five previously studied library pairs were selected for measurable provider traffic, and the last three had a known A/B overlap by design. The between-arm discrepancies involve individual library sites. They give no reliable estimate of an average context benefit.

The rule, established in the original eight-library study, was carried over unchanged. All ten public predictions were frozen before the new scoring pass. The investigator knew earlier agent outcomes. Both baseline native repeats and the original model's caller quote were independently authenticated. The direct-entry comparison credits neither a line reached through a different function nor a generated helper merely because the selected library entry ran.
