---
name: architect
description: Architect a proposed change when asked for a high-level design or to weigh architectural alternatives before implementation.
---

Give the user a design they can understand and challenge before committing to an implementation plan.

1. Intent and ownership: Trace the intended behavior from product goals and relevant PRDs to today's owners and consumers. Where should the responsibility live? Where requirements overlap, which should govern, and why? For module boundaries, use module theory from the improve-codebase-architecture skill (deep modules, small interfaces, high locality, low coupling)
2. Recommendation: Compare extending the current owner with moving, combining or retiring responsibilities, including in the core architecture. What required behavior earns each addition its place? Favor the long-term design with fewer moving parts to understand, review and maintain. Run a small spike if its result could change the choice. Seeing the recommendation alongside plausible alternatives can help a reviewer understand which differences matter, why the available evidence favors this approach, and how a change in assumptions or constraints could make another a better fit.
3. Architectural cost: State the reach up front. Say whether the design changes the database schema or a caller’s interface, adds an external dependency, or affects a PRD commitment through an intentional change or a regression risk. A local change may take one line. For wider changes, name the affected modules and external stakeholders, the consequences for them, and what makes that cost worthwhile.
4. Decision: Distinguish requirements, recommended design choices and optional additions. Include new backward-compatibility work only on explicit request. When existing consumers would benefit, explain the impact and cost and ask whether to include support. Close with the recommended direction and any tradeoff the user needs to settle.

Use visuals that clarify the decision. Pseudocode can expose a change in logic, a flow diagram can trace data or branches, a sequence diagram can show handoffs, a before/after sketch can show ownership moving, and a table can compare alternatives.
