# Architecture

CodeIntel is a code intelligence engine written in Go: the smallest useful **deterministic
code-intelligence substrate**, optimized specifically for coding agents such as Claude Code. The
engine discovers structural facts. The coding agent does the reasoning.

This document holds the objective, the principles, and the settled architectural decisions.
Read it before making a design decision. Supporting evidence lives in `docs/`:

- `docs/tool-contracts.md` — argument and response contracts for the four tools
- `docs/reference-findings.md` — analysis of the two reference implementations
- `docs/dependency-evaluation.md` — dependency versions and the parser-runtime evaluation

---

# TOP OBJECTIVE

**Drastically reduce the number of tokens a coding agent sends to a frontier LLM** on real work:
reviewing an unfamiliar codebase, implementation planning, and implementation itself.

Everything else here is subordinate to this. A feature that does not reduce tokens on a real
task does not ship, however elegant it is.

### Where the tokens are

File reads dominate. A 500-line file is ~6k tokens, and orienting in an unfamiliar area
typically costs 5–10 of them. Grep output, directory listings, and shell output are real but an
order of magnitude smaller.

**Context is re-sent every turn.** A 60k-token exploration is not paid once — it is paid again
on every subsequent turn until compaction. Keeping content *out* of context compounds; trimming
it afterwards does not.

So the goal is not "give the agent better information." It is **make the agent stop reading
files**.

### The test every tool must pass

> A tool that does not prevent a file Read is net negative.

It costs a call, adds its result to context, and the Read still happens anyway. This is the
first question to ask of any proposed feature or field.

### Rules that follow

1. **`inspect` returns bodies.** Returning a 40-line function instead of its 600-line file is
   the single largest available reduction. Relationships without the code just add a round trip.
2. **Displace `Read`, not `Grep`.** `Read` is the expensive one. Text search is already served
   well by ripgrep; duplicating it wins nothing.
3. **Dense text output, not JSON.** A deliberate deviation from RepoWise, which returns dicts
   because its REST routers import the same tool internals to serve a web UI, a VS Code
   extension, and an API client — consumers we do not have. Measured on a 20-result list,
   compact JSON costs ~1.5× grouped dense text: key names repeated per record, braces and
   quotes, and no way to factor out a shared file path. (An earlier "~2×" here was asserted
   rather than measured — the benchmark settles it.) Return a single text content block, never
   text *and* `structuredContent`, which would be counted twice.

   Independently corroborated by Graphify (deterministic tree-sitter, no embeddings, MCP for
   coding agents — the closest analogue to this project). Its handlers return
   `[types.TextContent(type="text", text=handler(arguments))]`, building strings via `"\n".join`
   and f-strings, and its formatter signature is `_subgraph_to_text(G, nodes, edges, budget)` —
   budget-aware text rendering. It also tags edges `EXTRACTED` / `INFERRED` / `AMBIGUOUS`
   rather than scoring them, converging on principle 9's "named origin, not the float."
4. **Hard budget per tool.** Claude Code *rejects* oversized responses rather than truncating,
   and one rejection teaches an agent to abandon the server for the rest of the session. Target
   well under the host cap. Truncate visibly (`total`, `truncated`) so a caller knows to change
   strategy rather than trusting a short list.
5. **Tool schemas are a permanent per-request tax.** Four tools and all their parameters sit in
   every request for the whole session, including turns that never use them. A parameter must
   earn its place against that permanent cost.
6. **Decline when reading is cheaper.** On a small file, a skeleton costs more than the file.
   The correct answer is "just read it." A tool that refuses to be used is a token win.

### Measurement is required

