# Reference findings

Notes from inspecting RepoWise (Python/TS) and Codemap (Go). Detailed write-ups already exist in
the reference repos themselves (`repowise/repowise_analysis.md`, `codemap/codemap_analysis.md`);
this file records only what bears on **our** design decisions, plus corrections where those
write-ups (or their own docstrings) are misleading.

## Corrections — claims that do not survive inspection

**Codemap is not a Go tree-sitter implementation.** Zero tree-sitter dependencies in `go.mod` and
`go.sum`. It shells out to the `ast-grep` binary via `exec.CommandContext`. Its rules are
ast-grep's YAML DSL — two per language (imports, functions) — which is tree-sitter-backed inside
*ast-grep's* process. There is no Go tree-sitter code in either reference to reuse.

**"One `.scm` file and one config entry, no Python class, no new module" is not true.**
RepoWise's `ASTParser` docstring claims this, and it holds only for *extraction*. Two holes:

- `LanguageConfig` carries a `visibility_fn` callable — a per-language function for each of the
  12 languages that need one.
- `ingestion/resolvers/` contains **43 files** against 19 query files: per-language resolvers
  (`go.py`, `typescript.py`, `java.py`), workspace resolvers (`go_workspace`, `ts_workspace`,
  `jvm_workspace`, `cpp_workspace`, `rust_workspace`), and build-system resolvers (`jvm_gradle`,
  `kotlin_gradle`, `scala_build`, `php_composer`, `swift_spm`, `pnpm_workspace`).

The real cost model splits in two: **extraction** is cheap, declarative, roughly linear;
**resolution** is per-language code and is where the work concentrates. Crucially,
`resolvers/generic.py` exists — a language works before its bespoke resolver does, just at lower
confidence. TypeScript/JS has *no entry at all* in `_LANGUAGE_CALL_STRATEGIES` and rides the
language-neutral tiers.

**RepoWise did not start small.** Its initial commit (2026-03-23, "Initial commit: CodeWiki
project") landed ten languages at once: C, C++, Go, Java, JavaScript, Kotlin, Python, Ruby, Rust,
TypeScript. Four more arrived on a single day three weeks later, then singles over following
months. 1246 commits in five months. The useful signal is the later additions — once the pipeline
existed, the marginal language got cheap.

## Adopt

**Confidence + named provenance on every uncertain edge.** (`call_resolver.py`) A waterfall of
strategies, first match wins, each stamping a discrete confidence and a *named origin*:

| Tier | Strategy | Confidence | Origin |
| ---- | -------- | ---------- | ------ |
| 1 | same-file exact | 0.95 | `same_file`, `enclosing_class` |
| 2a | import-scoped | 0.90 | `import_scoped` |
| 2b | import-merged | 0.85 | `import_merged` |
| 3 | global unique | 0.50 | `global_unique` |

The headline three tiers expand into ~15 named origins, and the origin name — not the float — is
the useful provenance. Tier 3 fires only on a globally unambiguous match and rejects
cross-language matches: uncertainty is bounded by refusing to guess.

**Confidence stamped at write time, never computed at read time.** Read paths only filter and
sort. Changing the scoring model means a reindex — accepted, because it keeps resolution logic
out of the serving path.

**Coverage/provenance as a first-class output.** (Codemap `analysis.Coverage`) Status is
`complete | partial | unavailable` with a per-source breakdown (`authoritative | mixed | fallback
| timeout | unavailable | failed`). Callers should never have to infer whether the result is
trustworthy.

**Determinism requires sorted iteration.** (RepoWise `ResolverContext`) Any "first match wins"
step over a set is nondeterministic — parallel insertion order plus hash seeding made import
targets, and everything downstream, vary between identical runs.

**Content-hash-keyed parse cache.** RepoWise keys on `(relative path, content_hash)` under a
parser fingerprint. Path is in the key because symbol IDs embed it, so a rename is a miss.

**Languages differ on what a bare call means.** Java/C#/C++/Kotlin have implicit receivers;
Go/Python/PHP/JS/TS spell the receiver out, so a bare call there is a free function. Treating
them alike produces false edges in one direction or missing edges in the other.

**Bounds verification with self-heal.** Line ranges persisted, source re-read from disk, never
stored twice. On a name/anchor mismatch, re-parse that one file to relocate; if that fails, mark
`approximate` rather than serve a wrong slice.

## Reject

**Codemap's file-level-only graph.** Defensible for an 18-language import tool, but it puts the
entire symbol layer — our whole workflow — out of reach.

**Shelling out to `ast-grep`.** Full-repo scan per call, 30s timeout, a version-specific stdout
parsing bug, no incremental path.

**RepoWise's persistence platform.** ~35 tables spanning wiki pages, decisions, git blame,
security findings, health, dead code, presentation layers.

**Both MCP surfaces.** Codemap: 16 tools, 1472 lines in `mcp/main.go` — logic living in the
transport. RepoWise: 15+, with a `LEAN_TOOLS` constant naming the 6 an agent actually reaches
for. Both independently found ~a third of their tools carried the value.

**Git-anchored change detection.** RepoWise's `change_detector.py` diffs `base_ref..HEAD`, and
had to grow `get_working_tree_changes()` because, per its own docstring, "a commit-range diff of
`HEAD..HEAD` is empty by definition, so a repo with unsaved-to-git edits reads as 'already up to
date'." It also degrades to detecting *nothing* on a non-git directory. An agent's edits are
uncommitted by definition. Note the layering though: git only narrows candidates; the content
hash is what establishes correctness.

**Both search implementations.** Neither is a usable model. RepoWise's `search.py` is hybrid
vector + FTS5, with `SearchResult.search_type: Literal["vector", "fulltext"]` — and the FTS5
table is `page_fts` over `title, content, summary`, i.e. it searches **LLM-generated wiki prose,
not code**. Vectors are excluded by principles 2–3; the prose index is moot because we generate
no prose. Codemap has only `find_file` (filename matching), because it has no symbol data.
Search is novel surface for us, as is `impact`.

**A watcher daemon.** Codemap's is reasonable given its constraints (no persisted graph, full
rescan per call, two binaries), but four of its sixteen MCP tools exist to manage it, and its own
analysis documents that `get_activity`/`get_working_set` error out rather than degrade when it
isn't running. A daemon that misses an event is silently and durably wrong; a stat walk is
stateless and self-correcting. Worth stealing if we ever revisit: codemap gates daemon state
behind a **30-second freshness TTL** and falls back to a live scan beyond it.

