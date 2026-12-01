# Heap requests in two upstream dashu-int tests

The unedited constructor patch reduced heap requests from **14 to 2** across 14 original constructor calls on the November 29 default branch at `ae9238f6e5608b2d403fd32277ab63d6003c77f7`. The two upstream tests passed on the original and patched dashu-int 0.6.2. Each arm reproduced the same per-call counts on a second run. These are provider-owned tests. The application study tracks external callers separately.

| Original upstream test | Constructor calls | Heap requests, original → patch | Requested bytes, original → patch |
| --- | ---: | ---: | ---: |
| `from_sign_words_normalize` | 7 | 7 → 0 | 168 → 0 |
| `sign_words_roundtrip` | 7 | 7 → 2 | 208 → 80 |

The two remaining heap requests occurred on the positive and negative three-word round trips. The original and patched constructor each requested 40 bytes on both inputs. Across the other 12 inputs the patch eliminated the request. Counts include allocations and reallocations directly inside the constructor on the calling thread. They measure requested bytes per operation and do not establish a wall-clock speedup.

Both original test bodies passed before their constructor calls were observed. Both observed copies retained all assertions. A zero-allocation control and a known 64-byte allocation calibrated each binary. The previously registered complete Linux provider suite and the original paired held-out consumer test retain their separate endpoints.
