# NOTICE

`glob_match` (`Blood-Libs/glob-match`) is an independent, clean-room pure Blood
implementation of a zero-allocation, linear-time glob and brace-expansion pattern
matcher with capture support.

## Upstream Reference & Algorithm Studied

- **Rust Reference Crate:** `devongovett/glob-match` (`glob-match` `0.2.1`, 17.7M+ downloads on crates.io)
  - **Repository:** <https://github.com/devongovett/glob-match>
  - **Crates.io `glob-match 0.2.1` VCS SHA (`.cargo_vcs_info.json`):** `d5a6c671b73ffdd3b5c5ea5777b6526dba66417a`
  - **Original Author / Copyright:** Devon Govett (`<devongovett@gmail.com>`) and `glob-match` contributors
  - **Original License:** MIT License (`MIT`)
- **Foundational Algorithm:** Russ Cox's linear-time wildcard restart algorithm
  (<https://research.swtch.com/glob>) as adapted for globstars, character classes,
  captures, and nested brace alternation in `glob-match 0.2.1`.
- **Test Vector Heritage:** Bash and `micromatch` / `picomatch` compatibility suites
  ported from the `glob-match 0.2.1` test suite (1,270 assertions across 16 test suites).

## Semantics Implemented

- **Core Matcher (`matcher.blood`):** `glob_match`, `glob_match_bytes`,
  `glob_match_captures_into`, `glob_match_with_captures`, and `extract_captures`
  implementing `*`, `**` globstar (with `/**` coalescing and zero-or-more segment
  matching), `?`, `[abc]`/`[a-z]`/`[!a-z]`/`[^a-z]` character classes (with ASCII fast
  path and Unicode scalar support), `{a,b,c}` nested brace alternation up to
  `MAX_BRACES = 10` levels, leading `!` negation (single and multiple), and `\`
  backslash escaping (`\a`, `\b`, `\n`, `\r`, `\t`, and literal escapes).
- **Pre-Analyzed & Multi-Pattern APIs (`compiled.blood`):** `GlobMatcher` with fast
  exact-literal, prefix, suffix/extension, and minimum-length rejection, plus `GlobSet`
  ordered include/exclude rule sets (`is_match`, `is_match_bytes`, `first_match`,
  `matches_into`, `matches`).

This repository contains no source code copied verbatim from any upstream Rust crate;
all Blood source files are original implementations written in Blood `v0.0.26` and
licensed under the MIT License (see `LICENSE`).
