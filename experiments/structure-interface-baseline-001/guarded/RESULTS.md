# A guard from the public specification repairs the inventory proof

On the overwrite-inventory task, putting the original API calls inside the exact condition already printed in the public postcondition changed verification from 0/4 to 4/4 whole repositories. Both individual specifications had the same 0/4 to 4/4 change. All four repositories express one mathematical identity under different depth and sharing conditions. Across the other eleven tasks, every individual and repository result stayed the same. This retrospective test used existing tasks after their original outcomes were known.

| Deterministic proof body | Held-out A /24 | Held-out B /24 | Held-out whole /24 | Source A /24 | Source B /24 | Source whole /24 |
|---|---:|---:|---:|---:|---:|---:|
| Empty | 0 | 0 | 0 | 0 | 0 | 0 |
| Public guard around empty body | 0 | 0 | 0 | 0 | 0 | 0 |
| Original call order | 20 | 20 | 20 | 12 | 16 | 12 |
| Public guard around original call order | 24 | 24 | 24 | 12 | 16 | 12 |
| Reversed call groups | 20 | 20 | 20 | 12 | 16 | 12 |
| Public guard around reversed call groups | 24 | 24 | 24 | 12 | 16 | 12 |

On the first overwrite specification, the original rule evaluated `s[i:=v]` as a call argument. In the unguarded program Dafny reported “index out of range.” The intervention put the same calls under `if i<|s|`. The second specification used `if 0<|s|` before forming `s[0:=v]`. Verifying both showed that the original order and original arguments sufficed in the guarded body. Adding an empty conditional left the postcondition unproved. Reversing complete prerequisite-and-fact groups produced identical verdicts for every scoring unit.

The other five formerly held-out tasks verified in all four structures with either call order, with or without the guard. In the source-based panel, indexfirst, lastconcat and minmaxsum each passed both specifications and the whole repository in 4/4 structures. Maxmember passed 0/4 throughout. Modshift and slicenested each passed specification A in 0/4, specification B in 2/4 and the whole repository in 0/4. Each of the four nonempty call settings therefore had 12 source whole-repository passes, eight proof failures and four resource-limit outcomes. Guard insertion applied to 10 editable sections across 8/24 held-out inputs and 26 sections across 20/24 source inputs.

The separate archived Opus intervention kept its original branches and local bindings. Calls alone, calls with sequence-split assertions, and calls with both split and multiset assertions each passed 4/4. The other five settings, including calls with multiset assertions alone, passed 0/4. This deterministic intervention recovered all four with the public guard and original calls, without any added local binding or assertion. Those results establish one sufficient proof recipe for this identity and leave its prevalence on fresh mathematical tasks open.

The lock bound all 288 generated answers before native scoring. Each repository used separate A, B and whole-repository checks. The 48 fresh original-rule replays matched their archived verdicts exactly, and 56 groups of byte-identical within-case answers had no disagreements. No format or edit-scope errors were recorded.
