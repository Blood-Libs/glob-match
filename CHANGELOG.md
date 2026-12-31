# Changelog

All notable changes to `glob_match` (`Blood-Libs/glob-match`) are documented here.

## [0.1.0] - 2026-12-31

### Added
- **Core Types & Helpers (`types.blood`):** `MAX_BRACES` (`10`), `Capture` (`@derive(Copy, Eq, Ord, Hash, Show)` with `new`, `len`, `is_empty`, `slice_bytes`, `slice_str`), zero-allocation ASCII-fast-path UTF-8 scalar decoder, `glob-match 0.2.1`-compatible escape decoding, and `/**` globstar coalescing.
- **Zero-Allocation Linear-Time Engine (`matcher.blood`):**
  - `glob_match`, `glob_match_bytes`, `glob_match_captures_into`, `glob_match_with_captures`, and `extract_captures`.
  - Full `glob-match 0.2.1` syntax: `?`, `*`, `**` globstars, Unicode-aware `[abc]`/`[a-z]`/`[!a-z]`/`[^a-z]` character classes, nested `{a,b,c}` brace alternation up to 10 levels, leading `!` negation, and `\` escaping.
  - Split register-only no-brace fast path, tight literal prefix fast-scan, O(1) trailing `**` short-circuit, SIMD-backed `std.bytes.find_byte` directory/separator jumps, O(n) unclosed-brace guard, and 0-heap-allocation non-match capture path.
- **Pre-Analyzed & Multi-Rule Matchers (`compiled.blood`):**
  - `GlobMatcher` (`compile`, `pattern`, `is_negated`, `is_exact`, `has_braces`, `literal_prefix`, `literal_suffix`, `min_len`, `is_match`, `is_match_bytes`, `captures`, `captures_into`).
  - `GlobSet` (`new`, `with_capacity`, `len`, `is_empty`, `add`, `add_include`, `add_exclude`, `add_matcher`, `is_match`, `is_match_bytes`, `first_match`, `matches_into`, `matches`).
- **Verification Suite:** 32 test suites across `glob_match_tests.blood` (100% of upstream `glob-match 0.2.1`'s 1,270 assertions across all 16 suites plus Unicode, pathological backtracking, invalid-pattern, capture-overflow, `GlobMatcher`, and `GlobSet` suites) and `budget_property_tests.blood` (4 `@budget(max_heap_allocs: 0)` proofs and 5 `std.Tape` property & zero-trap fuzz suites).
