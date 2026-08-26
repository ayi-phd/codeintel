# CodeIntel Architecture

CodeIntel is a deterministic, LLM-free code-intelligence engine written in Go. It extracts structural facts from source code and exposes them to coding agents through MCP.

This document defines the architecture and settled design decisions.

Supporting documents:
- `docs/tool-contracts.md` — tool arguments, output formats, and edge cases
- `docs/reference-findings.md` — analysis of RepoWise and Codemap
- `docs/dependency-evaluation.md` — dependency and parser-runtime evaluation

## 1. Objectives and boundaries

### Primary objective

Reduce the amount of source code a coding agent needs to read when exploring an unfamiliar repository, planning an implementation, and implementing a change. The main optimization target is replacing whole-file `Read` operations with smaller, sufficient tool results.

### Agent workflow

```text
find relevant code → identify symbols → inspect symbols and relationships → understand impact → agent reasons about the change
```

### Boundaries

CodeIntel:
- is LLM-free
- does not use embeddings, vector databases, or RAG
- does not perform natural-language reasoning
- reports deterministic structural facts; the agent performs semantic reasoning
- does not replace Git (`diff`, `log`, `blame`, `status`)
- exposes exactly four MCP tools: `overview`, `search`, `inspect`, `impact`

Do not add another tool without evidence from real agent workflows.

## 2. Core invariants

### Determinism

The same repository state must produce identical stored data and tool output, including ordering. Never let map/set iteration determine observable order; sort explicitly wherever ordering matters.

### Uncertainty

Distinguish weak resolution from ambiguity:

- **Weak:** one plausible target, but evidence is limited. Emit the edge and its named origin.
- **Ambiguous:** two or more equally plausible targets. Emit no edge and increment the unattributed count.

Do not guess. Use named resolution origins rather than numeric confidence scores.

### MCP separation

MCP is a transport layer. Business logic belongs in the core engine and must be usable and testable without MCP.

### Incremental indexing

Persist facts that come from source; derive indexes in memory. Changes to one file should not require reparsing the repository unless the parser fingerprint changes.

## 3. MCP tools

| Tool | Purpose |
|---|---|
| `overview` | Repository or subtree orientation |
| `search` | Find relevant symbols and paths |
| `inspect` | Inspect a symbol or file |
| `impact` | Show the likely change surface of a symbol |

Tool contracts are defined in `docs/tool-contracts.md`.

### Output format

Return one `TextContent` block per tool call. Do not return both text and `structuredContent`.

Use dense text rather than JSON. Group repeated information, especially file paths, to reduce output size. Return only information relevant to the request.

### Token budget

Initial constants:

```text
TOKEN_BUDGET             = 8000
CHARS_PER_TOKEN           = 4
CHAR_BUDGET               = 32000
HOST_CAP_BUDGET_FRACTION  = 0.6
```

Effective budget:

```text
min(CHAR_BUDGET, host_token_cap * HOST_CAP_BUDGET_FRACTION * CHARS_PER_TOKEN)
```

`host_token_cap` comes from `MAX_MCP_OUTPUT_TOKENS`. Estimate from emitted text, not JSON encoding.

Truncation must always be explicit with totals and a `truncated` indicator.

Under budget pressure:
- `search` selects by global rank, then groups results by file
- `impact` truncates weak edges before strong edges
- `impact` preserves totals showing what was omitted

### Measurement

Maintain a benchmark using realistic tasks and external repositories. Measure token usage with and without CodeIntel. Use measurements to tune the `inspect` skeleton threshold, ranking weights, truncation limits, and other values intentionally left open.

## 4. Symbols and identity

Symbols are addressed by identity, not line number. Line ranges remain internal metadata for source slicing.

### Symbol IDs

```text
<rel_path>::<name>
<rel_path>::<class>::<method>
<rel_path>::__module__
```

Examples:

```text
auth/handler.go::Authenticate
auth/handler.go::AuthHandler::Authenticate
auth/handler.go::__module__
```

A separate `qualified_name` stores the dotted display form where applicable.

Range targets use `path.go:140-180`; the single `:` cannot collide with `::`.

### Overloads

Overloads are not encoded in the symbol ID. If an identity matches multiple overloads, return all candidates. Never silently select one.

`search` must return IDs that `inspect` and `impact` can consume directly.

## 5. Parsing and extraction

### Parser

Use the official `github.com/tree-sitter/go-tree-sitter` binding and accept cgo. Keep the parser behind an interface.

