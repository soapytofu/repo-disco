# A correct Matplotlib optimization had no matching decorator in the enrolled release

The informed agent selected a shortcut in Matplotlib 3.9.2's parameter-deprecation wrapper. It applies when the parameter being deprecated is itself a variadic one, such as *args or **kwargs. We found seven statically declared production uses of the decorator across Matplotlib and mpl_toolkits in the enrolled release. None targeted a variadic parameter. The installed release and the authenticated original wheel agreed on every target and source hash. A further two test definitions also used other parameters.

| Original Matplotlib release | Python files | Literal production decorators | Deprecated variadic targets | Variadic targets in tests |
|---|---:|---:|---:|---:|
| 3.4.0 | 283 | 49 | 7 | 0 |
| 3.5.0 | 285 | 34 | 10 | 0 |
| 3.6.0 | 281 | 26 | 11 | 0 |
| 3.7.0 | 290 | 12 | 4 | 0 |
| 3.8.0 | 287 | 5 | 0 | 0 |
| 3.9.0 | 281 | 7 | 0 | 0 |
| 3.9.2 | 282 | 7 | 0 | 0 |
| 3.10.0 | 287 | 5 | 0 | 0 |
| 3.11.0 | 288 | 10 | 0 | 0 |

Four earlier releases did have eligible targets, including calls declared on real figure, axes and rendering classes. Across all nine releases there were 20 distinct file, function and parameter combinations that qualified in at least one release. The only remaining direct references to the decorator were its own partial-application implementation. The census covers statically identifiable use in the shipped Python sources. External callers and dynamic access can add other uses.

The exact verified helper agreed with Python's own signature binding in all 3,654 tested arities across 567 valid variadic signatures, and all 1,218 arities across 189 nonvariadic signatures. On 12 controlled calls through the real Matplotlib decorator, both versions returned or raised identically and emitted the same warnings. On this panel the verified patch reduced calls to signature binding from 12 to nine. The compiled constructor ran twice during decoration. These are controlled examples from the proposal. The independently selected 24-case application supplies a different measurement.
