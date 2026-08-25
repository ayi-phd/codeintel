# Tool contracts

Rough argument and response contracts for the four MCP tools. Decisions behind these live in
`ARCHITECTURE.md`; this file makes them concrete.

Formats below are **illustrative, not final** — exact column widths, label wording, and ranking
weights are for the benchmark to settle. What *is* settled: the argument sets, the output medium,
the information each response carries, and the edge cases.

---

## Shared conventions

**Output medium.** One `TextContent` block per response. Never text *and* `structuredContent` —
most hosts put both in context and we would pay twice for identical data.

**Symbol identity.**

```
<rel_path>::<name>                 scanner/resolver.go::NewResolver
<rel_path>::<class>::<method>      scanner/resolver.go::Resolver::Resolve
<rel_path>::__module__             module-level code
```

Whatever `search` prints, `inspect` and `impact` accept verbatim. Overloads are not disambiguated
in the ID; an ambiguous ID returns all candidates (see `inspect` edge cases).

**Budget.** One global budget, host-cap adaptive:

```
TOKEN_BUDGET = 8000   CHARS_PER_TOKEN = 4   CHAR_BUDGET = 32000
HOST_CAP_BUDGET_FRACTION = 0.6
```

Effective budget is `min(CHAR_BUDGET, host_token_cap() × 0.6 × 4)`. Estimate over emitted text.
Typical responses should land far below this — the budget is a ceiling, not a target.

**Truncation.** Always explicit, always with a total. Selection is by global rank; grouping is
presentation only and never changes what is included.

**Edge labels.** Every relationship carries a named origin, never a bare float. Starter set,
strongest first: `same_file`, `same_package`, `import_scoped`, `import_merged`, `global_unique`.
Ambiguous resolutions produce no edge — only a count of what went unattributed.

---

## Tool `overview`

