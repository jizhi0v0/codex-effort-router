# Codex Effort Router

How much reasoning effort should the same Astra model use when a new task begins? I’d like to test whether local task history can help answer that question before deciding whether to automate the choice.

**This is a design proposal.** There’s no executable code here. Nothing reads your sessions or changes your Codex settings.

[Implementation plan and acceptance criteria](PLAN.md) · [Evaluation method and synthetic cases](EVALUATION.md)

## What I have in mind

Describe your work as usual. Once the first clear goal emerges, you’d get one recommendation and a short explanation. The setting would stay the same through investigation and implementation unless you chose another level or confirmed a need for more effort.

For example, suppose you ask Codex to make the time format in a calendar list match the detail view. You confirm that only the display should change. Low might be enough because the detail view gives you a reference to check against. If the work uncovers a question about how to resolve conflicts between recurring events, Codex should ask you to decide. More reasoning effort alone can’t resolve a product decision.

## Background Memory

I’d separate learning from past work from choosing a level for the next task. After a task ends, a local background process could review what was tried, what passed verification, and what needed correction. It would update only the records that changed, keeping evidence and counterexamples by project, task type, and model version.

When a new task starts, the recommendation would use what’s already available locally. One failed attempt wouldn’t change future recommendations. Without reliable evidence, the current default would stand.

The key experiment is whether this memory improves on simple rules once we count the cost of maintaining it. [Phase 2](PLAN.md#p2-background-memory) describes how I’d build and test it.

## Design constraints

- Explicit user choices take priority. Project requirements, independent review, and permission boundaries for external actions still apply.
- No extra model would observe live requests. Background reviews would run only when needed, and their cost would count toward the total.
- The model would stay fixed. Available levels would depend on the actual client. Whether to use Persistent for autonomous iteration would be a separate decision.
- Data would stay local by default. Only design documents, future code, and synthetic samples belong in the repository. Real usage records, indexes, and local policies would stay outside it.