## Measurements

**Index size.** RepoWise on its own repo (2196 Python files) — 363M total:

| Size | Component | Relevant to us? |
| ---- | --------- | --------------- |
| 237M | `wiki.db` | No — pages, decisions, findings: the platform |
| 80M | `duplication_cache.pkl` | No |
| 27M | `parse_cache.pkl` | **Yes** — closest analogue to our index |
| 8.7M | `knowledge-graph.json` | No |
| 3.3M | `centrality_cache.pkl` | No |

~12KB of parsed facts per file, so ~120MB at 10k files. Caveat: content-hash keying means it
likely accumulates stale entries for every version ever parsed, inflating the figure. This
measurement is what ruled out a whole-file snapshot store — rewriting ~120MB per incremental
change would be seconds, and the threshold arrives around 3–5k files, an ordinary repo.

**Query port surface.** Only **21 predicate uses** across all 19 `.scm` files (11 `#eq?`, 10
`#match?`) — everything else is pure structural patterns. The capture vocabulary is ~11 core
names: `@symbol.def/name/params/modifiers/receiver`, `@import.statement/module`,
`@call.site/target/receiver/arguments`, `@param.type`. `@param.type` alone appears 60 times, so
type-reference extraction comes largely free with the port.

## The four kinds of "adding a language"

1. **Grammar variant of a language we have.** `tsx.scm` is **44 lines** against
   `typescript.scm`'s 314, and shares the TypeScript resolver entirely. React is almost entirely
   this — components are functions returning JSX, hooks are ordinary calls.
2. **A genuinely new language.** Grammar + `.scm` (~250 lines) + config + eventually a resolver.
   Runs on the generic resolver from day one at lower confidence.
3. **A framework on an existing language.** Not a parsing problem. RepoWise has
   `framework_edges/` with **23 modules** (`django`, `flask`, `fastapi`, `express`, `rails`,
   `spring`, `next_app`, `remix`, `trpc`, `hono`, …) discovering edges no AST call site reveals:
   convention routing, DI, decorator registration. Deferred — but leave room in the origin
   vocabulary, since a Next.js route is a convention, not a resolved call, and must never be
   indistinguishable from one.
4. **A language that doesn't parse as itself.** Svelte/Vue, handled by projecting `<script>`
   blocks into a TypeScript buffer (`sfc_source.py`, 517 lines).

## Token-budget priors

RepoWise's numbers, directly relevant to our top objective:

- Claude Code **rejects** responses over its cap (`MCPContentTooLargeError`) rather than
  truncating. An `isError` "teaches the agent to abandon the server entirely" — one failure
  compounds into session-wide uselessness.
- Internal budget 8k against a ~25k host cap (0.6×), absorbing BPE variance and the JSON envelope
  the host counts on top of the payload.
- 4 chars/token estimator, deliberately dependency-free — within ~20% of tiktoken, with the slack
  absorbed by the safety fraction.
- `get_context` targets ~2k for common cases specifically to keep the cached prompt prefix small
  across a multi-turn session.
- Caps carry `*_truncated` / `*_total` so callers switch strategy instead of trusting a short
  list. 99.56% of symbols have ≤50 callers (p99=31) — the cap is rarely hit, but hubs are exactly
  the interesting case.
- Dropped content is persisted to a recoverable omission store and surfaced as a
  `[repowise#<ref>]` marker rather than silently discarded.

**The precedent that matters most:** PR #1426 reverted auto-upgrading `get_context` file targets
to include skeleton bodies — "stop returning payload the caller already has" — after measurement
showed it made responses *larger* on typical files. Their `pct_of_full` metric caught it. Tune
against measurement, not intuition.

## Constraints to design around

- **Analyses that cannot be incremental.** Anything depending on global reachability — dead code,
  cycles, transitive closure — is wrong when scoped to changed files: deleting the last import of
  a module makes it dead without changing that module.
- **Centrality is inherently global.** Caller counts for a symbol in one subtree depend on edges
  anywhere in the repo, so scoped queries still need the full edge graph. This is what rules out
  lazy/partial loading.
- **Deletion needs a plausibility guard.** RepoWise refuses to prune if >50% of rows would go,
  cross-checked against filesystem and git, so a broken run isn't mistaken for mass deletion.

## Useful conventions

Codemap depends on `github.com/modelcontextprotocol/go-sdk v1.1.0` — the official Go MCP SDK,
confirmed workable. It also splits CLI and MCP into two binaries sharing all packages, keeping
CLI concerns out of the machine interface.
