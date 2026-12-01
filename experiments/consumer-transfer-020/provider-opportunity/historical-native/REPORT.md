# An accepted Matplotlib optimization on a historical native release

On Matplotlib 3.7.0, TailEstim’s original plotting test caused 24 calls to `Axes.get_window_extent`. Each call crossed two historical deprecation wrappers. The release performed **48 calls to Python’s `inspect.Signature.bind`**, and the transplanted candidate performed **zero**. Returning an empty interval from the real compiled Dafny calculation restored all 48 binds. Restoring its actual return removed them again. The original test passed in every arm, including its assertions on the figure, the 3-by-2 axes array and their identity.

A second project, Matplotlib ScaleBar, supplied a different observable. Its published example rendered four labeled scale bars to the same **22,294-byte PNG** in every matched run. It induced 12 baseline binds, all of which followed the same intervention and restoration pattern. The synchronous call stacks distinguish the two projects. TailEstim’s own production function `make_plots` was on the stack for all 48 wrapper calls. The ScaleBar test and example invoked the renderer from an external workload. ScaleBar production code did not appear on the synchronous stack at those targeted calls. TailEstim was the application supplied to the original consumer-aware selector. ScaleBar was a separately nominated and independently authored corroboration project.

## Matched native measurements

Each number is the number of actual calls to `inspect.Signature.bind` directly from the targeted wrapper while the original pytest case or documentation script was executing, in one fresh process. Two complete series gave the same counts in opposite dispatch orders. Each row covered one original case or script. Sixty profiled executions and ten additional unprofiled executions passed.

| Original workload | Release | Byte-identical sham | Intact | Same-return shim | Empty interval | Exact restoration |
|---|---:|---:|---:|---:|---:|---:|
| TailEstim 0.5.0, `test_tail_estimator_set_plot` | 48 | 48 | 0 | 0 | 48 | 0 |
| ScaleBar 0.8.1, `test_warnings` | 6 | 6 | 0 | 0 | 6 | 0 |
| ScaleBar 0.8.1, published `doc/example_location.py` | 12 | 12 | 0 | 0 | 12 | 0 |
| Matplotlib 3.7.0, `test_align_labels` | 12 | 12 | 0 | 0 | 12 | 0 |
| Matplotlib 3.7.0, `test_title_text_loc` | 6 | 6 | 0 | 0 | 6 | 0 |

Every program still made the same number of calls through the affected wrappers. The release decorates each underlying method twice, once for `args` and once for `kwargs`. Only the Axes method ran in these cases. The compiled function initialized the two Axes and two Figure wrappers once each as Matplotlib loaded, yielding the inclusive positional interval `(1, 2)`. Both return shims called the real generated program. The neutral shim returned the original tuple. The adverse shim returned `(1, 0)`, which makes the fast-path condition false. The restored arm used the unchanged generated method directly. The compiled decision was made at decoration time and reused during real application execution. Collection or wrapper-initialization work is excluded from the bind counts.

The measured geometry of every actual bounding-box return matched in both series. The observer fingerprinted numeric state already present in the returned objects, without calling a transform accessor. When the documentation script imported Matplotlib inside its measured body, the candidate also produced four `None` returns from its explicit zero-argument decoration-time initialization. The raw observations retain these separately. Both original methods return `self.bbox` when an actual extent is requested.

Across each workload’s 14 matched and unprofiled runs, the original case identities, pytest phases, script stdout/stderr, Python warning sequences and emitted file hashes agreed. ScaleBar’s warning test passed its original `len(record) == 0` assertion. The harness also observed the same two wrapper/framework warnings in every arm, one from Matplotlib’s deprecated cleanup decorator during collection and one from pytest’s deprecated `warns(None)` usage. Other matched workloads had no observed Python warnings. The ScaleBar example’s PNG SHA-256 was `c8f92a42eb9b14e3da849c668fd9f71a6753e46adfb02e46281853846f6f13eb`.

TailEstim’s numerical bootstrap sometimes emitted Python *logging* messages with different multiplicities across fresh processes. The 14 ordinary runs produced five captured-log fingerprints. Its test seeds the legacy NumPy generator, while three production methods create unseeded `numpy.random.default_rng` instances. After observing this variability we separately registered one fresh original capture of the three real PCG64 starting states and two six-arm replays of those states. All 12 replays agreed on captured logs, warnings, pytest outcomes, returned geometry and the 48/0/48/0 bind contrast. The intervention left TailEstim’s original test and calculation in place.

## Selection and exclusions

The current selected component, current candidate and four historical decorator sites were known before historical tests ran. The matched families were then chosen using original-release native reach only, before any patched run. The documentation output check was registered after original reach became known. The method targets an opportunity-positive historical release, with separate local, corroboration, and provider source frames. This is a compatibility replay with the named external releases. It does not establish which releases users had installed together in 2023.

