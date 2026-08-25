# CodeIntel v1 — Implementation Plan

## 1. Purpose

This document is the implementation plan for CodeIntel v1.

CodeIntel is a codebase-intelligence system written in Go. It parses source code, builds a persistent representation of symbols and relationships, and exposes a small set of tools that an AI coding agent can use to understand an unfamiliar repository efficiently.

The implementation should be incremental. Each milestone must produce a working, testable capability before the next milestone begins.

The implementation must follow the decisions in:

- `ARCHITECTURE.md`
- `docs/tool-contracts.md`

Read both documents before starting implementation.

If the implementation reveals that a decision in `ARCHITECTURE.md` cannot work as specified, **stop and report the problem**. Do not silently change the architecture.

---

# 2. v1 Scope

## Supported languages

CodeIntel v1 supports:

- Go
- Python
- TypeScript
- TSX/JSX
- Java

All five grammars must be supported from the beginning.

The extraction layer must therefore be language-neutral. Language-specific behavior belongs in:

1. Tree-sitter query files (`.scm`)
2. `LanguageConfig`
3. Registered resolver strategies

Do not add language-specific branches to shared traversal or extraction code.

## Tools

v1 exposes exactly four tools:

- `inspect`
- `search`
- `impact`
- `overview`

Do not implement additional tools in v1.

## Deferred functionality

The following are explicitly out of scope for v1:

- Framework-specific edges:
  - Next.js routing
  - Django
  - Spring
- `impact` depth-2 expansion
- Watcher/daemon mode
- Source projection for Svelte/Vue
- An inverted search index

Do not add these while implementing v1 unless the architecture explicitly requires them.

---

# 3. Implementation Rules

These rules apply to the entire project.

### Rule 1 — Follow the architecture

`ARCHITECTURE.md` is authoritative.

If a task appears to conflict with it:

1. Stop.
2. Identify the conflict.
3. Report it.
4. Do not silently invent a new design.

### Rule 2 — Follow the tool contracts

`docs/tool-contracts.md` defines the public behavior of the tools, including:

- arguments
- output format
- edge cases
- limits

The implementation must conform to those contracts.

### Rule 3 — Determinism is mandatory

Any output whose ordering is observable must be deterministic.

Never rely on Go map or set iteration order.

Sort explicitly wherever ordering affects:

- stored records
- index construction
- search results
- impact results
- overview results
- serialized output
- benchmark output

### Rule 4 — Every task must have tests

Do not consider a task complete until its behavior is covered by tests appropriate to the task.

### Rule 5 — Keep language-specific behavior isolated

Do not add code such as:

```go
if language == "go" {
    ...
} else if language == "python" {
    ...
}
```

inside shared traversal, extraction, indexing, or rendering code.

Instead, put language-specific behavior in:

- `.scm` queries
- `LanguageConfig`
- resolver strategies
- other explicitly language-specific components

### Rule 6 — Prefer explicit behavior over clever behavior

The system is intended to be consumed by coding agents. Predictability is more important than clever inference.

When resolution is ambiguous, **do not guess**.

---

# 4. Overall Architecture

The implementation is divided into six milestones.

| Milestone | Tasks | Result |
|---|---:|---|
| 1. Indexing pipeline | 1–11 | A repository can be indexed in all supported languages |
| 2. `inspect` | 12–15 | A complete vertical slice is working and measured |
| 3. Relationships | 16–19 | `impact` can report callers and relationships |
| 4. Query tools | 20–22 | `search` and `overview` are implemented |
| 5. Language resolution | 23–25 | Higher-confidence resolution for each language |
| 6. Hardening | 26–28 | Determinism and performance are verified |

## Milestone 2 is the first major checkpoint

Milestone 2 is intentionally a vertical slice.

By the end of it, the following must work together:

- Tree-sitter parsing
- extraction
- persistent storage
- incremental indexing
- the in-memory index
- the engine
- the MCP server
- `inspect`
- token measurement

The resolver is deliberately not required for this checkpoint.

The benchmark must determine whether `inspect` actually reduces the amount of source code an agent needs to consume.

