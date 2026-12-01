# Five downstream lockfiles contained the signed-word constructor

Among 25 surveyed dashu consumers, five shipped a Cargo.lock that resolved the public `IBig::from_sign_words` method. All five used dashu-int 0.6.2. Their screened production Rust sources contained **zero direct calls** to this constructor. These five provide the version-matched denominator for the original source observation.

| Packaged dependency evidence | Consumers |
| --- | ---: |
| Resolved 0.6.2, whose signed constructor is public | 5 |
| Resolved an older version whose source lacks the public method | 16 |
| No packaged lockfile | 4 |

The six earlier versions in these lockfiles ranged from 0.3.1 to 0.6.1. Checking each authentic published archive found no public function with that name in its production Rust source. The four packages without a lockfile declared dashu 0.3.x or 0.4.x. The observed 0.6.2 release was published on October 2, 2026. Only five of the 21 known resolutions could have called this API. The existence of a lockfile establishes the available version, and the coverage check looks only for direct source calls.

Two rkyv deserializers in the provider's production Rust code call the constructor indirectly. The default branch also calls it in the Python binding and the in-tree property-test generator. None of the five matching downstream lockfiles contained either the rkyv package or the dashu Python binding. This rules out the two released rkyv routes in those dependency graphs. Independently packaged Python workloads fall outside this downstream Rust frame.
