# Reproduce the JMESPath correction through jsonfmt

Extract this archive into a new directory. From the directory containing `replay.py`, run

```sh
python3 -I -S -B replay.py --output run.json
```

The replay requires Python 3.11 or later. We tested CPython 3.12.2 and 3.13.5 on macOS arm64. The package supplies all application and test dependencies. The runner checks every input hash, opens a fresh process and working directory for each condition, disables external pytest plugins and the system clipboard, and blocks Python network connections in the workers. It uses the pure-Python backend from the pinned PyYAML release. The original author’s CLI tests and their fixtures run unchanged.

The three published contributor test methods supply 29 input, query and expected-value triples. The replay checks every triple directly against the author’s test method before passing it to jsonfmt’s actual `jf -l jmespath -p` entry point. The ordinary application tests and contributor inputs each run twice on the released provider and each transferred patch. Two additional conditions per patch forward the verified helper’s answer or substitute the release answer at just the eligible disagreements. Both keep the helper running. The output file records individual typed results, helper calls, substitutions, test cases, source bindings, and hashes of captured test output.

To verify the three original proof files and compile their Python modules again, add the path to a Dafny 4.9.1 installation

```sh
python3 -I -S -B replay.py --output run.json --dafny /path/to/dafny
```

This uses one verification core, 3,000,000 resource units and 45 seconds per verification batch. The replay compares the five generated Python files per candidate byte for byte, including the module called by the real visitor. The bundled native application study can run independently of the Dafny installation.

`assets.zip` contains jsonfmt source, its own runtime lock, CLI tests and fixtures, the JMESPath release, public runtime and test dependencies with their license notices, and the contributor's original tests. Each directory under `variants/` contains a transferred visitor, its original Dafny source and its generated Python implementation. `ASSETS.json` authenticates archive members. `SOURCES.json` identifies upstream revisions and release digests, and `EXPECTED.json` records the archived study endpoints. [jsonfmt revision](https://github.com/seamile/jsonfmt/tree/4e136d2452783d94aa66ebe2000a187f75c91be5) · [JMESPath 1.1.0](https://pypi.org/project/jmespath/1.1.0/) · [Contributor tests](https://github.com/jmespath/jmespath.py/blob/4e63e2229a45e6b0adf58dd97fd383837b096e7f/tests/test_search.py) · [Dafny 4.9.1](https://github.com/dafny-lang/dafny/releases/tag/v4.9.1)