**If the benchmark does not demonstrate a meaningful reduction, stop before implementing the remaining tools and reassess the design.**

---

# 5. Repository Structure

Create the following package structure:

```text
cmd/codeintel/           CLI entry point
cmd/codeintel-mcp/       MCP server entry point

internal/parser/         Tree-sitter integration, query loading, predicates
internal/extract/        Captures → records and language configurations
internal/scan/           File walking, language detection, change detection
internal/store/          Store interface and bbolt implementation
internal/index/          In-memory indexes and derived structures
internal/resolve/        Resolver waterfall and strategy registry
internal/render/         Dense-text rendering, budgets, truncation
internal/engine/         Application orchestration/API used by MCP

bench/                   Token benchmark harness
```

The CLI and MCP server must remain thin. Both should call the shared application logic through `internal/engine`.

---

# Milestone 1 — Indexing Pipeline

## Task 1 — Create the repository skeleton

Create the Go module and package structure described above.

Do not implement application logic yet.

### Acceptance criteria

The following commands succeed:

```text
go build ./...
go test ./...
```

Both binaries start successfully and print usage information.

---

## Task 2 — Integrate Tree-sitter

Integrate:

- `github.com/tree-sitter/go-tree-sitter`
- Go grammar
- Python grammar
- TypeScript grammar
- TSX grammar
- Java grammar

The parser package must be able to:

1. parse a source file
2. execute a Tree-sitter query
3. return captures

Create tests using real source files for all five grammars.

At this stage, verify that function/method names can be extracted from each grammar.

### Dependency risk — treat this as a project risk, not routine setup

`go-tree-sitter` is the most fragile dependency in this project.

The dependency evaluation records that the binding was at **v0.25.0 in February 2025**, roughly 18 months old relative to this implementation plan, with no GitHub releases, while the Tree-sitter C core has moved to **v0.26.x**. The Go binding therefore lags the underlying C core.

Read `docs/dependency-evaluation.md` before implementing this task.

Do not bury this risk. Establish early whether the selected binding and grammars are viable for the project. If the dependency cannot meet the requirements of this architecture, stop and report the problem before building the rest of the indexing pipeline on top of it.

Also establish correct C-memory ownership immediately. The binding requires explicit `Close()` calls for objects holding C memory, including Parser, Tree, Query, and QueryCursor. Do not rely on Go finalizers for this.

### Acceptance criteria

- A real fixture parses successfully for each grammar.
- Function or method names can be extracted for each grammar.
- cgo cross-compilation is tested on at least one non-host target.
- All C-backed objects are explicitly closed according to the Tree-sitter binding requirements.
- `docs/dependency-evaluation.md` has been read and the dependency risk has been explicitly validated.

---

## Task 3 — Implement Tree-sitter predicates

Implement evaluation for:

- `#eq?`
- `#match?`
- `#not-eq?`
- `#not-match?`

The Tree-sitter binding exposes predicates but does not evaluate them for us.

The reference query set contains approximately **21 predicate uses across the RepoWise query files**. That makes this a deliberately bounded port rather than an open-ended query-language implementation. Use that scope to keep the implementation small and focused.

Do not implement a general Tree-sitter predicate engine beyond what the project actually needs.

### Acceptance criteria

Unit tests cover:

- matching positive cases
- matching negative cases
- non-matching positive cases
- non-matching negative cases

The complete set of predicate usages in the reference queries is covered.

---

## Task 4 — Add language query files and configurations

Create:

```text
internal/extract/queries/go.scm
internal/extract/queries/python.scm
internal/extract/queries/typescript.scm
internal/extract/queries/tsx.scm
internal/extract/queries/java.scm
```

Before writing these queries, read the corresponding reference queries in:

```text
~/Dev/Projects/CodeIntel/reference/repowise/packages/core/src/repowise/core/ingestion/queries/
```

Use those files as a reference for extraction behavior and edge cases. Do not copy assumptions into shared code merely because they exist in the reference implementation.

Create one `LanguageConfig` for each language.

The configuration must describe, at minimum:

- symbol node types
- symbol kind
- visibility rules
- parent extraction
- documentation-comment location