Use one Tree-sitter query file and one `LanguageConfig` per language, feeding a single language-neutral extraction pipeline.

Supported v1 languages:
- Go
- Python
- TypeScript
- TSX/JSX
- Java

### Query predicates

Implement:
- `#eq?`
- `#match?`
- `#not-eq?`
- `#not-match?`

The reference query set contains approximately 21 predicate uses, so predicate support is deliberately bounded to the required set. Do not shell out to an external scanner.

### Extraction

The shared traverser converts captures into records without language-specific branches.

Shared captures include:

```text
@symbol.def
@symbol.name
@symbol.params
@symbol.receiver
@symbol.modifiers
@import.statement
@import.module
@call.site
@call.target
@call.receiver
@param.type
```

Also capture package/module identity, documentation comments, symbol kind, visibility, signature, line range, type references, and file content hash.

### Imports

Represent imports as bindings:

```text
(local name, source, original name, alias)
```

Do not reduce imports to source paths.

### Type references

Capture type-position references, including `@param.type`. Go carries significant dependency information in type positions that may not appear as imports or calls, so type references participate in the dependency model.

### Language-specific behavior

Keep language-specific behavior in `.scm` queries, `LanguageConfig`, and registered resolver strategies. Do not add language-specific branches to shared traversal or extraction.

## 6. Dependencies

Current versions are documented in `docs/dependency-evaluation.md`:

| Dependency | Version | Status |
|---|---:|---|
| `go.etcd.io/bbolt` | v1.5.0 | Current |
| `github.com/modelcontextprotocol/go-sdk` | v1.7.0 | Stable v1 |
| `github.com/tree-sitter/go-tree-sitter` | v0.25.0 | Risk: stale relative to Tree-sitter core |

### Tree-sitter dependency risk

`go-tree-sitter` v0.25.0 dates from February 2025 and lags the Tree-sitter C core, now v0.26.x.

Read `docs/dependency-evaluation.md` before implementing the parser. Validate the binding and grammars early; do not build the rest of the system on an unvalidated parser dependency.

C-backed objects must be explicitly closed according to the binding requirements, including Parser, Tree, Query, and QueryCursor.

## 7. Storage

Use bbolt behind a `Store` interface.

Persist forward facts per file:
- file metadata
- symbol records
- edges

Do not persist derived indexes.

Required store operations:
- write all facts for one file
- read facts for one file
- prefix scan
- delete all facts for one file

Write all facts for a file in one transaction.

### Storage location

All CodeIntel state lives under `.codeintel/` at the root of the indexed repository. Do not write repository index state outside this directory. Deleting `.codeintel/` must be safe; it only forces a rebuild.

### Derived data

Build these indexes in memory when loading:
- symbol ID → symbol
- file → symbols
- name → symbols
- subtoken matching data
- sorted file paths
- directory aggregations
- reverse edges
- in-degree counts

The reverse index is the most load-bearing derived structure:
- `impact` uses it to find callers
- `search` ranks using in-degree/centrality
- `overview` ranks modules using it

Its construction must be correct and deterministic.

No inverted search index is required for v1. `search` uses a linear scan; an inverted index may later replace that implementation without changing semantics.

### Parser fingerprint

Compute a fingerprint from `.scm` queries, capture vocabulary, and record schema. A fingerprint change invalidates the entire index and triggers a full rebuild. No schema migration is required for v1.

## 8. File scanning and change detection

Walk the repository while respecting `.gitignore`.

Use modification time and size as the candidate filter, then content hash as the correctness check. The content hash is SHA-256 over raw file bytes.

Do not depend on Git to detect changes. Uncommitted edits must be detected.

v1 has no watcher/daemon. The MCP server is already resident; use an in-memory index with a stat walk and incremental refresh.

## 9. Index architecture

```text
scan → parse → extract → persist → build in-memory indexes → serve tools
```

Full indexing parses the repository and rebuilds the store/index. Incremental indexing reparses changed files and updates their facts.

When stored source bounds no longer match a file, re-parse that file and attempt to relocate the symbol before serving source.

## 10. Resolution

Use this resolver waterfall:

```text
same_file → same_package → import_scoped → import_merged → global_unique
```

Each successful edge records its named origin.

Implement the resolver as a language-keyed strategy registry with a generic default strategy. Language-specific strategies can be registered without changing the shared resolver.

