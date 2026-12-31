# `glob_match` — Pure Blood Zero-Alloc Linear-Time Glob & Brace Matcher

<!-- blood-libs:install:start -->
> **Install (Blood `v0.0.26`):** `blood pkg add github:Blood-Libs/glob-match@v0.1.0 --name glob_match` · Pure Blood (`caps: []`, `0 unsafe`, native + freestanding `wasm32-unknown-unknown`).
<!-- blood-libs:install:end -->

Clean-room, zero-allocation, linear-time **glob & brace-expansion pattern matcher** in pure
**Blood `v0.0.26`** with full semantic parity against
[`devongovett/glob-match`](https://github.com/devongovett/glob-match)
(`glob-match 0.2.1`, 17.7M+ downloads on crates.io, `MIT`).

## Capabilities & Scope

- **Zero-Allocation Core Engine (`matcher.blood`, `@budget(max_heap_allocs: 0)`):**
  - `glob_match(glob: str, input: str) -> bool` and byte-slice
    `glob_match_bytes(glob: [u8], input: [u8]) -> bool` execute in-place directly on the
    pattern without regex compilation or heap allocation.
  - Linear-time wildcard restart state machine (no exponential backtracking on
    pathological patterns such as `a*a*a*a*a*a*a*a*b`).
  - Split register-only no-brace fast path (`match_bool_from`) avoids allocating or
    zero-initializing the 10-slot brace stack unless an unescaped `{` is actually entered,
    paired with a tight literal prefix fast-scan, O(1) trailing `**` short-circuit, and
    SIMD-accelerated `std.bytes.find_byte` directory (`**/`) and separator/literal (`*`) jumps.
- **Zero-Alloc & Owned Captures (`types.blood`, `matcher.blood`):**
  - `glob_match_captures_into(glob: [u8], input: [u8], mut out: [Capture]) -> Option<u64>`
    records every dynamic capture byte span (`*`, `**`, `?`, `[...]`, `{...}`) directly into
    a caller-supplied buffer with **0 heap allocations** (never traps even when `out` is
    undersized or empty; always returns the exact capture count).
  - `glob_match_with_captures(glob: str, input: str) -> Option<Vec<Capture>>` matches first
    into a 32-slot stack buffer (**0 heap allocations on non-matches**) and allocates a
    single exact-sized `Vec<Capture>` only on matches, plus `Capture.slice_str` /
    `Capture.slice_bytes` / `extract_captures`.
- **Full Glob & Brace Syntax:**
  - `?` single character (never matches `/`; Unicode-aware with an ASCII fast path).
  - `*` zero or more characters within a single path segment (never crosses `/`).
  - `**` globstar matching zero or more path segments across `/` (including `**/`, `/**`,
    `/**/`, and consecutive `/**/**` coalescing).
  - `[abc]`, `[a-z]`, `[!a-z]` / `[^a-z]` character classes (leading `]` and trailing `-`,
    backslash escapes, and full Unicode scalar ranges such as `[α-ω]`).
  - `{a,b,c}` nested brace alternation up to `MAX_BRACES = 10` levels deep, with wildcards,
    character classes, empty branches (`{,b}`), and nested braces inside alternatives.
  - Leading `!` negation (including multiple `!!`, `!!!`, ... toggles).
  - `\` backslash escaping (`\a`, `\b`, `\n`, `\r`, `\t`, and escaping any metacharacter).
- **Pre-Analyzed & Multi-Pattern APIs (`compiled.blood`):**
  - `GlobMatcher.compile(pattern)` pre-analyzes exact literals, literal prefixes,
    literal suffixes/extensions (e.g. `.tsx` in `**/*.tsx`), and minimum lengths for
    instant rejection while maintaining 100% parity with `glob_match` (zero heap allocations
    on `is_match`, `is_match_bytes`, and `captures_into`).
  - `GlobSet` ordered multi-pattern include/exclude rule matcher (`add_include`,
    `add_exclude`, `is_match`, `is_match_bytes`, `first_match`, `matches_into`, `matches`).

## Design Highlights

- **Pure & freestanding:** `caps: []`, `0 unsafe`, `0 extern service`, **0 external
  dependencies** (`std` only) — compiles directly to native x86_64/arm64 and freestanding
  `wasm32-unknown-unknown` with **0 host imports**.
- **Proven zero-allocation hot paths:** 4 `@budget(max_heap_allocs: 0)` proofs verify zero
  heap allocations across `glob_match`, `glob_match_bytes`, `glob_match_captures_into`,
  `GlobMatcher`, and `GlobSet`.
- **Exhaustively verified:** 32 test suites covering 100% of the upstream `glob-match 0.2.1`
  test suite (all 1,270 Bash / `micromatch` / `picomatch` / globstar / brace / capture /
  UTF-8 / fuzz assertions), Unicode character classes, pathological backtracking,
  `GlobMatcher`/`GlobSet`, and 5 `std.Tape` property & raw-byte zero-trap fuzz suites.

## Installation

Add `glob_match` to your `package.blood`:

```blood
Package {
    name: "my_app"
    src: "."
    deps: [
        Dep { name: "glob_match", git: "https://github.com/Blood-Libs/glob-match", tag: "v0.1.0", caps: [] }
    ]
    caps: []
}
```

## Quick Start

### Stateless Matching & Zero-Alloc Captures

```blood
assert glob_match.glob_match("some/**/{a,b,c}/**/needle.txt", "some/path/a/to/the/needle.txt")
assert glob_match.glob_match("src/**/*.{ts,tsx}", "src/components/Button.tsx")
assert !glob_match.glob_match("!*.md", "README.md")

// Zero-allocation capture extraction into a stack buffer:
let path: str = "some/path/a/to/the/needle.txt"
let buf: [glob_match.Capture; 8] = [glob_match.Capture.new(0u64, 0u64); 8]
if glob_match.glob_match_captures_into("some/**/{a,b,c}/**/needle.txt", path, mut buf) is .Some(n) {
    assert n == 3u64
    assert buf[0u64].slice_str(path) == "path"
    assert buf[1u64].slice_str(path) == "a"
    assert buf[2u64].slice_str(path) == "to/the"
}
```

### Pre-Analyzed `GlobMatcher` & Include/Exclude `GlobSet`

```blood
let matcher: glob_match.GlobMatcher = glob_match.GlobMatcher.compile("src/**/[A-Z]*.test.tsx")
assert matcher.literal_prefix() == "src/"
assert matcher.literal_suffix() == ".test.tsx"
assert matcher.is_match("src/ui/Button.test.tsx")

let rules: glob_match.GlobSet = glob_match.GlobSet.new()
rules.add_include("src/**/*.{ts,tsx}")
rules.add_exclude("**/*.test.{ts,tsx}")
rules.add_include("src/critical.test.ts")

assert rules.is_match("src/index.ts")
assert !rules.is_match("src/ui/Button.test.tsx")
assert rules.is_match("src/critical.test.ts")
```

## Parity & Coverage vs Upstream `glob-match 0.2.1`

| Capability | Upstream `glob-match 0.2.1` | `glob_match` `v0.1.0` |
|---|---|---|
| `?`, `*`, `**` globstar & `/**` coalescing | Yes | Yes (100% parity + O(1)/SIMD jumps) |
| `[abc]`, `[a-z]`, `[!a-z]` / `[^a-z]`, leading `]`, trailing `-` | Yes (ASCII byte-level) | Yes (ASCII fast path + Unicode scalar ranges) |
| `{a,b,c}` nested brace alternation (`MAX_BRACES = 10`) | Yes | Yes (register-only fast path when no `{`) |
| Leading `!` negation (single & repeated) | Yes | Yes |
| `\` escaping (`\a`, `\b`, `\n`, `\r`, `\t`, literals) | Yes | Yes |
| `glob_match` / `glob_match_bytes` (0 heap allocs) | `glob_match` (`&str` only) | Both `str` and `[u8]` (`@budget(max_heap_allocs: 0)`) |
| `glob_match_with_captures` | Yes (allocates `Vec` upfront) | Yes (0 allocs on non-matches) |
| Zero-alloc `glob_match_captures_into` | No | Yes (`@budget(max_heap_allocs: 0)`) |
| Pre-analyzed `GlobMatcher` + multi-rule `GlobSet` | No | Yes (prefix/suffix/length fast reject + include/exclude) |
| Unclosed `{` brace DoS guard | Backtracks before rejecting | O(n) upfront close-brace validation |
| Upstream test suite (1,270 Bash/micromatch/capture/fuzz assertions) | 16/16 suites | 16/16 suites (1,270/1,270 assertions passing) |
| Freestanding `wasm32-unknown-unknown` (`0` host imports) | Yes | Yes (`caps: []`, `0 unsafe`, `0` deps) |

## Intentional Improvements & Notes

- **Unicode-aware `?` and `[...]`:** On ASCII inputs (`< 0x80`), behavior is 100% identical to
  `glob-match 0.2.1`. On multi-byte UTF-8 inputs, `?`, `[...]`, and wildcard backtracking step
  on valid UTF-8 scalar boundaries (e.g. `glob_match("?", "é") == true`,
  `glob_match("[α-ω]", "β") == true`), guaranteeing that `Capture.slice_str` never lands
  mid-codepoint. Arbitrary non-UTF-8 byte slices passed to `glob_match_bytes` safely fall back
  to single-byte width with zero traps.
- **POSIX path separator (`/`):** Matching treats `/` as the path separator deterministically
  across Linux, macOS, and freestanding `wasm32-unknown-unknown` (matching `glob-match 0.2.1`
  on Unix/WASM targets).
- **Early unclosed-brace rejection:** Entering an unclosed `{` rejects immediately in O(n)
  rather than exploring redundant nested backtracking before failing on `BraceState::Invalid`.

## Credits & License

- Licensed under the **MIT License** (see [`LICENSE`](LICENSE)).
- Upstream attribution and algorithm notes are documented in [`NOTICE.md`](NOTICE.md).