The shared capture vocabulary should include:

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

Also capture:

- package/module identity
- documentation comments

### Why `@param.type` matters

Do not treat type-position captures as optional metadata.

Go puts a significant part of its dependency surface in type positions, and those dependencies may not be represented by an import or call. A type reference can therefore establish a real relationship between symbols even when there is no executable call and no additional import information to follow.

`@param.type` must be captured so the later indexing and relationship layers have the information needed to model those dependencies.

### Important language differences

These differences must be represented in the language configuration or query files rather than hard-coded into the shared traverser:

- Go and Java/TypeScript/Python place documentation comments differently.
- Go visibility is based on capitalization.
- Java visibility uses modifiers.
- Python uses its naming convention.
- TypeScript uses `export`.
- Go method ownership can be derived from the receiver.
- Other languages derive ownership primarily from nesting.
- TSX should reuse the TypeScript configuration wherever possible.

### Acceptance criteria

For each language, create a golden test fixture containing:

- functions
- methods
- types/classes
- imports
- aliased imports
- named imports
- calls
- type references, including parameter types

The tests must assert the exact expected captures.

---

## Task 5 — Implement the extraction pipeline

Implement a language-neutral traverser that converts Tree-sitter captures into CodeIntel records.

The traverser must be driven entirely by the language configuration.

Extract all fields required by `ARCHITECTURE.md`, including:

- name
- kind
- line range
- visibility
- signature
- first line of documentation comment
- file-level package/module identity
- imports
- import bindings
- call sites
- call receivers
- type references

### Import representation

Imports must be represented as named bindings:

```text
(local name, source, original name, alias)
```

Do not represent imports only as path strings.

This is necessary because Python and TypeScript imports cannot be modeled correctly using only a source path.

Capture this information even when a later component does not yet consume it.

### Type references

Preserve the type-reference information captured by `@param.type` and the other type-position captures defined by the architecture.

Do not discard type references merely because the initial generic resolver does not use every one of them.

### Acceptance criteria

Fixture repositories for all supported languages produce exactly the expected records.

The shared traverser must contain **no language-specific branches**.

---

## Task 6 — Implement symbol identities

Implement the symbol identity formats:

```text
<relative-path>::<name>
<relative-path>::<class>::<method>
<relative-path>::__module__
```

Identity parsing must also support range-qualified input such as:

```text
path.go:140-180
```

Do not allow the `:` in a range to conflict with the `::` separator.

Java overloads are intentionally not represented as distinct identities.

If an identity is ambiguous because of overloads, preserve all candidates and resolve the ambiguity when reading the identity.

### Acceptance criteria

Tests cover:

- identity construction
- identity parsing
- round trips
- nested methods
- module identities
- range-qualified identities
- Java overload ambiguity

---

## Task 7 — Implement content hashing and parser fingerprints

Compute a SHA-256 hash of each source file's raw bytes.

Also compute a parser fingerprint derived from:

- `.scm` query files
- capture vocabulary
- record schema

Changing any of these must change the fingerprint.

Unrelated changes must not change it.

### Acceptance criteria

Tests demonstrate:

- changing a query changes the fingerprint
- changing capture definitions changes the fingerprint
- changing the record schema changes the fingerprint
- unrelated changes do not change the fingerprint

When the fingerprint changes, discard the existing index and perform a full reindex.

Do not implement schema migration for v1.

---

## Task 8 — Implement persistent storage

Create a `Store` interface and a bbolt implementation using:

```text
go.etcd.io/bbolt
```

Use the version specified by the architecture/dependency documentation.

The store must contain buckets for:

- file metadata
- symbol records

Edges will be added later.

Required operations:

- write all facts for one file
- read facts for one file
- prefix scan
- delete all facts for one file

All facts for a single file must be written in one bbolt transaction.

Persist forward facts only. Reverse indexes are derived when the index is loaded.

### Acceptance criteria

Tests cover:

- write
- read
- replacing an existing file
- ensuring old records disappear after replacement
- deleting a file

---

## Task 9 — Implement file scanning and change detection

Walk the repository while respecting `.gitignore`.

