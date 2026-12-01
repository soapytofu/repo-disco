# Public pandas history for the exclusive range endpoint

All five prospectively named revisions use the same final decision in the helper that tests whether an integer dtype can hold a range. Each checks the start and the exclusive stop. The original release uses the same helper source as the enrolled component. The study measured the public Series behavior on pandas 2.2.2 only. Later source inspection does not establish a later release’s end-to-end behavior or a maintainer’s demand for this change.

| Revision | Commit date | Full helper AST agrees with 2.2.2 | Official source |
|---|---|---|---|
| v2.2.2 | 2024-04-10 | Yes | [Immutable revision](https://github.com/pandas-dev/pandas/blob/d9cdd2ee5a58015ef6f4d15c7226110c9aab8140/pandas/core/dtypes/cast.py#L1944) |
| v2.2.3 | 2024-09-20 | Yes | [Immutable revision](https://github.com/pandas-dev/pandas/blob/0691c5cf90477d3503834d983f69350f250a6ff7/pandas/core/dtypes/cast.py#L1941) |
| v2.3.0 | 2025-06-05 | Yes | [Immutable revision](https://github.com/pandas-dev/pandas/blob/2cc37625532045f4ac55b27176454bbbc9baf213/pandas/core/dtypes/cast.py#L1959) |
| v3.0.0 | 2026-01-21 | Yes | [Immutable revision](https://github.com/pandas-dev/pandas/blob/366ccdfcd8ed1e5543bfb6d4ee0c9bc519898670/pandas/core/dtypes/cast.py#L1850) |
| main | 2026-11-30 | Yes | [Immutable revision](https://github.com/pandas-dev/pandas/blob/451546189d76064678c107ce7e697ccc0d622168/pandas/core/dtypes/cast.py#L1956) |

The registered stopping rule ends the historical search at matching code. No public issue was filed, and these observations supply no maintainer endorsement. [Runtime comparison](../RESULTS.md)