Orient in an unfamiliar repository or subtree. The first call when you don't know your way
around; **skip it on subsequent calls** — once you have the map, go straight to `search` or
`inspect`. (Framing borrowed from RepoWise's `get_overview`, whose content we do not share.)

| Argument | Type | Default | Justification |
| -------- | ---- | ------- | ------------- |
| `path` | `str?` | repo root | Scoping to a subtree is the second thing an agent wants; a separate tool would cost more schema than one optional argument. |
| `include` | `list[str]?` | `None` | Additive extras, shared convention across tools. |

Modules rank by **in-degree** (what is load-bearing) and display **symbol count** (where the mass
is) — ordering answers importance, the number answers size.

```
codeintel — Go 142 files, Python 38, TypeScript 12 · 4,190 symbols

modules                        dependents  symbols
  scanner/                             47      312
  render/                              12      198
  watch/                                8      141
  mcp/                                  3       96

entry points
  main.go::main
  cmd/codeintel-mcp/main.go::main

dependencies
  go.mod  modelcontextprotocol/go-sdk, bbolt, go-tree-sitter, fsnotify
```

**~180 tokens.** Replaces the `ls` / `find` / `wc -l` / `cat go.mod` sequence an agent otherwise
runs, which costs several times that in raw output.

**Edge cases.** Unparsed languages appear in the file counts with symbols omitted, never silently
as zero. An empty or unindexed repo says so rather than returning an empty skeleton.

---

## Tool `search`

Find relevant code and resolve it to symbols. Covers symbols and paths — not file contents, which
remain ripgrep's job.

| Argument | Type | Default | Justification |
| -------- | ---- | ------- | ------------- |
| `query` | `str` | required | — |
| `kind` | `str?` | all | Turns search into filtered enumeration ("all types in `scanner/`"), which is a large share of real exploration. Earns its schema cost. |
| `path` | `str?` | repo root | Same subtree primitive as `overview(path)`. |

Matching is on identifier subtokens (`getUserByID` → `get`, `user`, `by`, `id`), multi-term AND,
ranked by structural centrality.

```
files matching "resolve" (2)
  scanner/resolver.go        18 symbols
  scanner/resolve_test.go     7 symbols

symbols matching "resolve" — 12 of 47
scanner/resolver.go
  Resolver             type                                        31 refs
  Resolver::Resolve    (ctx context.Context, name string) (*Symbol, error)   18 refs
  Resolver::resolveOne (name string) *Symbol                        4 refs
scanner/filegraph.go
  fuzzyResolve         (imp, from string) []string                 12 refs

also matched: render/tree.go (3), watch/state.go (2), mcp/main.go (1)
no matches for: "cache"
```

**~230 tokens** for 12 results.

Three lines carry disproportionate weight. **Files first** because a path match is usually the
stronger orientation signal, and ranking paths against symbols would compare incomparable things.
**`also matched`** gives the distribution — itself an answer to a concept search — at one line
rather than the symbols themselves. **`no matches for`** reports dead query terms so the agent
rewords instead of silently trusting a narrowed result.

**Edge cases.** Zero matches suggests the nearest subtokens that do exist rather than returning
empty. A `kind` or `path` filter that eliminates everything says which filter did it.

---

## Tool `inspect`

Understand a symbol or a file. **The target type sets the body default** — a symbol returns its
body, a path returns a signature skeleton — so the common case needs no argument.

| Argument | Type | Default | Justification |
| -------- | ---- | ------- | ------------- |
| `target` | `str` | required | Symbol ID or path. One argument, not two, because they never coexist. |
| `include` | `list[str]?` | `None` | Additive only. Initial vocabulary deliberately minimal (`skeleton` to force a skeleton on a small file). |

### Symbol target

```
scanner/resolver.go::Resolver::Resolve
func (r *Resolver) Resolve(ctx context.Context, name string) (*Symbol, error)
Resolves a name to a symbol through the tier waterfall.

calls      Resolver::resolveOne, Resolver::sameFile, Index::Lookup
called by  18 → impact

func (r *Resolver) Resolve(ctx context.Context, name string) (*Symbol, error) {
    if sym := r.sameFile(name); sym != nil {
        return sym, nil
    }
    ...
}
```

**~90 tokens plus the body.** Against ~3,700 for `Read` on a 312-line file — the largest single
reduction available, and the reason `inspect` returns bodies at all.

Callers are a count plus a pointer, not a list: the full list is `impact`'s job, and duplicating
it here would pay for the same data in two tools.

### Path target

```
scanner/resolver.go — 312 lines, 14 symbols

type Resolver                                                    31 refs
  NewResolver(idx *Index) *Resolver                               8 refs
  Resolver::Resolve(ctx context.Context, name string) (*Symbol, error)   18 refs
  Resolver::resolveOne(name string) *Symbol                       4 refs
func fuzzyResolve(imp, from string) []string                     12 refs
```

**~130 tokens** against ~3,700 to read the file.

### Declining

```
scanner/types.go is 84 lines (~1,000 tokens). Read it directly —
a skeleton would cost more than the file.
```

Rule 6 made concrete: a tool that refuses to be used is a token win. Pass `include=["skeleton"]`
to override.

**Edge cases.** An **ambiguous ID** (overloads, re-exports) returns every candidate with its
signature and never silently picks one. **Bounds are verified** before slicing; on mismatch the
file is re-parsed to relocate the symbol, and if that fails the response is marked `approximate`
rather than serving wrong code as fact. **Oversized bodies** are cut at a line cap with an
explicit continuation token, never silently truncated. An **unindexed target** says so instead of
returning empty.

---

## Tool `impact`

The likely change surface of a symbol. Covers any symbol — "I'm changing this struct, what
breaks" is as common as the function case.

| Argument | Type | Default | Justification |
| -------- | ---- | ------- | ------------- |
| `symbol` | `str` | required | — |
| `depth` | `int` | `1` | Contracted at 1–2. **v1 implements depth 1 only**; depth 2 counts are reported without expansion. |

```
scanner/resolver.go::Resolver::Resolve — 18 callers in 6 files

scanner/filegraph.go
  BuildFileGraph                    calls    same_package
  resolveImports                    calls    same_package
mcp/main.go
  handleSearch                      calls    import_scoped
render/depgraph.go
  buildEdges                        calls    import_scoped

interface
  Lookup (scanner/iface.go::Lookup) — Resolve satisfies it; 7 further callers

tests (4)
scanner/resolver_test.go
  TestResolveSameFile, TestResolveAmbiguous, TestResolveMiss
mcp/main_test.go
  TestHandleSearch

weak (2)
render/tree.go
  renderNode                        calls    global_unique

4 unresolved call sites naming "Resolve" were not attributed.
depth 2: 47 callers (not expanded)
```

**~260 tokens.** Reading six caller files to answer the same question costs well over 20,000.

The **interface** block is the part most easily missed and most consequential: changing a method
that satisfies an interface impacts callers of the *interface*, not only direct callers of the
concrete method. **Tests are grouped and name-only** — which tests to run and update, without
spending signature lines on them. **`weak`** is a separate trailing block so the agent can see at
a glance what is solid versus inferred, and skim past the uncertain tail. The **unattributed
count** keeps the known gap explicit without multiplying the list by every ambiguous candidate.

**Edge cases.** Zero callers is a real and useful answer — state it plainly, since "nothing
depends on this" is exactly what an agent wants before deleting something. Under budget pressure
the **weak tail truncates first**; strong edges are what definitely breaks. `impact` should be
the most reluctant of the four to truncate at all, because an incomplete "what breaks" list can
ship a bug, whereas an incomplete search costs one more cheap call.

---

## Open questions

**`include` vocabulary.** Each value is permanent schema cost. Starting with `skeleton` alone.
Plausible later additions — `callees` (bodies of what this calls, RepoWise's `get_symbol depth`),
`imports` — should wait for evidence that an agent actually stalls without them.

**Entry-point detection is language-specific** in a way nothing else in the design is: `main()`
in Go and Java, `if __name__ == "__main__"` in Python, `bin`/`main` fields in `package.json`.
That is per-language logic living outside the resolver, and it needs an architectural home. To
be decided during implementation planning.

**Ranking weights** for search centrality, and the line-count threshold at which `inspect`
declines a path, are both deliberately unspecified. The benchmark decides them.
