# Screen fields

Status: proposed screen contents for review. See the [requirements](../README.md) and [solution architecture](SOLUTION_ARCHITECTURE.md). A **task** is the saved goal and its tree. A child task is a subtask; both use the same task fields. The labels below describe product behavior, not final layout, routes, or database columns.

Every task view should show the task title, current status, and a path back to its parent and root. Task changes should show when they were saved and whether an action failed. A generated suggestion is not saved until the user accepts it.

## 1. Sign in

| Field or control | Purpose |
| --- | --- |
| Sign-in method and its required credentials | Start an account session. The exact method and fields depend on the authentication library chosen. |
| Sign-in error | Explain an invalid or expired sign-in attempt without exposing credentials. |
| Session state and sign out | Show which account is active and end its session. |

## 2. Tasks home

| Field or control | Purpose |
| --- | --- |
| Search and status filter | Find a saved root task by title or status. |
| Root task title and goal summary | Identify the outcome and open the task. |
| Progress | Show completed and total required descendants, plus unresolved branches. |
| Blocker and decision counts | Show where attention is needed before opening the task. |
| Next ready task and last visited branch | Resume execution or return to the point of authoring. |
| Created and last updated time | Distinguish current work from older tasks. |
| New task action | Open Task authoring with a new root task. |

## 3. Task authoring

| Field or control | Purpose |
| --- | --- |
| Root goal, title, and context | State the outcome, constraints, and background for decomposition. |
| Selected task path and tree | Choose the branch to edit while keeping ancestors and siblings visible. |
| Task title, description, outcome, and completion check | Define what a child task means and how to know it is done. |
| Parent, order, and child tasks | Add, move, reorder, or remove tasks at any depth. Removing a task with saved work needs review. |
| Prerequisite tasks and dependency type | Record required ordering, including dependencies across branches; flag cycles and uncertainty. |
| Decision question, options, owner, and affected tasks | Capture choices that can change the branch. |
| Fork condition and path rule | State when an alternative path applies and whether paths are exclusive or all required. |
| Error point, validation check, recovery action, and stop condition | Capture expected failure and what to do if it occurs. |
| Expansion state and gap list | Show which tasks still need subtask detail or missing information. |
| Generate subtasks action and proposal review | Request a proposal for the selected branch; inspect assumptions, decisions, errors, and dependencies before accepting selected changes. |
| Save state and validation errors | Show what was saved and why a proposed edit cannot be saved. |

## 4. Task workspace

| Field or control | Purpose |
| --- | --- |
| Root goal and task breadcrumb | Keep the current branch connected to the goal. |
| Expandable task tree and current selection | Navigate parents, children, and unfinished siblings. |
| Status and completion progress per task | See what is done, active, blocked, or not yet expanded. |
| Ready tasks and waiting reasons | Move to available work without searching the tree. |
| Last visited task | Return to the same branch after leaving. |
| Open detail, authoring, execution, or agent actions | Continue the same saved task in the appropriate view. |

## 5. Task detail

| Field or control | Purpose |
| --- | --- |
| Task title, path, description, outcome, and completion check | Explain the selected task and its place in the tree. |
| Status and status history | Record unexpanded, ready, in progress, blocked, done, or no longer applicable, with changes visible. |
| Prerequisites and dependent tasks | Explain why the task can or cannot start and what it unlocks. |
| Child task summary | Prevent a parent being marked done while required children remain unfinished. |
| Result or evidence note | Record what happened when executing the task. |
| Blocker, error, recovery, and stop reason | Make failed or paused work actionable. |
| Start, pause, resume, and complete actions | Record timestamps for elapsed and, when supported, active time. |
| Edit in authoring action | Change structure or deepen the task when needed. |

## 6. Execution view

| Field or control | Purpose |
| --- | --- |
| Root task selector and scope | Choose the full task or a branch to inspect. |
| Ready now list | Show executable tasks whose prerequisites are met. |
| Parallel groups | Show tasks that may run at the same time, with the basis for that conclusion. |
| Required sequence and prerequisite links | Show the order that dependency edges impose. |
| Waiting task and reason | Identify unfinished prerequisites, decisions, blockers, or unknown dependencies. |
| Conflict or cycle alert | Prevent an invalid dependency graph from being treated as executable. |
| Open task or assign to agent action | Move from a calculated item to work on the same saved task. |

## 7. Decisions, errors, and blockers

| Field or control | Purpose |
| --- | --- |
| Root task, affected task, and item type | Locate each decision, error, blocker, or stop condition. |
| Question or problem description | State what needs resolution. |
| Owner and status | Show who must act and whether it is open or resolved. |
| Decision options and selected answer | Capture the user's choice and its effect on conditional paths. |
| Failed check, observed error, and recovery action | Record what happened and how work can resume. |
| Unblock condition and affected tasks | Show what a resolution will enable. |
| Answer, resolve, reopen, and open task actions | Apply a resolution and recalculate ready work. |

## 8. Analytics dashboard

| Field or control | Purpose |
| --- | --- |
| Date range | Select the period used for each measure. |
| Completed root task count | Count distinct root tasks completed in the period. |
| Completed subtask count | Show completed child tasks separately from root tasks. |
| Deepest tree depth, task, and branch link | Show the deepest descendant level among tasks created in the period; root depth is zero. |
| Elapsed execution time | Show first recorded start to completion for tasks completed in the period. |
| Measured active time and data availability | Show summed work sessions or explicit entries only when recorded; otherwise show unavailable. |
| Drill-down task list | Inspect the tasks and timestamps behind a measure. |

## 9. Configuration

| Field or control | Purpose |
| --- | --- |
| OpenAI API key entry | Accept a key for the signed-in user without saving it in browser storage. |
| Configured state and last validation result | Show whether generation can be attempted, without showing the stored key. |
| Replace and remove key actions | Let the user rotate or revoke the app's access to their key. |
| Credential or usage error | Explain a missing, rejected, or unavailable API connection without revealing the key. |

The server stores each user's key encrypted separately from task content. The screen never displays the saved value. Account sign-in and the model API key are separate credentials.

## 10. Agent

| Field or control | Purpose |
| --- | --- |
| Root task and optional branch scope | Tell the agent which saved task it may work on. |
| Instruction input and conversation history | Ask the agent to perform task functions and keep the discussion attached to that task. |
| Available action summary | Show the task functions the agent can invoke, such as create, expand, inspect, update status, answer a decision, resolve a blocker, or retrieve analytics. |
| Proposed actions and affected task links | Show intended changes and their targets before review when required. |
| Approve, revise, or reject controls | Let the user decide on generated structure, destructive edits, and unresolved decisions. |
| Agent question and answer | Pause at a choice that requires user judgment and record the answer. |
| Action status, result, error, and timestamps | Show what ran, what was saved, what failed, and when. |
| Stop current run | Halt further actions while retaining completed actions and their history. |

The agent uses the same server-side task functions, access checks, and validations as the other screens and the CLI or MCP interface. It can request generation through the server without seeing the configured API key. It may guide the user to Sign in or Configuration, but cannot read the stored key or complete account sign-in for the user. Its history links each change to the affected task so the user can inspect or continue the work directly.
