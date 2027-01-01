# `glob_match` — Pure Blood Zero-Alloc Linear-Time Glob & Brace Matcher

<!-- blood-libs:header:start -->
<p align="left"><a href="https://github.com/Blood-Libs/glob-match/actions/workflows/ci.yml"><img src="https://github.com/Blood-Libs/glob-match/actions/workflows/ci.yml/badge.svg" alt="CI"></a> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/blood-v0026.svg" alt="Blood v0.0.26"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/caps-empty.svg" alt="caps: []"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/unsafe-zero.svg" alt="0 unsafe"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/wasm-freestanding.svg" alt="wasm32 0 imports"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/license-mit.svg" alt="MIT"> <a href="https://nerdofertas.com/"><img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/sponsor-nerd-ofertas.svg" alt="sponsor: Nerd Ofertas"></a></p>

> **Install (`Blood v0.0.26`):** `blood pkg add github:Blood-Libs/glob-match@v0.1.0 --name glob_match`
> **Docs & Benchmarks:** [blood-libs.github.io/glob-match/](https://blood-libs.github.io/glob-match/) · **Catalog:** [Blood-Libs Catalog](https://github.com/Blood-Libs/.github/blob/main/CATALOG.md) · **All 340 benchmarks:** [Blood-Libs/benchmarks](https://github.com/Blood-Libs/benchmarks) · **Category:** Text, Unicode & Templates

| Target | Blood `v0.0.26` | Rust `1.101` | Delta |
|---|---:|---:|---|
| Native x86_64 | 0.649 ms | 1.325 ms | **Blood 2.04× faster** |
| WASM32 `Oz` gz | 7.8 KiB | 10.0 KiB | -22% |
| Native ELF / RSS | 172.9 KiB / 1628 KiB | 305.6 KiB / 1972 KiB | -43% ELF |
| LLVM Tests | 32/32 passed (0.57s) | N/A | `0 failed` |
<!-- blood-libs:header:end -->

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

<!-- blood-libs:benchmarks:start -->
## Benchmarks (Blood `v0.0.26` / pkg `v0.1.0` vs Rust `1.101`)

Measured on Linux x86_64 (AMD Ryzen 9 9950X3D, Ubuntu 24.04 Docker, Clang 18.1.3, LLD/`wasm-ld` 18.1.3, `rustc 1.101.0`, Node.js v22.24.0 V8, `wasm-opt` 108, `gzip -9 -n`) against `glob-match` 0.2.1 using identical fixtures, identical FNV-1a 64-bit output checksums (`17518023611424440775`), ABBA interleaving, and `5×` liveness gates. Full harness and all 300 libraries: [`Blood-Libs/benchmarks`](https://github.com/Blood-Libs/benchmarks).

**Workload:** 298-glob-match Benchmark Workload (Glob & Brace-Expansion Matching + Capture Span Extraction)

| Metric | Blood `v0.0.26` (`0 unsafe`) | Rust `1.101` (`lto=fat`) | Comparison |
|---|---:|---:|---|
| **Native x86_64 speed** (median, 15 ABBA) | 0.649 ms/call | 1.325 ms/call | **Blood 2.04× faster** |
| **Native Peak RSS** (`/usr/bin/time -v`) | 1628 KiB | 1972 KiB | -17% |
| **Native ELF binary** (stripped release) | 172.9 KiB | 305.6 KiB | -43% |
| **Release build time** (cold) | 1.2s | 2.7s | 2.3× faster Blood build |
| **WASM32 speed** (Node V8, 0 host imports) | 0.807 ms/call | 1.711 ms/call | **Blood 2.12× faster** |
| **WASM32 `speed` size** (raw / `gzip -9 -n`) | 28.6 KiB / **10.4 KiB** | 27.1 KiB / 11.0 KiB | -6% gzip |
| **WASM32 `size + wasm-opt -Oz`** (raw / gz) | 17.2 KiB / **7.8 KiB** | 22.2 KiB / 10.0 KiB | -22% gzip |
| **Native LLVM test suite** (`--engine native`) | `ok listed=0 picked=32 executed=32 passed=32 failed=0 skipped=0 refused=0` (0.57s) | — | 0 failed, 0 refused |

> **Honest note:** **Blood is 2.04× faster natively** (`0.649 ms` vs `1.325 ms`) and **Blood is 2.12× faster in WASM32** (-22% `Oz` gz), with `0 unsafe`, `caps: []`, -43% native ELF, and -17% Peak RSS.
<!-- blood-libs:benchmarks:end -->

<!-- blood-libs:sponsor:start -->
## Sponsor

<p align="center">
  <a href="https://nerdofertas.com/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-dark.svg">
      <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg">
      <img alt="Maintained and sponsored by Nerd Ofertas (nerdofertas.com)" src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg" width="100%">
    </picture>
  </a>
</p>

Maintained and sponsored by [Nerd Ofertas](https://nerdofertas.com/).
<!-- blood-libs:sponsor:end -->

## Credits & License

- Licensed under the **MIT License** (see [`LICENSE`](LICENSE)).
- Upstream attribution and algorithm notes are documented in [`NOTICE.md`](NOTICE.md).
