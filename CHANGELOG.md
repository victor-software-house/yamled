# Changelog

## yamled [0.0.15](https://github.com/victor-software-house/yamled/compare/v0.0.14...v0.0.15) - 2026-12-21

- yamled takes granit-parser 2.2.0, and the `serde` feature takes vsh-serde-saphyr 0.0.7, the releases ctl-core 0.9.0-rc.7 pins, so a program that depends on both links one YAML parser.
  The `serde` feature no longer pulls in the snippet renderer or the text encoding tables ([`d8375ea`](https://github.com/victor-software-house/yamled/commit/d8375ea1b44de9fd72cbd1bdec07a833c7ac14c0)).

  The new reader resolves a few scalars differently, and yamled still writes a string plain exactly when that reader reads it back as the string:

  - A string with an uppercase radix prefix, such as `0X1F`, or a signed not-a-number, such as `-.nan`, is now written plain instead of quoted.
  - An integer from 65 to 128 bits written with underscores or a radix prefix, such as `1_0000_0000_0000_0000_0000` or `0x1_0000_0000_0000_0000`, now reads as a number, so a string with that text is quoted.

  `Document::parse` now accepts a quoted scalar whose next line starts left of its key, or with a tab.

## yamled 0.0.14

- The `serde` feature takes vsh-serde-saphyr 0.0.6, the release ctl-core 0.8.0-rc.2 pins.
  A program that depends on both, such as qctl or forkctl, links one serde-saphyr again ([`7851633`](https://github.com/victor-software-house/yamled/commit/7851633d369bf085621baa39e508c46a71632a3d)).

## yamled 0.0.13

- `Node::entries` lists the entries of a mapping with a scalar key, each as the key's text and the node of its value, in the order written.
An entry whose key is a sequence, a mapping or an alias no longer hides the entries after it from a lookup by path ([`cd6f3d4`](https://github.com/victor-software-house/yamled/commit/cd6f3d474481346e05e736a25552af7d8f14bdfd)).

## yamled 0.0.12

- The `serde` feature takes vsh-serde-saphyr 0.0.3, which adds the fork's license attribution and changes no code. A program that also depends on ctl-core keeps linking one serde-saphyr once ctl-core moves to the same release ([`12ec012`](https://github.com/victor-software-house/yamled/commit/12ec012efd72567e6b1576b05d23eabe0de0b3ca)).

## yamled 0.0.11

- The `serde` feature takes serde-saphyr as vsh-serde-saphyr 0.0.2, under the same library name, `serde_saphyr`.
That release is serde-saphyr 2.1.1 with two patches.

Upstream serde-saphyr formats a whole error report while it deserializes, snippet renderer included.
So every binary that read a value through yamled carried annotate-snippets.
The patched release reads the error's kind instead, and builds an alias error's message from the plain text.
A program that also depends on ctl-core now links one serde-saphyr instead of two ([#70](https://github.com/victor-software-house/yamled/pull/70)).

## yamled 0.0.10

- Releases run through verctl's reusable release workflow at 0.5.1: each push to `main` publishes any version commit not yet fully released, and opens or updates the Version PR on `verctl/release/main`. `verify` gains ctl-core 0.6.27's `check:versions`, which fails a pull request that edits a manifest version by hand ([#44](https://github.com/victor-software-house/yamled/pull/44)).

## yamled 0.0.9

- The docs.rs page opens with a quick start, says what a failed edit leaves behind, and lists what each Cargo feature adds, with each feature-gated item marked. docs.rs builds the page with rustdoc warnings capped, so a new nightly lint no longer fails the build ([#38](https://github.com/victor-software-house/yamled/pull/38)).

## yamled 0.0.8

- `TextStyle::Line` now ignores the quotes a replaced scalar already has, as its documentation says: `'It''s here: now'` replaced in one-line style under `Quotes::Auto` reads `"It's here: now"`, and a needlessly quoted `"demo"` reads `demo`.
`TextStyle::Auto` still keeps a quoted scalar's quotes ([#37](https://github.com/victor-software-house/yamled/pull/37)).

## yamled 0.0.7

- New `Quotes`, set per document with `Document::with_quotes`, chooses the quotes every writer uses. `Quotes::Auto`, the default, writes plain text when it reads back, then single quotes for text without an apostrophe, then double quotes for text with an apostrophe and no double quote, then the form with fewer escapes. So an apostrophe is never written as a doubled single quote. `Quotes::Single` and `Quotes::Double` pick one style. A scalar already quoted keeps its quotes on replace.

`TextStyle` now chooses layout only. New `TextStyle::Line` writes a string on one line whatever the node's current style, so `replace_text` can turn a folded or literal item into one line.

One decision function writes block values and flow items alike. It chooses the style from one pass over the text by the reader's own rules, with no parse. A block scalar no longer holds a character only double quotes carry, such as U+2028. New `Document::batch` runs several edits and parses once at the end, and an edit that writes the bytes already there no longer reparses the document.

`Document::batch` accepts the caller's own error type. yamled now builds on serde-saphyr 2.0.0 and granit-parser 2.0.0 ([#33](https://github.com/victor-software-house/yamled/pull/33)).

## yamled 0.0.6

- yamled now requires Rust 1.99.0 (`rust-version`), the pinned stable it builds, lints, and tests on.

## yamled 0.0.5

- A replace refused by a tag, and a fill of an empty value tagged as something other than a sequence, now fail with `Error::TagMismatch` naming the tag, such as `!!timestamp`, instead of `Error::Unsupported`.

## yamled 0.0.4

- An item whose last block scalar keeps its trailing lines (`|+`) can be taken, put, and reordered with those lines, and removing or inserting a key next to it no longer changes its value.

## yamled 0.0.3

- An item added after one whose block scalar keeps its trailing lines (`|+`) goes after those lines, so the earlier item keeps its value.

## yamled 0.0.2

- Reorder a block collection's children through fixed slots, re-indent a block collection, remove from and replace a one-line flow sequence in flow style, and insert a value at an index of a sequence.
- Fix eleven edit defects found by new property and YAML test suite tests: a replace keeps anchors, tags, and key-line comments; block scalars are replaced with their header and the trailing lines they own; empty values, explicit keys, and lists written at their key's column are handled or refused instead of corrupted; no edit panics.

## yamled 0.0.1

- Edit a YAML file in place: address a node by path or JSON pointer, then replace, remove, insert, push, take, or put values while every byte you did not name, comments included, stays as it was.

