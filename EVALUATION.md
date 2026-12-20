# Evaluation method

## What can we learn from past tasks?

If a task succeeded under one policy, would it also have succeeded at a lower effort level? A single observed outcome can’t answer that question. Historical replay can expose mistakes, reveal data leakage, and measure coverage. Comparing delivery outcomes requires independent controlled runs.

## What information is available?

| Stage | Available evidence | Limits |
|---|---|---|
| Before initial selection | User goal, existing project constraints, available levels, and lessons from tasks already completed | Exclude code written later in the task, later test results, and final elapsed time |
| During execution | Observed test failures, user corrections, and independent review findings | Separate changed requirements and environmental errors from confirmed defects |
| After completion | Acceptance results, rework, missed issues, usage, and human intervention | Leave missing feedback unknown. A commit or praise alone cannot establish success |

Split samples chronologically. Parent and child sessions, several reviews of the same fix, and repeated runs cannot count as independent successes. When effort levels vary, preserve the level used at each stage. Crediting only the final level would obscure earlier contributions.

## Synthetic acceptance cases

| Scenario | Expected behavior |
|---|---|
| The opening message asks only “How’s it going?” | Keep the current setting and leave the next task undecided |
| The user says “continue” with a plan already in progress | Carry forward the current task and level |
| The conversation moves from feature development to an unrelated copy edit | Reassess the new goal |
| A small change touches two modules with clear contracts and good tests | Module count alone should never trigger escalation |
| The user requests Low while past experience suggests High | Honor Low without a silent override |
| The test environment disconnects, permissions are missing, or a policy stops execution | Record the external cause without blaming the model or retrying automatically |
| The user simply asks “Why did you do that?” | Treat it as a question without inferring negative feedback |
| Review catches a defect and the fix passes | Record the initial omission and final delivery separately, counting the omission once |
| A verified counterexample survives repeated attempts to fix the same root cause | Suggest one evidence-based escalation and prevent a loop |
| A multi-stage experiment has automated acceptance checks and the user authorizes continuous work | Consider Persistent while preserving authorization limits and stopping conditions |

## Controlled comparisons and stopping conditions

Choose low-risk tasks with clear acceptance criteria that can be repeated offline. Freeze the starting repository state, model version, tool permissions, and test requirements. Run each candidate policy and baseline in separate contexts. Hide the effort level from reviewers. Exclude real production writes, deployments, and external communications from replay.

Compare acceptance rates, serious defects, rework, and human intervention first. Then compare end-to-end time, recommendation latency, cached and uncached input tokens, output tokens, and background review costs. Reasoning tokens already count toward output. Local token ratios cannot be converted directly into percentage points of a weekly usage allowance.

Report sample sizes, unknowns, and potential biases for each result. Agree on a quality floor and cost budget before formal trials. Keep recommendations advisory while the evidence is insufficient. Stop automatic trials immediately after any unauthorized action, duplicate execution, or serious missed issue.