Detect language by file extension.

Use:

1. modification time
2. file size
3. content hash

as the change-detection mechanism.

Modification time and size may be used as fast filters, but the content hash determines whether the file actually changed.

Do not use Git as a dependency.

### Acceptance criteria

Tests demonstrate:

- unchanged files are not reparsed
- touching a file without changing its contents does not reparse it
- modifying a file is detected
- uncommitted changes are detected

---

## Task 10 — Build the in-memory index

When the persisted data is loaded, construct the following in-memory structures:

- lookup by symbol ID
- lookup by file
- lookup by name
- sorted file-path list
- per-directory aggregations

Do not build a subtoken or inverted index. Task 20 performs subtoken matching by linear scan, which is sufficient at v1 scale.

Reverse edges will be added later.

All structures must have deterministic iteration order.

### Acceptance criteria

Loading the same fixture repository twice produces byte-identical index structures.

This is a critical determinism test.

---

## Task 11 — Implement indexing orchestration

Connect:

```text
scan → extract → store → index
```

Support:

- full indexing
- incremental indexing

### Acceptance criteria

A real multi-language repository can be indexed.

Running the indexer again without changes:

- performs no unnecessary parsing
- completes near-free relative to the initial indexing run

Changing one file:

- reparses exactly that file
- updates only its affected records

Changing the parser fingerprint:

- discards the old index
- performs a full rebuild

Record and report indexing timings.

---

# Milestone 2 — `inspect`

## Task 12 — Implement rendering and output budgets

Create the rendering utilities and budget handling described in `ARCHITECTURE.md`.

Support:

- output budgets
- host-cap adaptation through `MAX_MCP_OUTPUT_TOKENS`
- truncation
- explicit totals when output is truncated

Estimate tokens using:

```text
4 characters ≈ 1 token
```

The budget is a maximum, not a target.

### Acceptance criteria

Tests cover:

- budget calculations
- host-cap clamping
- truncation
- explicit totals after truncation

---

## Task 13 — Implement `inspect` for symbol targets

`inspect` must support symbol targets.

Before slicing a stored source range:

1. verify that the stored bounds still match the source file
2. if they do not match, re-parse the file
3. attempt to relocate the symbol
4. if relocation succeeds, use the new range
5. if relocation fails, mark the result as `approximate`

Never silently return potentially incorrect source.

If an identity is ambiguous, return all candidates.

If a body exceeds the line limit:

- truncate it
- return a continuation token

### Acceptance criteria

Tests cover:

- normal symbol inspection
- unchanged source bounds
- changed bounds that can be relocated
- changed bounds that cannot be relocated
- ambiguous identities
- oversized symbol bodies

This area deserves particularly strong testing because returning incorrect code is worse than returning incomplete code.

---

## Task 14 — Implement `inspect` for file targets

For a file target, return the signature skeleton specified by the tool contract.

If the file is small enough that the skeleton would cost more tokens than reading the file directly, return the configured decline response instead.

`include=["skeleton"]` must override the decline.

The exact decline threshold is intentionally left open for benchmark tuning.

### Acceptance criteria

Tests cover:

- large file → skeleton
- small file → decline
- explicit skeleton request → skeleton regardless of threshold

---

## Task 15 — Add the MCP server and run the first benchmark

Create the MCP server using the specified MCP Go SDK.

Expose only:

```text
inspect
```

at this stage.

The MCP server communicates with the existing engine. Do not duplicate application logic in the MCP layer.

Build a benchmark harness in `bench/`.

The benchmark must compare:

- using CodeIntel
- using ordinary `Read`

Measure tokens-to-answer for at least:

1. inspecting a symbol
2. obtaining a file skeleton
3. handling a small file where `inspect` declines

The MCP response must contain exactly one `TextContent` block.

Do not return both text content and `structuredContent`, because the host may count both toward the output.

Accept reasonable parameter aliases such as:

```text
target
symbol
id
```

Validation errors should be explicit and useful.

### Acceptance criteria

- Claude Code can call `inspect` over stdio.
- The benchmark runs against a real repository.
- At least three scenarios produce token comparisons.
- The benchmark demonstrates whether `inspect` actually reduces token usage.

