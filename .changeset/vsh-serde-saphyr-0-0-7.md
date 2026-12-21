---
"yamled": patch
---

yamled takes granit-parser 2.2.0, and the `serde` feature takes vsh-serde-saphyr 0.0.7, the releases ctl-core 0.9.0-rc.7 pins, so a program that depends on both links one YAML parser.
The `serde` feature no longer pulls in the snippet renderer or the text encoding tables.

The new reader resolves a few scalars differently, and yamled still writes a string plain exactly when that reader reads it back as the string:

- A string with an uppercase radix prefix, such as `0X1F`, or a signed not-a-number, such as `-.nan`, is now written plain instead of quoted.
- An integer from 65 to 128 bits written with underscores or a radix prefix, such as `1_0000_0000_0000_0000_0000` or `0x1_0000_0000_0000_0000`, now reads as a number, so a string with that text is quoted.

`Document::parse` now accepts a quoted scalar whose next line starts left of its key, or with a tab.