| Source frame | Frozen families | Original native outcome |
|---|---:|---|
| Local ordinary external inventory | 5 | Four of 84 releases met the base dependency and attribution criteria. Six source families ranked, and five fit the project quotas. TailEstim’s error-handling test passed with zero target calls and its plotting test passed with 48. One topology-data bootstrap fell outside the registered resource scope. Two Stable Baselines cases required a Torch wheel larger than the remaining archive allowance. |
| Three named external corroboration releases | 3 | ScaleBar supplied a passing warning test with 6 binds and a passing published script with 12. A second original script failed on an absent `grace_hopper.png` input. The adjustText source tag exceeded its acquisition cap and the pinned brokenaxes wheel lacked the tests and an exact tagged source fallback. |
| Original Matplotlib tests | 6 | Of 21 ranked families, five of the selected six passed, with 12, 6, 24, 4 and 0 original binds in source order. One original PGF test required an external TeX executable. The first two qualifying families entered matched follow-up. |

The separate optional-plotting extension used the same source inventory after the primary results were known. Four releases declared a compatible named plotting extra and passed the source screen. Of 406 ranked source families, six original pandas/xarray families were frozen. Three pandas families passed (four parameterized test cases), as did two xarray families (ten cases). The sixth family failed in the original xarray and Matplotlib combination on an unexpected `ds` keyword in `PathCollection.set`. None of the 15 collected cases reached the target wrappers, so no patched comparison was opened in this frame. The local and named corroboration frames retain their separate denominators.

A separate source search found zero explicit Figure-receiver calls under its registered expression grammar in the eligible original external and Matplotlib source workloads. That search does not cover all dynamic receiver expressions. Across all matched native executions, Figure wrappers were initialized but no original family called the decorated Figure method. The matching production decorator count is zero in the selected 3.9.2 release and four in the targeted 3.7.0 release. These results establish conditional elimination of native Python binding work. Workload prevalence, contemporary adoption and wall-clock improvement remain unmeasured.

## Source and replay

The 3.7.0 ARM64 wheel and source distribution came from PyPI. The transplant copied all four insertion blocks from the accepted 3.9.2 integration into the historical `delete_parameter` and checked that every original line outside those insertions remained intact. The exact generated program has SHA-256 `53ba7aae159e59f07fa9cfbe0050bc0563ab3fd739d7aa143e4af4cb1a25d6ed`. The mechanical historical diff has SHA-256 `cc53d69307b74896d934b74e511bc0131e0edb60da257d3f555f6e246c3e082f`. The matched code ran using macOS ARM64 CLT CPython 3.9.6, Matplotlib’s Agg backend and an isolated fresh process per run. Network and subprocess execution were denied. The optional font-configuration probe for `fc-list` hit the same denial in each variant. [Matplotlib 3.7.0 release](https://pypi.org/project/matplotlib/3.7.0/) · [TailEstim 0.5.0 release](https://pypi.org/project/tailestim/0.5.0/) · [ScaleBar 0.8.1 release](https://pypi.org/project/matplotlib-scalebar/0.8.1/)

The 7,330,165-byte Matplotlib wheel has SHA-256 `3d1e52365d8d5af699f04581ca191112e1d1220a9ce4386b57d807124d8b55e6`. The source distribution SHA-256 is `8f6efd313430d7ef70a38a3276281cb2e8646b3a22b3b21eb227da20e15e6813`. The external TailEstim and ScaleBar source distribution SHA-256 values are `14c92c195a546df692de92f1e6fce47012f23b17164f0ee75306e8cc08fb5ad6` and `14887af1093579c5e6afae51a0a1ecc3f715cdbc5c4d7ef59cdeec76ee6bb15d`. The combined retained wheel and source archives occupy 77,508,247 bytes. The study directory with unpacked dependencies occupies approximately 221 MiB on this host. Two preliminary launch/configuration attempts remain with the successful configured observations.

From this study directory on the tested Mac, use a Python 3.12 environment with the project’s `packaging` dependency. The first command audits the saved archive RECORDs, structural source hashes, all 70 matched primary observations, original screens, two entropy-controlled matched series and artifact bytes. The second reruns all six arms on the ScaleBar example using the retained source dependencies and writes fresh receipts to a new directory. The other accepted identifiers are `e03`, `b01`, `p01` and `p02`.

```sh
python -B summarize.py
python -B replay_one.py b03 /private/tmp/scalebar-historical-replay
```

A clean invocation of the second command independently reproduced 12, 12, 0, 0, 12 and 0 binds and the unchanged PNG.

Native execution uses the local macOS ARM64 interpreter and `sandbox-exec`. This study has been run on that configuration only.