Rules:
- preserve weak edges with their origin
- emit no edge when multiple targets are equally plausible
- increment the unattributed count for ambiguous calls
- keep result ordering deterministic

### Language-specific resolution

**Go**
- package-local resolution
- structural interface satisfaction
- pointer/value receiver handling
- embedded interfaces and structs

**Java**
- same-package resolution
- implicit receivers
- typed-receiver fallback
- `implements` / `extends`
- Maven/Gradle source roots
- preserve overload candidates

**TypeScript**
- explicit `implements` / `extends`
- `tsconfig` paths and `baseUrl`
- barrel re-exports
- index/extension resolution
- npm/pnpm/yarn workspace resolution
- no structural typing in v1

**Python**
- relative imports
- `__init__.py` re-exports
- module aliases
- base classes
- dynamic patterns must not create strong-confidence edges

## 11. Inspect

`inspect` accepts a symbol target or a path target.

### Symbol target

Return the symbol identity, signature, relevant metadata, body, and requested relationships.

Verify stored source bounds before slicing. If bounds have drifted:
1. re-parse the file
2. relocate the symbol
3. use the new bounds if found
4. otherwise mark the result `approximate`

Never silently return a potentially wrong source slice.

If an identity is ambiguous, return all matching candidates.

Large bodies are truncated at a line limit and include an explicit continuation mechanism.

### Path target

Return a signature skeleton without bodies.

If reading the complete file costs fewer tokens than the skeleton, decline and tell the agent to use `Read`. An explicit skeleton request overrides the decline.

## 12. Search

`search` operates on symbols and paths, not arbitrary file contents. Use ripgrep for literal/prose/file-content search.

Search behavior:
- identifier subtoken matching
- multi-term AND semantics
- `kind` filter
- `path` filter
- structural centrality ranking
- deterministic tie-breaking
- file grouping
- signature and caller count
- first documentation-comment line
- report terms with no matches

Selection is by global rank; grouping is presentation only. Use a linear scan in v1.

## 13. Impact

`impact` reports the likely change surface of any symbol.

Include:
- callers
- interface/implementation relationships
- resolution origins
- test callers
- unattributed call count
- weak-confidence relationships

v1 expands only one relationship level. The contracted `depth` parameter may accept depth 2, but v1 does not expand depth 2; report the available deeper-level count without performing the expansion.

Under budget pressure, truncate weak relationships first.

Do not score overall risk or claim that a change is safe/unsafe. Report the structural surface.

## 14. Overview

`overview` reports:
- languages by file count
- modules ranked by in-degree
- symbol counts
- entry points
- dependencies

An optional `path` scopes the displayed results to a subtree. Centrality remains globally computed when output is path-scoped.

If the repository has not been indexed, return an explicit unindexed result.

### Entry-point classification

Entry-point detection is a post-extraction classifier, not parser or resolver logic.

Sources include `go.mod`, `package.json`, `pyproject.toml`, `pom.xml`, and extracted code markers.

| Language | Entry point |
|---|---|
| Go | `main` function, no receiver, package `main` |
| Java | `public static main(String[])` |
| Python | module-level `__main__` guard or `[project.scripts]` |
| TypeScript | `bin` or `main` in `package.json` |

No entry points is a valid result.

## 15. Package layout

```text
cmd/codeintel/           CLI
cmd/codeintel-mcp/       MCP server

internal/parser/         Tree-sitter integration and queries
internal/extract/        captures → records and language configs
internal/scan/           file walking and change detection
internal/store/          Store interface and bbolt implementation
internal/index/          in-memory indexes
internal/resolve/        resolver and language strategies
internal/render/         output budgets and rendering
internal/engine/         application orchestration

bench/                   benchmark harness
```

The MCP server and CLI must not duplicate core logic.

## 16. v1 exclusions

Do not implement:
- Next.js routing
- Django framework edges
- Spring framework edges
- `impact` depth-2 expansion
- watcher/daemon mode
- Svelte/Vue source projection
- inverted search index
- Git replacement tools
- additional MCP tools

## 17. Reference implementations

Reference projects:

```text
~/Dev/Projects/CodeIntel/reference/repowise
~/Dev/Projects/CodeIntel/reference/codemap
```

Use them for algorithms, query examples, resolver behavior, and edge cases. They are not architectural authorities. When a reference conflicts with this document, CodeIntel's architecture wins.

Known findings and corrections are recorded in `docs/reference-findings.md`.
