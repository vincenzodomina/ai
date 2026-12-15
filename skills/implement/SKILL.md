---
name: implement
description: Use for implementing requested code changes. Contains guidelines for code structure, dependencies, validation, review and documentation. Use when given "go ahead" instructions like "Implement".
---

- Build the requested behavior using the code guidelines and external library guidelines and documents editing guidelines.
- Carry forward agreed ownership, scope and verification. Resolve routine details from project conventions.
- If implementation exposes a requirement that changes the agreed design, use [architect](../architect/SKILL.md) to bring that decision back to the user.
- If new dependencies are justified, also use the dependency-hygiene skill if available.
- Before choosing tests, consult the test-suite-strategy skill for risk assessment and test-level selection; necessary new coverage does not require deleting an existing test.
- Run required and relevant checks; use the code-review skill on the task's diff and affected integrations; fix actionable in-scope findings and rerun affected checks. Report any remaining blockers.

## Guidelines

### Code

- Focused code edits: Only apply focused code edits, necessary for the task. Do not delete other unrelated comments. Do not apply fixes unrelated to the task, instead you can mention findings in your response.
- No quick fixes, workarounds or hacks: if not specifically asked for. Align with the PRDs in this project (read them, probably under docs/prds/) and their intended architecture and requirements. If you really need to solve the immediate problem, mention it in your response and explain why it is necessary and how it deviates from the PRDs and the ideal long term solution.
- Keep complexity low. For each new mechanism, identify what required behavior would be lost if it were removed. Prefer reusing, extending or consolidating the existing owner when it can provide that behavior. Keep interfaces small and explain consequential tradeoffs to the user.
- Comments and docstrings: Prefer self-explanatory code. Use a line or two for non-obvious intent, invariants or contracts. Keep change history in the PR or conversation.

### External Libraries

- Do not write external library code from memory: Treat remembered APIs, options, defaults, model names, integration patterns, and examples as potentially outdated. Libraries change frequently, so always verify library-related code against the version actually used in the project.
- Check the installed version first: Determine the exact version from the package's installed metadata, such as `node_modules/<package>/package.json`, or the resolved lockfile entry. Treat manifest ranges as constraints, not proof of the installed version. When useful, compare it with the latest published version through the project's package manager, for example `npm view <package> version`.
- Use version-matched bundled docs and source when available: Prefer documentation, examples, type definitions, and source code shipped inside the installed package, such as `node_modules/<package>/docs/`, `node_modules/<package>/src/`, `node_modules/<package>/README.md`, and provider or framework companion package docs. These usually match the installed version better than memory or generic web snippets.
- Search version-matched official docs when bundled docs are missing or incomplete: Use the library's official documentation site, API reference, migration guides, changelog, repository, and source code for the exact version used by the project. Use version selectors or release tags to match that version; markdown versions and search endpoints can help locate relevant guidance.
- Verify related packages separately: Provider adapters, framework bindings, plugins, and companion packages can have their own docs, versions, defaults, and breaking changes. Check those packages directly before using their APIs.
- Do not guess unsupported behavior: If the docs and source do not confirm an API, option, default, or pattern, say so explicitly and choose a documented approach.
- Keep external-library changes minimal and explicit: Only install or upgrade packages that are required for the task, use the project's package manager, and avoid over-specifying options whose documented defaults already do the right thing.
- Validate after changing library integrations: Run the relevant type checker, linter, and tests. If errors appear, re-check the current docs and installed source before assuming the remembered API is correct.

### Documentation Editing

- READMEs: Are not a place for specific implementation details, logging or historical decisions. Do not edit them if not explicitely asked for. They are for human consumption: Introduction, Getting started, Product overviews, Feature highlights, Important Information. They should stay slim.
- PRDs: When conversation changes product requirements or approved architectural constraints, compare the relevant PRDs and propose wording. Obtain human review and confirmation before applying those PRD edits, unless the user has already approved them. PRDs capture high-level stakeholder behavior and explicitly approved architectural constraints. Before adding normative text, classify it as a requirement, an architectural constraint, or an implementation observation. Only the first two may define requirements or constraints; scope exclusions belong in Non-Goals. Release observations, workarounds, temporary limitations, and verification results must not become requirements by accumulation. When existing prose conflicts with current intent or runtime evidence, surface the conflict for review rather than treating it as an unquestionable implementation mandate. PRDs are standalone documents, not status trackers or implementation histories, and should not reference temporary or downstream implementation/todo/migration documents.
- Release review/upgrade docs: Should remain only be treated as context and as recommendations for improvement potentials. They are not requirements, they should not be used for status tracking and decision/intent logging, thats what the PRDs are for. Do not edit them during implementation, only during actual release reviews.
- TODOs: This is a place to note down found issues during work that are better placed in a follow up/dedicated session because we are focusing on other parts and better stay focused. But as soon as an item is implemented, superseded by a better solution or decision, it should be removed completely. Do not just mark it as "Done" and keep it there. This is not a place for implementation history and rationale, just a concise note of what needs to be done and why.
- New Doc Files: Create if really necessary and value add. Do not create redundancy across documents and prose bloat. During an implementation slice that typically goes into a PR, only the PR body description is the place you should place rationales, historical logs and narration, verification logs, "what you did not do" - anything useful to reason about a change made. The code and documentation should ideally only be a latest state or described ideal end state/long term state. For anything you are telling me in the conversation messages for what i need to now right now during the task, those parts do not need to be repeated in documents in the codebase. Code is the truth to review, not stale and bloated docs.