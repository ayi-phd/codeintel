# Dependency evaluation

Verified 2026-08-23 against pkg.go.dev and upstream repositories. Decisions live in
`CLAUDE.md`; this file records the evidence behind them.

## Versions

| Module | Latest | Published | Notes |
| ------ | ------ | --------- | ----- |
| `go.etcd.io/bbolt` | v1.5.0 | 2026-06-03 | Off the long-running v1.3.x line; actively maintained |
| `github.com/modelcontextprotocol/go-sdk` | v1.7.0 | 2026-07-27 | Stable v1, MCP spec 2026-07-28 |
| `github.com/tree-sitter/go-tree-sitter` | v0.25.0 | 2025-02-02 | **Stale**; no GitHub releases, only a module tag |

## bbolt

The etcd-maintained fork of Ben Johnson's BoltDB (`github.com/boltdb/bolt`), which was frozen
around 2017. bbolt is what "Bolt" means in Go today.

Deprecations in v1.5.0 are cosmetic: error variables relocated to a `bbolt/errors` package, and
`Tx.Copy()`.

**Known corruption risks**, both softened by our derived-data property (corruption means reindex,
not data loss):

- Linux ext4 with fast commit enabled, kernels 5.10–5.17.
- Abrupt power loss during initial setup.

**Operational characteristics to design around:**

- Memory-mapped, so virtual memory scales with database size. Fine at our projected ~120MB.
- The file never shrinks — freed pages are reused but not returned, and there is no built-in
  compaction. A non-issue for us: delete and reindex is always available.
- Copy-on-write per transaction, so pages touched by a write get rewritten. Batch each file's
  updates into a single transaction rather than one per symbol.
- One writer, many readers. More than we need.

## MCP Go SDK

Stable v1 as of v1.7.0, supporting spec 2026-07-28 with backward compatibility to 2024-11-05.
Codemap pins v1.1.0, so its usage patterns are roughly a year behind current — read its MCP code
as a shape reference, not as current API.

## tree-sitter bindings

### The official binding is stale

`tree-sitter/go-tree-sitter` last tagged v0.25.0 in February 2025 — about 18 months old — while
the upstream C runtime has released through v0.26.x (v0.26.12 and counting). The repository has
**no GitHub releases at all**, only module tags. The binding lags the core it wraps.

Its README notes that `Close` must always be called on anything allocating C memory (Parser,
Tree, TreeCursor, Query, QueryCursor, LookaheadIterator) because of bugs with
`runtime.SetFinalizer` under cgo. Grammars are not bundled: each is fetched separately, so every
language we support is its own cgo-compiled module.

### The pure-Go alternative: `github.com/odvcencio/gotreesitter`

A ground-up reimplementation of the tree-sitter runtime in Go — parser, lexer, query engine,
incremental reparsing, arena allocator, external scanners, tree cursor. No code shared with or
translated from the C implementation. MIT, 554 stars, 44 forks, active changelog, Show HN.

**Genuine advantages for us:**

- No cgo, so cross-compilation to any GOOS/GOARCH is trivial — this was the main cost we accepted
  by choosing the official binding.
- 206 embedded grammars as lazy-loaded compressed blobs, removing per-grammar module
  dependencies entirely.
- Full query predicate support out of the box — `#eq?`, `#not-eq?`, `#match?`, `#not-match?`,
  `#any-of?`, `#has-ancestor?`, `#has-parent?`, `#is?` — which would delete the predicate
  evaluator we budgeted for the port.
- Loads the same parse-table format as the C runtime, so grammars are not re-derived.
- Reports 156/156 highlight and 69/69 tags queries compiling across shipped grammars.
- Tested with smoke tests across all grammars, snapshot tests, GLR validation, incremental
  reparse correctness, and fuzzing.

**Why deferred:**

- **~4.85× slower than C on full parses** — the repository's own figure ("4.851050x C by
  equal-fixture geomean", v0.40.0). Coverage leads with 90× faster *incremental* edits, but we
  deliberately skip tree-level incremental parsing, so our dominant path is full parses of
  changed files. We would pay the penalty and collect none of the benefit. Cold-indexing a
  10k-file repo goes from roughly a minute to several.
- **External scanners are reimplemented in Go** — 119 grammars need them for context-sensitive
  lexing, and the cited examples are exactly our risk surface: Python indentation, HTML implicit
  close tags, Rust raw string delimiters, Swift operator disambiguation. A "certified" vs
  "uncertified" scanner distinction exists, where uncertified scanners fail closed to a fresh
  parse — honest engineering, but it signals a maturity gradient in the tricky places.

**Rationale for the decision.** The binding choice does not affect the top objective at all —
tokens are identical either way. It affects correctness, and under principle 8 a subtly wrong
structural fact is worse than an absent one. Parser divergence would be an ongoing tax that is
hard to detect; cross-compilation pain is a one-time release-engineering cost solvable with CI
runners. Correctness wins at v1.

**When to revisit.** Once the extraction pipeline exists, diff `gotreesitter` output against the
C runtime over a real corpus in our four languages and decide on measured divergence rather than
on stars. The parser interface exists to make that swap contained. The official binding's
18-month staleness is a standing reason to keep this open rather than closed.

## Sources

- [bbolt on pkg.go.dev](https://pkg.go.dev/go.etcd.io/bbolt) · [etcd-io/bbolt](https://github.com/etcd-io/bbolt)
- [go-tree-sitter on pkg.go.dev](https://pkg.go.dev/github.com/tree-sitter/go-tree-sitter) · [tree-sitter/go-tree-sitter](https://github.com/tree-sitter/go-tree-sitter)
- [MCP Go SDK on pkg.go.dev](https://pkg.go.dev/github.com/modelcontextprotocol/go-sdk)
- [odvcencio/gotreesitter](https://github.com/odvcencio/gotreesitter) · [Show HN](https://news.ycombinator.com/item?id=47155597) · [author's write-up](https://dev.to/thegdsks/parsing-11-languages-in-pure-go-without-cgo-how-i-replaced-regex-with-a-tree-sitter-runtime-g04)
