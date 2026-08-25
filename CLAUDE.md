# CodeIntel — Instructions for Claude Code

CodeIntel is a deterministic, LLM-free code-intelligence engine written in Go, exposed to coding agents through MCP. The engine discovers structural facts; the agent does the reasoning.

## Read first

Before implementing or making design decisions, read:

- **`ARCHITECTURE.md`** — authoritative system design, principles, and settled decisions.
- **`PLAN.md`** — ordered implementation tasks and acceptance criteria.
- **`docs/tool-contracts.md`** — MCP arguments, output formats, and edge cases.

Supporting references:

- `docs/reference-findings.md` — findings and caveats from RepoWise/Codemap.
- `docs/dependency-evaluation.md` — dependency and parser-runtime evaluation.

If implementation conflicts with an architectural decision, **stop and report the conflict**. Do not silently redesign it.

## Implementation rules

1. **Follow the plan in order.** Implement the current task only; don't pull deferred functionality forward.
2. **Inspect before changing.** Read the relevant architecture, inspect existing code/tests, then make the smallest change that satisfies the task.
3. **Every task needs tests.** Add regression tests for bugs. Do not weaken tests to make code pass.
4. **Determinism is correctness.** Never let map/set iteration determine observable ordering. Sort explicitly; preserve determinism under concurrency.
5. **Keep MCP thin.** Business logic belongs in the core engine and must be testable without MCP.
6. **Keep language-specific behavior isolated.** Put it in `.scm` queries, `LanguageConfig`, or language-specific resolver strategies—not scattered `if language == ...` branches.
7. **Do not guess.** Ambiguous relationships must follow the architecture's confidence/ambiguity rules and retain their named origin.
8. **Measure before optimizing.** Use the project's benchmarks for token reduction, thresholds, ranking, truncation, and resolver quality.

## Non-negotiables

- The primary objective is **reducing tokens sent to the frontier LLM**. Judge features by their contribution to the overall agent workflow, not by whether every internal component directly saves tokens.
- No LLM calls, embeddings, vector DB, RAG, or natural-language reasoning in the engine.
- Exactly four MCP tools: `overview`, `search`, `inspect`, `impact`.
- No Git-replacement features such as diff, log, blame, or status.
- Do not add speculative abstractions or unrelated refactors.
- Prefer simple, explicit implementations over clever ones.

## References

RepoWise and Codemap are implementation references only:

```text
~/Dev/Projects/CodeIntel/reference/repowise
~/Dev/Projects/CodeIntel/reference/codemap
```

Use them for techniques, algorithms, and edge cases—not architecture. `ARCHITECTURE.md` always wins.

## Milestone checkpoint

At the end of Milestone 2, **stop and evaluate the `inspect` benchmark**. If it does not demonstrate meaningful token reduction, reassess before implementing the remaining tools.

## When requirements conflict

Use this precedence:

1. Current task
2. `ARCHITECTURE.md`
3. `docs/tool-contracts.md`
4. `PLAN.md`
5. Supporting documentation
6. Reference implementations
7. Implementation judgment

If authoritative documents genuinely conflict, stop and report the conflict rather than inventing a resolution.

## Git Flow

* `master` is the production branch.
* `develop` is the default working branch.
* All feature branches start from `develop`.

For each task/feature:
1. Create `feat/NNN-brief-feature-name` from `develop`, where `NNN` is the zero-padded task number from `PLAN.md`.
2. Implement and test the task on that branch.
3. When complete, stage the changes and **draft a commit message** beginning with the task number (for example, `003: implement Tree-sitter predicates`). **Ask for approval before committing.**
4. After commit approval, commit the changes. **Ask for approval before pushing.**
5. After push, prompt: **"Please create a PR `feat/NNN-...` → `develop` in GitHub, review it, and let me know when it's merged."**
6. After the merge is explicitly confirmed, run:

   ```bash
   git switch develop
   git pull origin develop
   ```

**Never commit, push, or switch branches without explicit approval at that step.**
