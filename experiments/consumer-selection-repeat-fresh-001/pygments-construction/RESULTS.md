# Two verified implementations chose the same index and paid different construction costs

Both original implementations, both crossed adapters and the ordinary Python control produced exactly the same first row for all 897 aliases in the 584-row Pygments registry. Against the first delivered version, the second used a median **6.66 times** as much constructor CPU in ten paired fresh-process blocks (range 6.47–6.79).

| Builder | Alias representation | CPU, median ms | Elapsed, median ms | Map updates | Sequence hashes |
|---|---|---:|---:|---:|---:|
| First verified choice | Python strings (as delivered) | 24.496 | 27.852 | 897 | 0 |
| First verified choice | Dafny sequences (crossed) | 160.241 | 168.201 | 897 | 403,650 |
| Second verified choice | Python strings (crossed) | 24.816 | 27.137 | 897 | 0 |
| Second verified choice | Dafny sequences (as delivered) | 162.118 | 176.298 | 897 | 403,650 |
| Ordinary Python | Python strings | 0.266 | 0.273 | 0 | 0 |

For either generated export, wrapping alias strings as Dafny sequences produced 403,650 calls to the Python runtime's sequence hash. The same exports received zero such calls with ordinary string keys. Each generated export made 897 immutable map updates with a cumulative 401,856 entries in the maps before copying. The crossed measurements isolate a cost of how the adapter encodes keys. These are cold constructor timings. Separate native replays measure the whole application's executed lines.
