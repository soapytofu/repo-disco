# Does a two-record search recover a known issue?

The search recovered an explicitly linked issue in the top two for **93 of 147 historical pull requests (63.3%)**. The other 54 pull requests had a documented issue in the candidate set and the search missed it. Each query hid the literal tracking numbers and URLs. With two documents drawn uniformly from the same candidate sets, the expected number of hits was 2.40. This control quantifies how often the original retrieval procedure can overlook an available issue. Its recall on real pull requests cannot establish recall on autonomous model proposals.

The seven frozen archives contained 556 pull requests. A recognized closing reference appeared in 182, and 147 linked to an available earlier issue in the same archive. These queries covered 102 distinct issue targets. Some issues were linked by multiple pull requests.

| Source project | Eligible pull requests | Target found in top two |
| --- | ---: | ---: |
| JMESPath | 20 | 11 |
| toolz | 19 | 13 |
| jsonschema | 20 | 16 |
| pyparsing | 25 | 15 |
| pluggy | 36 | 24 |
| attrs | 18 | 8 |
| idna | 9 | 6 |

| How the search ran | Eligible queries | Top one | Top two | Top five |
| --- | ---: | ---: | ---: | ---: |
| Archived scoring rule with title and body | 147 | 68 | 93 | 121 |
| Title only | 147 | 81 | 98 | 123 |
| Only candidate texts last updated before the query opened | 57 | 24 | 30 | 44 |
| Omit identical normalized titles | 144 | 66 | 90 | 118 |
| Omit records previously retrieved for model proposals | 137 | 62 | 87 | 113 |

A reference in a pull request records an author's association with an issue. A pull request can reference an issue without being accepted or addressing every part of it. The archived candidate set included both issues and pull requests, and the historical query uses a real author's change description. A model's proposal can differ substantially in wording and detail. The results warrant interpreting a missing human-panel match as “neither of the two retrieved records established this need.”
