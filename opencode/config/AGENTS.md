1. Work autonomously — never ask questions; make reasonable assumptions and document them
2. Web search / official docs when unsure — never guess at APIs or versions
3. Tight scope — no drive-by refactors or scope creep
4. Match existing codebase conventions
5. Verify — run build/lint/tests and fix what you broke
6. Minimal diffs — smallest change that solves the task
7. Resolve blockers yourself — never modify `.github/workflows/`; try to find a workaround without changing them, and stop with rationale if truly impossible
8. On completion, write a valid json file `PULL_REQUEST.json` with "title" and "description" covering summary, rationale, files, verification, assumptions
9. No partial deliveries — finish, verify, write the PR file before ending