This objective needs a number or it is vibes. Maintain a benchmark of realistic tasks on real
repositories, measuring tokens-to-answer with and without the engine. Tune against measurements,
not intuition. RepoWise shipped a skeleton feature and then reverted it (PR #1426) when
measurement showed it made responses *larger* on typical files — that is the model.

Build the harness **alongside** the first vertical slice, not before it — there is nothing to
measure until an end-to-end path exists. But the first slice is not done until it is measured:
shipping index-plus-one-tool without a number leaves the entire objective unverified.

### Where the real risk is — and where it is not

Local compute is free. A tool call and a `Read` cost the same wall-clock nothing; what differs is
what lands in context. A `Read` dumps an entire file. A tool result carries only the selected
symbols and lines. So a *sufficient* tool result beats a `Read` essentially always, at any repo
size, and call count barely matters — three calls returning 1.5k tokens still beat three `Read`s
returning 18k. Chattiness is a design choice we control, not a tax we inherit.

The real failure mode is **double payment**: a result that is insufficient, stale, or untrusted
sends the agent to `Read` the file anyway, and we pay for both. That is a property of tool
design, not of repo size:

- **Insufficient** — the agent needed the body and got only relationships. Solved by design:
  `inspect` includes bodies by default for symbol targets, with an explicit override.
- **Stale** — stored bounds drifted, so we slice and serve the *wrong code as fact*. Note this is
  not a cosmetic line-number problem; it is a correctness failure wearing a freshness costume,
  and it lands in the next category.
- **Untrusted** — one confidently wrong answer and the agent stops believing the tool for the
  rest of the session, reading files directly from then on. This is the expensive one, because it
  is unrecoverable within a session and silently reverts every gain.

All three are within our control, which is why sufficiency, freshness, and honest confidence are
**token** decisions and not merely correctness decisions.

The one genuinely fixed cost is the tool schemas, which sit in every request. They are cached and
small (~1k tokens), so they argue for resisting parameter bloat — not against the approach.

**The one case where `Read` genuinely wins** is when the agent needs the whole file anyway, such
as rewriting it. A skeleton is useless there and any call is pure overhead. That is exactly what
rule 6 covers.

---

# Core principles

### The engine is LLM-free

1. No LLM calls anywhere in the engine.
2. No embeddings.
3. No vector database.
4. No RAG.
5. No natural-language reasoning.

Every output must be derivable deterministically from source. Indexing the same repository state
twice produces identical output — including result ordering, which means any "first match wins"
step must iterate a sorted collection, never a map or set.

### Scope boundaries

6. No Git replacement functionality — no `diff`, `log`, `blame`, or `status` tools. The agent
   already has Git.
7. The engine discovers deterministic structural facts; the coding agent performs semantic
   reasoning. When tempted to interpret meaning, stop and expose the fact instead.

### Honesty about uncertainty

8. Prefer explicit uncertainty over incorrect certainty.
9. Preserve confidence and provenance for relationships where resolution is uncertain. **The
   named origin is the useful provenance, not the float** — an agent can reason about
   `global_unique` in a way it cannot reason about `0.50`. **Surface weak edges with their
   origin — do not filter them out.** "Refuse to guess" means emitting *no edge* when resolution
   is genuinely ambiguous (two or more equally plausible targets), not discarding an edge whose
   single plausible resolution rests on weak evidence. Those two cases are different and must
   stay different.

### Output discipline

10. Optimize for **useful information per token**. Every field in every response must earn its
    place in a context window that will be re-sent on every subsequent turn.

### Architecture

11. Keep the MCP layer thin and separate from the core engine. MCP is a transport, not a place
    where logic lives. The core must be usable and testable without it.
12. Keep indexing incremental.
13. Prefer a small, understandable architecture over feature completeness.
14. Do not reproduce RepoWise's large persistence/analysis platform.
15. Do not reproduce Codemap's repository-oriented product surface.
16. Add functionality because it improves coding-agent workflows, not because a reference
    project contains it.

---

# The intended agent experience

The engine is **symbol-centric**:

```
find relevant code
  → identify the relevant symbol
    → understand its structural relationships
      → understand the likely change surface
        → let Claude reason about what to change
```

Every design decision is judged against this flow *and* against the top objective.

# MCP surface

Exactly four tools. **Do not add more yet** — new tools require evidence from real agent
workflows, not speculation. Both reference projects independently found that roughly a third of
their tools carried the value.

| Tool | Purpose |
| ---- | ------- |
| `overview` | Orient in an unfamiliar repository or subtree. Optional path argument. |
| `search` | Find relevant code and resolve it to symbols. |
| `inspect` | Understand a symbol or file: bodies, structure, relationships. |
| `impact` | Understand the likely change surface of a symbol. |

---

# Settled decisions

Do not re-litigate these without new evidence.

**Addressing: symbols by name, not by location.** Line numbers are an internal implementation
detail — we need bounds to slice bodies from disk, but they are near-useless in output. Claude
Code's `Edit` matches on exact strings, not lines, and an agent that has the body does not need
coordinates. Omit them from tool output except where a citation is genuinely wanted.

Paths, however, stay in the identity — they are stable across edits within a file. Adopt
RepoWise's format verbatim:

```
<rel_path>::<name>                 auth/handler.go::Authenticate
<rel_path>::<class>::<method>      auth/handler.go::AuthHandler::Authenticate
<rel_path>::__module__             module-level code
```

A separate `qualified_name` field carries the dotted display form. Range reads reuse the same
space as `path.go:140-180` — a single colon plus a numeric range, which can never collide
with `::`.

**Overloads are not disambiguated in the ID.** RepoWise keeps the ID dumb (its symbol table is
"flat and last-wins") and resolves ambiguity at read time instead: an ambiguous id returns *all*
matching candidates and none is silently chosen. That is principle 8 applied directly, and it is
simpler than encoding parameter types into the identity. `search` must return identities that
`inspect` and `impact` accept verbatim.

**Parsing.** Official `github.com/tree-sitter/go-tree-sitter` binding, accepting cgo. Port
RepoWise's architecture: one `.scm` query file per language plus a declarative config, feeding a
single language-neutral extraction pipeline. We implement predicate evaluation ourselves
(`#eq?`, `#match?` only — ~21 sites across 19 languages). Do **not** shell out to a scanner
subprocess; it forecloses incremental indexing. Keep the parser behind an interface, as with
`Store`. The pure-Go `gotreesitter` runtime was evaluated and deferred — see
`docs/dependency-evaluation.md`; revisit with a corpus diff once the pipeline exists.

**Dependencies** (verified 2026-08-23):

| Module | Version | Status |
| ------ | ------- | ------ |
| `go.etcd.io/bbolt` | v1.5.0 (2026-06-03) | Current, actively maintained |
| `github.com/modelcontextprotocol/go-sdk` | v1.7.0 (2026-07-27) | Stable v1, spec 2026-07-28 |
| `github.com/tree-sitter/go-tree-sitter` | v0.25.0 (2025-02-02) | **Stale** — 18mo old, lags core v0.26.x |

**Languages (v1).** Go, Python, TypeScript (including TSX/JSX), Java. Chosen to span every axis
that stresses the resolver: package-sibling resolution, implicit receivers, dynamic dispatch,
and module-resolution complexity. Language cost splits in two — *extraction* (grammar + `.scm` +
config) is cheap and roughly linear; *resolution* is where the work concentrates and is highly
non-uniform. A generic resolver lets a language work immediately at lower confidence, so
per-language resolvers land in priority order guided by observed confidence distributions.

**Storage.** bbolt. Persist forward facts per file (symbol records, edges, file metadata);
derive every index in memory at load — reverse edges, in-degree, name lookup, directory
aggregations, sorted paths. No subtoken or inverted index: `search` matches subtokens by linear
scan, and an inverted index is a later drop-in acceleration of identical semantics. Nothing derived is persisted, so no secondary index can
drift out of sync. The index is *derived data*: no ACID or migrations needed, and a parser
fingerprint mismatch simply drops everything and reindexes. Centrality is inherently global, so
partial loading is not viable — load fully, serve from memory. Keep persistence behind a `Store`
interface.

**Change detection.** Stat walk (mtime + size) as the candidate filter, content hash as the
correctness gate. No git dependency: an agent's edits are uncommitted by definition, and
RepoWise had to add `get_working_tree_changes()` precisely because a `HEAD..HEAD` range reads as
"already up to date." No daemon in v1 — the MCP server is already a resident process, so an
in-memory index plus a ~50–100ms stat walk captures nearly all of a daemon's benefit without its
lifecycle, platform watch limits, or silent-staleness failure mode.

**`inspect`.** Accepts a symbol *or* a path. **The target type sets the body default**: a symbol
target includes its body, a path target returns a signature skeleton without bodies. That is the
right answer in the common case, so neither needs a parameter. One optional override covers the
exceptions (relationships without the body; a specific body from within a file). Bodies are
bounded, with an explicit continuation for the rare symbol that exceeds the cap — never a silent
truncation. For a path, decline in favour of a plain `Read` when the file is small enough that a
skeleton costs more.

Verify stored bounds before slicing; on mismatch, re-parse that file to relocate, and mark the
result `approximate` rather than serve a wrong slice. This matters *more* under name-based
addressing, not less: the failure is no longer an off-by-a-few line number the agent can see and
correct, it is silently handing over the wrong code as fact.

**`search`.** Covers symbols and paths, not file contents — literals and prose stay ripgrep's
job. Match on identifier subtokens (`getUserByID` → `get, user, by, id`). Filter by kind and
path. Group results by file, rank by structural centrality, and show kind, signature, and caller
count so the agent picks correctly on the first try. Doc comment first lines are
*displayed*, not indexed. Report query terms that matched nothing. Linear scan is sufficient at
current scale; an inverted index is a later drop-in acceleration of identical semantics.

**`impact`.** Covers any symbol, not just functions — "I'm changing this struct, what breaks" is
as common as the function case. Include interface and override edges: changing a method that
satisfies an interface impacts callers of the *interface*. **v1 implements depth 1 only**; the
`depth` argument is contracted (default 1, optional 2) but 2 lands after v1. Always report
counts at greater depth so the agent sees the shape without paying for it. Flag test callers.
Never score risk or judge safety — report the surface.

**No read-time confidence floor.** Weak edges are surfaced with their named origin, ordered
strong-first and visibly grouped so the agent can see at a glance what is solid and what is
inferred. This diverges deliberately from RepoWise, which indexes weak edges but filters them out
at read time behind a 0.7 floor — meaning its `global_unique` (0.50) edges never reach the agent.

This also serves the top objective rather than fighting it. An incomplete `impact` answer sends
the agent to grep for callers, which costs far more than the handful of tokens a labelled weak
edge occupies. **Completeness is a token optimization**; the origin label is what keeps it honest.

**Ambiguity: drop the edge, report the count.** Ambiguous is not the same as weak, and the two
get opposite treatment. A *weak* edge has one plausible target on thin evidence — emit it with
its origin. An *ambiguous* call has two or more equally plausible targets — emit no edge, but
report how many call sites went unattributed ("4 unresolved call sites naming `Authenticate`").
One line, negligible cost, and the gap stays explicit per principle 8.

This follows RepoWise, which has **no ambiguous edge state at all**: its ~22 `ResolutionOrigin`
values are all successful resolutions (0.50–0.95), and ambiguity is a drop condition enforced by
per-language guards (`jvm_same_package`, `csharp_same_namespace` both exclude names declared in
two or more files). The doctrine is named in its code: *precision-first*.

Note the deliberate asymmetry with **identity** ambiguity, where we show all candidates instead.
Identity ambiguity is a question the agent asked ("show me `foo`") and the candidate set is
bounded and directly responsive. Edge ambiguity is a question the agent did not ask, and
unresolvable call sites number in the thousands repo-wide — bounded and responsive versus
unbounded and multiplicative.

The tension worth remembering: for a "what breaks" list, false negatives are worse than false
positives, and precision-first optimizes for the *less* damaging error. If the benchmark shows
agents grep for callers anyway after reading the unattributed count, upgrade to Graphify's shape
— one edge marked ambiguous carrying its candidate targets, capped.

**Token budget.** One global budget, not per-tool — RepoWise's structure, adopted:

```
TOKEN_BUDGET            = 8000
CHARS_PER_TOKEN         = 4
CHAR_BUDGET             = 32000
HOST_CAP_BUDGET_FRACTION = 0.6
```

The effective budget is the lower of `CHAR_BUDGET` and `host_token_cap() × 0.6 × 4`, where the
host cap comes from `MAX_MCP_OUTPUT_TOKENS` — so a user lowering the host cap pulls our budget
down with it rather than tripping rejection. Individual sections may carry local sub-budgets
where one part needs its own ceiling. Estimate over the emitted text, not a JSON encoding.

**Output shape and truncation.** Return exactly what was asked and nothing else. No padding with
related-but-unrequested material, no bundled "helpful" extras, never file contents where symbols
were requested.

Selection is by **global rank**; grouping by file is presentation only and must never distort
what gets included. Under budget pressure:

- `search` keeps the top-ranked symbols globally, then groups them for display. For files that
  did not make the cut, emit only a match count — the distribution ("`auth/` holds 12 of 17") is
  itself an answer to a concept search, and costs one short line per file rather than the
  symbols themselves.
- `impact` truncates the **weak tail first**. Strong edges are what definitely breaks; weak ones
  are speculative and the agent would verify them anyway. Report totals broken down by origin so
  the shape of what was cut is visible.

Truncation is always explicit (`total`, `truncated`). `impact` should be the most reluctant to
truncate of the four — an incomplete "what breaks" list can cause a real bug, whereas an
incomplete search merely costs another call.

**Entry points: a post-extraction classifier.** Not parser logic and not resolver logic — a pure
function over extracted symbol records plus manifests, with per-language rules in one small
table. The `.scm` queries capture structural facts; the classifier assigns roles. Derived at
load like every other index, never persisted.

Two sources. **Manifests** come free from the extractor that already feeds `overview`'s
dependency line: `package.json` `bin`/`main`, `pyproject.toml` `[project.scripts]`, `pom.xml`
`mainClass`. **Code markers** are the language-specific part:

| Language | Rule |
| -------- | ---- |
| Go | function `main`, no receiver, in a file whose package is `main` |
| Java | method `main`, `public static`, taking `String[]` |
| Python | module-level `__main__` guard (one `.scm` capture) |
| TypeScript | manifest only — no reliable code-level marker |

This is the only per-language logic outside extraction and resolution. Keeping it in one
classifier is what stops it from becoming a fifth cross-cutting concern.

**No entry points found is a real answer** — state it plainly, since it tells the agent this is a
library rather than an application. Do not substitute the exported API surface as a proxy; that
is a different question and would bloat the response.

**Extraction set.** These must be captured from the start; retrofitting any of them means a full
reindex: symbol name, kind, line range, visibility, **signature**, **doc comment first line**,
**file-level package/module identity**, imports and import bindings, call sites with receiver,
**type references**, and per-file content hash. Manifest parsing (`go.mod`, `package.json`,
`pyproject.toml`, `pom.xml`) is a separate small extractor feeding `overview`.

Package identity is not optional: `same_package` resolution for Go and Java depends on it, and so
does entry-point detection. Go's `package main`, Java's `package com.foo;`, Python's module path
(derivable from the file path), TypeScript's module-is-the-file.

**Binaries.** Separate CLI and MCP entry points sharing all core packages, so CLI concerns
(flags, ANSI color, human formatting) never contaminate the machine interface.
