# utility-step-manager

Developer utility for turning a task into a reviewable tree of execution steps. This repository currently records requirements only. The utility's design and implementation will be decided in a later pass.

## Goal

Given a task and its context, expand it into steps, substeps, and deeper substeps until every leaf is specific enough to execute or is explicitly marked as needing a decision, missing information, or an external condition. Preserve the reasoning needed to see what must happen, in what order, and where progress may stop or change direction.

## Requirements

- Represent the original task as the root of a tree. Each non-leaf step may contain ordered substeps at any depth. Give every step a stable identifier, a clear outcome, and a completion check.
- Continue decomposing work until the plan covers the known work and its leaves are actionable. Do not claim completeness when requirements, evidence, or choices are still missing; show those gaps in the tree.
- Identify decisions that require the user or another named owner. Record the question, available options when known, the effect of each choice, and which work is blocked until the decision is made.
- Identify likely failure points, prerequisites, and checks. For each meaningful failure, describe the recovery, retry, alternative branch, or stopping condition.
- Represent conditional forks explicitly, including the condition that selects each path. Distinguish mutually exclusive branches from work that may all be required.
- Record dependencies between steps. Mark work that can run in parallel and work that must wait for earlier steps or a decision. The displayed order must not imply a dependency where none exists.
- Make blockers and stoppages visible, including missing access, unavailable inputs, failed checks, and actions that require approval. A blocked step must state what would unblock it.
- Keep the plan revisable as decisions and results arrive. Changes should preserve enough context to tell which steps are completed, pending, blocked, or no longer applicable.
- Produce a plan a developer can inspect before execution, with traceability from each leaf back to the task and with unresolved questions easy to find.

## Scope of this pass

This README is a requirements draft. Interfaces, data format, generation method, integrations, execution behavior, and acceptance tests remain to be designed. No task execution engine is specified here.
