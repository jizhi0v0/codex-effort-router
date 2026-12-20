# Implementation plan

December 17, 2026 · First draft · Automatic decisions are off

## Goals and trade-offs

Reduce how often users have to choose a reasoning effort level manually while preserving delivery quality and the ability to verify work independently, without increasing human rework. Compare end-to-end costs only when quality is comparable. Include background reviews, retries, and human intervention. Preserve the way people already use their client.

The first version would use one fixed Astra model. It would require no model training, routing across models, second model running continuously, or changes to global instructions or review policies. Test simple rules first. Add complexity only if past experience demonstrably improves the result.

## Decision process

1. Check the user’s explicit choice, project constraints, and available capabilities. Honor a requested level directly. If it’s unavailable, explain why and keep the existing setting.
2. Identify the first clear goal. Greetings, status questions, and a context-free “continue” should leave the setting alone. Keep it unchanged while the goal is unclear. A session can contain several independent tasks, and several phases can share one goal and one decision. When resuming a fork, check whether the goal still holds.
3. Make one recommendation using the request, project facts known at decision time, and the existing local policy. Record the recommendation, supporting evidence, unknowns, policy version, and any user override. Start with the current default when there’s no history.
4. Consider Low for routine work with clear contracts. Consider Medium or High for conflicting contracts, hard-to-reproduce failures, or complex design. Decide separately whether Persistent would help, for example when the user delegates a multi-stage plan with verifiable acceptance criteria. Duration, file count, or “take your time” alone is insufficient.
5. Keep the level stable within a task. Consider raising it only after a verified major omission or repeated failures with the same root cause. First distinguish environmental problems, missing permissions, and changed requirements from model limitations. Ask the user to resolve product trade-offs. Avoid continuous polling and automatic retries. If the highest applicable level still fails, report the blocker.
6. Update memory only after the task ends. A new goal may warrant a lower level. Never lower the level automatically during the same task. Manual changes always take precedence.

## Milestones

### P0 · Client integration and privacy

- [ ] Choose a concrete client integration point. Check the version, available levels, where manual choices are recorded, and how settings carry across turns.
- [ ] In isolation with synthetic messages, test whether the integration can read the goal, set the level, and confirm it took effect before sending the first request. Verify that a manual change wins on the next turn. Assess a custom App Server client and extension points in the existing desktop client separately.
- [ ] Test cache reuse across effort levels on the same model, context compaction boundaries, failure recovery, and the Persistent toggle independently. Historical examples offer clues but cannot establish compatibility.
- [ ] Define the local data directory, access boundaries, and cleanup procedure. Block sending raw sessions or derived content to external services by default.

**Acceptance criteria.** Produce a client capability matrix and a minimal reproducible experiment. If the integration can’t safely control the setting, keep recommendations advisory. Never rewrite user sessions or intercept private communications. Switching automatically within a turn is optional.

### P1 · Offline task extraction and baselines

- [ ] Start with synthetic cases covering multiple stages, goal changes, mixed levels, subtasks, forks, compaction, missing usage data, and failure recovery. Then sample local records on demand in read-only mode, skipping active sessions.
- [ ] Separate tasks using thread relationships, turns, goals, and user corrections. Account separately for the primary model, independent review, and environment costs. Keep unattributed costs separate. Retain source references and timestamps without copying long conversation excerpts.
- [ ] Store information available at decision time and later outcomes in separate tables. Deduplicate by request so that compacted summaries and inherited records don’t inflate counts. Spot-check timing and usage against source records.
- [ ] Establish four baselines — leave the default unchanged, always use Low, always use Medium, and use rules alone. Leave outcomes unknown for levels never tried in the historical record.

**Acceptance criteria.** All synthetic cases behave as expected. Rescanning never double-counts a request. Missing outcomes remain unknown. The first manual review covers at least two projects and includes successful delivery, rework, and external interruption.

### P2 Background Memory

- [ ] Process only new or changed records for completed tasks. Extract goals, effort choices, verification results, corrections, and causes of failure. Reuse existing test and review evidence first. Optional memory summaries can point to relevant tasks, but each finding still needs the underlying record.
- [ ] Group evidence by project, task type, and model version. Retain sample counts, sources, counterexamples, and limits on where each finding applies. Update incrementally and support rebuilding after a source is deleted.
- [ ] Let a single failure affect only its own task. Require several independent, verified failures of the same kind before reducing a level’s weight for future tasks. Define when to revisit that judgment and recalibrate after model or toolchain upgrades. Track options explicitly disabled by the user separately.
- [ ] Start with deterministic rules. Leave uncertain cases unclassified. Before using a model to organize memory, evaluate privacy, budget, and measurable benefits. Skip processing when nothing has changed and defer it when resources are scarce.

**Acceptance criteria.** Each recommendation can be traced to supporting evidence and counterexamples. Fall back to the default without reliable evidence. Verify deletion, rebuilding, isolation across versions, and skipping work when inputs are unchanged.

### P3 · Recommendations only

- [ ] Generate a local recommendation when a task starts. During a shadow trial, log the suggestion while users choose a level as usual. During execution, use only outcome signals already available.
- [ ] Replay tasks in chronological order. Compare rules alone with rules informed by memory. Report unnecessary escalations, missed escalations, and uncertain cases separately.
- [ ] Run small, isolated, repeatable controlled trials using the [evaluation method](EVALUATION.md). Keep the simple rules if memory adds no measurable benefit.

**Acceptance criteria.** No extra model calls occur on the live request path. User choices remain intact. Report quality, overhead, and gaps in the evidence. Require demonstrated benefits before automating decisions.

### P4 · Controlled automatic selection

- [ ] Require explicit opt-in. Limit trials to low-risk tasks and integrations verified in P0. Provide separate controls for initial selection and escalation after failure. Test initial selection first.
- [ ] Verify the effective setting after a change. On timeout, corrupt policy data, or a capability mismatch, keep the previous setting. Never resend the user’s request.
- [ ] Allow immediate shutdown and restoration of the previous choice. Stop the trial and review any unauthorized action, duplicate execution, serious missed issue, or decline in quality.

**Acceptance criteria.** Manual overrides, fallback, and shutdown pass isolated tests. Quality meets the thresholds agreed in advance by both parties.

## First deliverable

P0 and P1 can proceed independently. Start with a client capability matrix and a sample task-by-task review using synthetic tasks. Then decide on an implementation language, integration with the existing client, and whether a background model would help. This first step requires no changes to Codex or import of the full session history.
