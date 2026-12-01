# What the two independently generated Pygments indices cost in three real projects

All four compiled variants preserved the exact original outcomes of 68 cases across PyMdown Extensions, Sphinx and nbconvert. Every patched application built its index once in each of two cold runs. The columns report attributable Python lines. The first delivered implementation used ordinary strings. The second delivered implementation used Dafny sequences for each alias. The two crossed adapters changed how the aliases were constructed and looked up while keeping the compiled export fixed.

| Original application | Cases | Release | First, strings | First, sequences | Second, strings | Second, sequences | Ordinary Python (earlier) |
|---|---:|---:|---:|---:|---:|---:|---:|
| pymdown-extensions | 59 | 219,267 | 206,908 | 1,426,190 | 206,908 | 1,426,494 | 185,033 |
| sphinx | 5 | 65,477 | 89,574 | 1,308,301 | 89,574 | 1,308,309 | 67,699 |
| nbconvert | 4 | 99,135 | 121,928 | 1,340,665 | 121,926 | 1,340,671 | 100,053 |

In all three applications the sequence-encoded representation added over 1.2 million executed lines with either builder. Both builders with native strings had the same or very similar application work. The two authentic agent selections both produced correct values yet only the first delivered implementation saved lines in PyMdown. The second increased the line count in all three projects. The ordinary Python column comes from the prior matched study. These are application line counts, not elapsed-time measurements. [Cold constructor CPU measurements](../pygments-construction/RESULTS.md) · [Two-draw returned-value intervention](../pygments-return-use/RESULTS.md)
