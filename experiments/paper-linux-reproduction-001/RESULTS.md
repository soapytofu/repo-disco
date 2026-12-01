# The frozen paper packet on Linux

The original ZIP's numerical replay passed. Four of the five native endpoints passed on the local Linux x86-64 image with Python 3.12.16, Node 24.22.3, and Dafny 4.9.1. These covered Pygments, parser allocation, Pandas and the proof-transfer smoke test. The earlier Mac replay passed all five. Both runs were operated by the research team.

The minimatch native test completed its nine TAP assertions. Its module-origin check stopped the process before the required execution trace was written, so minimatch remains unverified on this Linux setup. A separate startup probe of the untouched container runtime showed a preloaded `/proc/.reset` module in both `require.cache` and `process._preload_modules` before any application code ran. Neither the registered observer nor the source tree declares this module. We kept the origin check in force.

The first Linux attempt also identified a packaging issue. The proof checker ran, but the Pygments compilation subprocess could not find Python on its cleaned system path. Exposing the same Python interpreter at `/usr/bin/python3` resolved that endpoint. Both tested Node versions retained the minimatch trace failure.