### Milestone checkpoint

**Stop here and evaluate the benchmark.**

If `inspect` does not produce a meaningful reduction in token usage, do not continue blindly into the remaining milestones. Reassess the design and rendering strategy first.

---

# Milestone 3 — Relationships

## Task 16 — Implement the resolver

Implement the resolver as a waterfall of increasingly broad resolution strategies:

```text
same_file
    ↓
same_package
    ↓
import_scoped
    ↓
import_merged
    ↓
global_unique
```

Each resolved edge must record the origin/tier that produced it.

If two or more targets are equally plausible, do not choose between them.

Instead:

- emit no edge
- increment the unattributed counter

## Resolver architecture

The resolver must use a strategy registry keyed by language.

The registry must contain:

- a generic strategy set used by default
- language-specific strategy sets that can be registered later

All four languages must therefore produce relationships in this milestone using the generic resolver.

Milestone 5 will add language-specific strategies without restructuring the resolver.

Before implementation, read the corresponding reference resolver in:

```text
reference/repowise/.../call_resolver.py
```

Use it to understand:

- the resolution tiers
- the refusal-to-guess behavior
- deterministic ordering

Do not assume that call syntax has the same meaning in every language.

For example, whether a bare function call has an implicit receiver is language-specific.

### Acceptance criteria

Tests cover every resolution tier.

Tests also verify:

- ambiguous resolution creates no edge
- ambiguous resolution increments the unattributed count
- all four languages can produce edges
- resolving the same repository twice produces identical edges in identical order

---

## Task 17 — Persist edges and build reverse indexes

Persist forward edges by file.

When the index is loaded, construct:

- reverse-edge index
- in-degree counts

in memory.

Do not persist reverse indexes.

### Why this structure matters

The reverse index is the **most load-bearing derived structure in the system**.

It is not merely an optimization:

- `impact` depends on it to find callers
- `search` uses in-degree/centrality information for ranking
- `overview` uses it to rank modules by importance

Therefore, correctness of the reverse index is critical to the correctness of all three tools.

Treat its construction and determinism as a high-priority part of the indexing pipeline.

### Acceptance criteria

Tests verify:

- reverse lookups
- in-degree counts
- replacement/deletion behavior
- deterministic construction

Use a fixture repository with manually verified edge counts.

---

## Task 18 — Implement inheritance and implementation relationships

Add relationship edges needed for `impact`.

### Go

Compute structural interface satisfaction.

Cover:

- pointer receivers
- value receivers
- embedded interfaces
- embedded structs

### Java

Read explicit:

- `implements`
- `extends`

relationships from the AST.

### TypeScript

Read explicit:

- `implements`
- `extends`

relationships.

Do not implement structural typing in v1.

### Python

Read base classes.

Duck typing may create weak-confidence edges, but it must not create strong-confidence edges.

### Acceptance criteria

Each language-specific case has tests.

At minimum, the fixture suite must demonstrate an interface-mediated caller for:

- Go
- Java

Go requires substantially more implementation work than the other languages because interface satisfaction is implicit.

---

## Task 19 — Implement `impact`

Implement `impact` exactly according to `docs/tool-contracts.md`.

The output must contain:

1. callers grouped by file
2. resolution origins
3. an interface-related section
4. tests grouped separately by name only
5. weak-confidence relationships as the final section
6. the unattributed count
7. the contracted depth-2 count

v1 only expands one level.

If the contract accepts a depth-2 value, return the appropriate count without expanding the second level.

Under output pressure, truncate the weak-confidence section first.

A target with no callers must return an explicit, understandable zero-callers result.

### Acceptance criteria

Fixture output matches the tool contract exactly.

Tests cover:

- normal callers
- interface-mediated callers
- test callers
- weak-confidence callers
- ambiguous/unattributed calls
- zero callers
- output-budget truncation
- depth-2 count without expansion

---

# Milestone 4 — Query Tools

## Task 20 — Implement `search`

Implement:

