# One externally labeled offset changes the general parser’s answer

Across 40 distinct published timestamps, the generated dateutil addition changed the answer on one. The JSON Schema suite labels `1990-12-31T10:00:00+10:60` invalid. On both dateutil 2.9.0.post0 and 4.0.0, the general parser accepted it and normalized the offset to +11 hours. The compiled helper identified the invalid minute, and the patch raised ParserError. The neutral caller preserved rejection. Restoring the released arithmetic only at that decision reproduced the +11-hour answer while the helper still returned InvalidMinute. Both repeats agreed. [Original labeled suite](https://github.com/json-schema-org/JSON-Schema-Test-Suite/blob/e2a68a15cd490750fd6b95e604e4054d7d978d1f/validation/tests/format-date-time.json)

| Agreement with the published labels | Release | Informed patch | Restored arithmetic |
| --- | ---: | ---: | ---: |
| Generic parser immediately accepts or rejects | 35/40 | 36/40 | 35/40 |
| Generic parser can also materialize the UTC offset | 36/40 | 37/40 | 36/40 |
| Existing ISO parser immediately accepts or rejects | 36/40 | 36/40 | 36/40 |

The two suites supplied 41 eligible occurrences across 40 distinct strings, with 25 labeled valid and 15 invalid. The JSON Schema occurrences improved from 21/26 to 22/26 on immediate acceptance. All 15 TOML occurrences agreed on every build. The patch preserved every previously accepted valid input's components and UTC offset. The general parser continued to reject three inputs labeled valid with leap-second notation. It also initially accepted a labeled-invalid −24-hour offset, then raised when asked for the offset. The existing ISO parser already rejected the invalid offset minute. These outcomes concern compatibility with the published labels. The general parser documents a permissive parsing policy. · [dateutil's parser documentation](https://dateutil.readthedocs.io/en/stable/parser.html)
