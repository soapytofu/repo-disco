# Which compiled changes did the original application execute?

Both pandas additions verified on their second implementation attempt and passed provider tests. Both preserved all **17 unchanged application tests** in two fresh processes, including their captured output. Under the registered source rule, neither addition was reached from a direct call by application production code into authenticated pandas production code. The distinction matters for the informed addition, whose compiled member did execute during the test suite.

| Selection input | Raw calls to the compiled member, per repeat | Native tests with raw calls | Calls on the required application production → provider stack | Returned-value test |
| --- | ---: | ---: | ---: | --- |
| Library only | 0 | 0 | 0 | Inapplicable |
| Library plus consumer A | 85 | 14 | 0 | Inapplicable |

Of the 85 informed-arm entries, **84** had an original test on the stack with no authenticated application production frame. **One** had application production on the stack without a direct application-to-provider production entry. Both classifications reproduced exactly. That last observation leaves open a possible indirect route. The recorded raw calls do not show that a value changed an application decision or assertion. No call qualified for the prespecified return intervention. The registered compound endpoint therefore had zero demonstrated successes in this pair; conditional value dependence remains untested.

The first observer considered only the 11 original component files exposed in the source index. After inspecting its raw counts, the scorer reconciled the implementation with the broader registered source rule. The correction admitted all **298** authenticated provider production Python files in the runtime capsule, recalibrated ordinary delegated callbacks and original-test-only calls, and repeated both original and both intact-arm workloads. The original component-level direct calls, line counts and native cases reproduced. The earlier restricted observations remain available. Python calls through native extensions or asynchronous paths may escape this assay.

In the separate location experiment, consumer A's call text identified the one indexed original function that the application entered directly, three times per repeat. Both models chose other original functions. This is one prospectively predicted application selected for overlapping direct use, with two generated additions at the same library.