- subtoken matching
- multi-term AND matching
- `kind` filtering
- `path` filtering
- centrality-based ranking
- deterministic tie-breaking
- grouping by file
- `also matched` distribution
- `no matches for` reporting

For example:

```text
getUserByID
```

must match subtokens such as:

```text
get
user
by
id
```

All search terms must match unless the contract specifies otherwise.

Do not build an inverted index in v1.

A linear scan is sufficient.

Selection is based on global rank. File grouping is presentation only and must not change which results are selected.

### Acceptance criteria

Tests verify:

- exact output shape
- deterministic ordering
- subtoken matching
- AND semantics
- filters
- dead-term reporting
- filters that eliminate every result
- ranking tie-breakers

---

## Task 21 — Implement manifest extraction and entry-point detection

Parse the following manifests:

```text
go.mod
package.json
pyproject.toml
pom.xml
```

Extract:

- module/package identity
- dependencies

Implement entry-point detection as a post-extraction pass over symbol records plus manifest data.

Use these rules:

| Language | Entry-point rule |
|---|---|
| Go | `main` function, no receiver, in a `main` package |
| Java | `public static main(String[])` |
| Python | module-level `__main__` guard or `[project.scripts]` |
| TypeScript | `bin` or `main` in `package.json` |

Keep these rules in one language-specific classification table.

Do not put entry-point detection into the parser or resolver.

### Acceptance criteria

For each language:

- a real manifest is parsed
- dependencies are extracted
- entry points are detected in an executable repository
- a library repository reports no entry points clearly

---

## Task 22 — Implement `overview`

`overview` must report:

- languages by file count
- modules ranked by in-degree
- symbol count
- entry points
- dependencies

Support an optional `path` argument to scope the output to a subtree.

Centrality/ranking must remain globally computed even when the output is path-scoped.

If the repository has not been indexed, return an explicit “not indexed” result rather than an empty overview.

### Acceptance criteria

Tests verify:

- output against a real repository
- path scoping
- language counts
- module ranking
- symbol counts
- entry points
- dependencies
- unindexed repository behavior

---

# Milestone 5 — Language-Specific Resolution

The generic resolver from Task 16 should now be functioning for all languages.

Use the benchmark/confidence data to determine which language-specific resolver should be implemented first.

Prioritize the language with the highest proportion of `global_unique` resolutions.

TypeScript is expected to be the first priority, but this should be confirmed by measurement rather than assumed.

---

## Task 23 — TypeScript module resolution

Implement:

- `tsconfig.json` `paths`
- `tsconfig.json` `baseUrl`
- barrel re-export resolution
- index-file resolution
- extension probing
- npm workspace resolution
- pnpm workspace resolution
- yarn workspace resolution

For barrel files, follow re-exports by one hop.

Use the corresponding RepoWise resolver components as implementation references where appropriate.

### Acceptance criteria

Tests demonstrate:

- path aliases resolve to real files
- barrel re-exports resolve
- workspace-internal imports resolve
- the proportion of `global_unique` edges decreases measurably on TypeScript fixtures

---

## Task 24 — Java resolution

Implement:

- same-package resolution
- implicit receiver resolution
- typed-receiver fallback
- Maven source roots
- Gradle source roots

A bare call such as:

```text
foo()
```

may refer to an instance method on the current class.

Preserve overload candidates instead of collapsing them into one target.

Use the relevant RepoWise resolution logic as a reference.

### Acceptance criteria

Tests demonstrate:

- same-package calls resolve without imports
- implicit receivers resolve
- typed receivers resolve
- overload candidates remain distinct
- Maven source roots work
- Gradle source roots work

---

## Task 25 — Python resolution

Implement:

- package-relative imports
- `__init__.py` re-exports
- module aliasing

Dynamic patterns should not result in confidently incorrect edges.

Where the resolver cannot establish a target reliably, produce a weak-confidence result or no edge according to the confidence model.

### Acceptance criteria

Tests demonstrate:

- relative imports resolve
- `__init__.py` re-exports resolve
- module aliases resolve
- dynamic patterns do not create incorrect strong-confidence edges

Python should be treated as an important test of the system's “refuse to guess” behavior.

---

# Milestone 6 — Hardening

## Task 26 — Prove determinism

Index the same repository twice from a clean state.

Compare:

- stored bytes
- all four tool outputs
- index structures
- edge ordering

Everything must be byte-identical where serialization is involved and logically identical everywhere else.

Run the test:

- repeatedly
- under `-race`
- with different `GOMAXPROCS` values

### Acceptance criteria

The determinism test passes consistently.

Pay particular attention to concurrent extraction and map iteration.

---

## Task 27 — Complete the benchmark

Expand the benchmark to cover all four tools:

- `inspect`
- `search`
- `impact`
- `overview`

Create realistic agent tasks covering:

1. exploring an unfamiliar repository
2. planning a change
3. making a change

For each scenario, compare:

- tokens used without CodeIntel
- tokens used with CodeIntel

Use substantial external repositories in each supported language.

Do not tune the system only against the CodeIntel repository itself.

Use the benchmark to tune the values that were intentionally left unspecified earlier, including:

- `inspect` decline threshold
- ranking weights
- truncation limits

### Acceptance criteria

Commit a reproducible benchmark table containing the scenarios and measured token counts.

---

## Task 28 — Documentation and final consistency pass

Review:

- `ARCHITECTURE.md`
- `docs/tool-contracts.md`
- README
- implementation comments
- benchmark documentation

Update the architecture documentation where the implementation revealed a genuine discrepancy.

Replace estimated numbers with measured numbers where appropriate.

The README must explain:

- what CodeIntel does
- installation
- indexing
- available tools
- basic usage

Any token figures in `docs/tool-contracts.md` that were previously based only on character-count arithmetic should be replaced with measured values and explicitly labeled as such.

### Acceptance criteria

The documentation does not claim performance numbers that contradict the benchmark.

---

# 6. Final v1 Definition of Done

CodeIntel v1 is complete when all of the following are true:

### Parsing and extraction

- Go, Python, TypeScript, TSX, and Java are supported.
- Extraction is language-neutral.
- Language-specific behavior is isolated in configuration/query/strategy code.
- Symbol, import, call, type-reference, package/module, and documentation information is extracted.

### Indexing

- Full indexing works.
- Incremental indexing works.
- Content hashing detects real changes.
- Parser fingerprints trigger full rebuilds.
- Data is persisted in bbolt.
- In-memory indexes are rebuilt deterministically.
- The reverse-edge index is correct and deterministic.

### Resolution

- Generic resolution works for all supported languages.
- Ambiguous resolution does not guess.
- Resolution confidence/origin is recorded.
- Language-specific strategies improve resolution for TypeScript, Java, and Python.
- Go interface satisfaction is supported.

### Tools

The MCP server exposes:

- `inspect`
- `search`
- `impact`
- `overview`

All tools conform to `docs/tool-contracts.md`.

### Output

- Output is deterministic.
- Output budgets are enforced.
- Truncation is explicit.
- MCP responses do not duplicate content.

### Validation

- Unit and integration tests pass.
- Determinism tests pass repeatedly.
- Tests pass under `-race`.
- Benchmark results are reproducible.
- The benchmark demonstrates whether CodeIntel provides a meaningful token-efficiency improvement.

---

# 7. How to Execute This Plan

Implement the tasks in order.

For each task:

1. Read the relevant sections of `ARCHITECTURE.md`.
2. Read the relevant sections of `docs/tool-contracts.md`.
3. Inspect existing code before creating new abstractions.
4. Implement only the scope of the current task.
5. Add or update tests.
6. Run the relevant tests.
7. Run the full test suite when the task affects shared infrastructure.
8. Do not silently change architectural decisions.
9. Do not move deferred v1 functionality into scope.
10. Do not proceed past a milestone whose acceptance criteria have not been met.

At the end of each milestone, verify that the milestone's stated result actually works before beginning the next milestone.

The most important checkpoint is the end of Milestone 2. The benchmark at that point determines whether the core premise — that CodeIntel can materially reduce the amount of source code an agent needs to consume — has been demonstrated. If it has not, stop and reassess before adding more functionality.
