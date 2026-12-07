# Solution architecture

Status: initial architecture decision. See the [requirements](../README.md) for the problem and required behavior.

**Product language:** A task is the single saved item that contains a goal, its step tree, decisions, dependencies, and progress. Steps and substeps are parts of a task.

## Decision

Build `utility-step-manager` as a single TypeScript application using React and Next.js on Node.js. Use Next.js client components for the interactive step tree and server-side code for authenticated data access, task mutations, and future generation requests. Do not add a Django or Python service to this project.

This choice keeps one application language and one application runtime while retaining a responsive interface and server-side ownership of saved tasks. React and Node are parts of the same Next.js application, not two separately deployed application services.

## Main parts

```mermaid
flowchart LR
    User[User browser] --> UI[React task interface]
    UI --> Server[Next.js server]
    Agent[Codex agent] --> Adapter[CLI or MCP interface]
    Adapter --> Server
    Server --> Auth[Authentication and authorization]
    Server --> Task[Task and dependency logic]
    Auth --> DB[(Persistent database)]
    Task --> DB
    Server --> AI[OpenAI API for requested generation]
```

- **Task interface:** Show the goal tree, current branch, unresolved questions, progress, dependency order, and steps ready now. Interaction may be client-side, but saved state comes from the server.
- **Agent interface:** Expose authorized task reads and progress updates through a CLI or MCP interface. It uses the same saved tasks, domain rules, and authorization checks as the browser interface. The protocol and command or tool shape remain open design choices.
- **Task domain logic:** Keep tree operations, parent completion, dependency validation, ready-step calculation, and parallel-step calculation in plain TypeScript modules. A tree records decomposition; dependency edges can connect steps across branches. Reject dependency cycles and show uncertain dependencies for review.
- **Server boundary:** Authenticate each request and check ownership or granted access to the task before reading or changing it. Do not trust a step ID supplied by the browser as proof of access.
- **Generation boundary:** The server uses the requesting user's configured OpenAI API key to propose steps or substeps for the selected task branch. The browser and agent interface receive the proposal, never the key. The user reviews the proposed structure before it is saved.

## Proposed screens

These are the user-facing places needed to cover the current requirements. They are a screen map, not a final layout or route specification. The proposed inputs, displayed fields, and actions are in [screen fields](SCREEN_FIELDS.md). Task authoring is where the task is created and its structure revised; the task workspace is where the user navigates and completes that same task. Task detail and decision views could open within the workspace rather than navigate to separate pages.

| Screen | What the user can do | Requirements |
| --- | --- | --- |
| Sign in | Enter or restore an account session before opening private tasks. | R4, R13 |
| Tasks home | See saved goals, progress, blockers, and the last visited branch; resume a task or open task authoring to start one. | R1, R3, R4, R5 |
| Task authoring | State or revise the goal and context; add, expand, reorder, and review steps and substeps; request generated steps or deeper substeps for a selected branch; define dependencies, decisions, and conditional branches; see gaps before saving. Reopen authoring when new facts change the task. | R1, R2, R6, R7, R9, R10, R12, R15 |
| Task workspace | Navigate the full tree with a visible path to the current step, see unfinished siblings, track progress, and return to the next branch after finishing one. Open authoring to revise the task structure. | R2, R3, R5, R8, R12 |
| Task detail | Inspect the selected task or subtask's outcome, completion check, prerequisites, results, and blockers. Mark it done or blocked, or open authoring for deeper decomposition. | R2, R5, R6, R7, R11, R12 |
| Execution view | See steps ready now, required sequence, parallel groups, and the reasons steps are waiting. Recalculate when progress or dependencies change. | R7, R8 |
| Decisions, errors, and blockers | Answer pending questions, choose conditional paths, inspect failed checks and errors, record recovery or stopping actions, and see which tasks each answer or fix unblocks. | R9, R10, R11 |
| Analytics dashboard | See completed task counts, the deepest task tree, and execution times for a selected period; open the tasks behind each measure. | R4, R5, R14 |
| Configuration | Add, replace, or remove the user's OpenAI API key; see whether generation is configured and any credential error without displaying the saved key. | R15 |
| Agent | Instruct an authorized agent to create, inspect, expand, or update tasks through the same validated functions as the other screens; review proposed changes, answer questions, and inspect action history. | R13, R15, R16 |

The agent CLI or MCP interface operates on the same tasks but is not a browser screen. The Agent screen is the user's in-app conversation and activity view for invoking these same task functions. Both interfaces must call the same server-side authorization and validation rules rather than create a second source of truth.

### Generated task structure

Generation is an explicit action in task authoring. The server sends the selected task context and relevant ancestor steps to the OpenAI API using that user's configured key, then returns a proposed structure for review. A proposal must identify assumptions, unanswered decisions, possible errors, and uncertain dependencies where applicable. Saving it is a separate action so generated steps do not silently alter the task. Missing, invalid, or rejected credentials leave the existing task unchanged and produce a clear error.

### Analytics measures

- **Completed tasks:** Count distinct top-level tasks marked done in the selected period. Show completed subtasks separately so a deeply decomposed task does not inflate the headline count.
- **Deepest tree:** Show the greatest descendant depth among tasks created in the selected period, counting the top-level task as depth zero, and link to the task and deepest branch.
- **Execution time:** For tasks completed in the selected period, show elapsed time from the first recorded start to completion. Show active work time only when start, pause, and resume events or explicit time entries support it. Label missing timing data as unavailable. Keep the underlying timestamps so the metric can be checked.

## Authentication

Use a maintained authentication library compatible with Next.js. It must support account sign-in, sign-out, secure server-managed sessions, and authorization checks on every task read and mutation. Store session state in the database when the selected library supports it. Keep session cookies HTTP-only, secure in production, and scoped appropriately. The exact library and sign-in methods are open design choices; do not implement password storage or session cryptography from scratch.

The first authorization rule is simple: a user can access only their own tasks. Sharing and collaboration, if needed later, require an explicit access model rather than relying on obscured URLs.

## Persistence

Store tasks and progress on the server so they survive browser restarts and devices. Start with SQLite for the first single-instance version, using a persistent data volume. Define a migration path to PostgreSQL if hosted usage or concurrent writes outgrow that setup. The database is the source of truth; browser storage may remember view preferences, but must not be the only copy of a task.

The data model should cover at least a task and owner, steps with parent relationships and stable IDs, dependency edges, decisions and branches, step status, and enough change history to preserve completed work when a task is revised. Record completion and timing events needed for the analytics measures. Store each user's configured API credential separately from task content, protected with encryption at rest and accessible only to server-side generation code for that user. Choose the exact schema and TypeScript database tooling in the design pass.

## Deployment and secrets

Package the Next.js application as a container. Mount database storage as a persistent volume. Keep server-held secrets, including the credential-encryption key, session secrets, and database credentials, outside the image and build context, mounted as read-only secret files at runtime. User-supplied OpenAI API keys must be encrypted before database persistence, never returned to the browser after submission, and excluded from logs, task exports, and agent responses. Use environment variables only for nonsecret settings. No Python runtime or host-installed application service is required.

## Open design decisions

- Authentication library and supported sign-in methods.
- Database schema, migrations, and TypeScript database access library.
- Generation prompts, model selection, usage limits, and how proposed steps and dependencies are reviewed.
- Whether the first agent interface is a CLI or MCP server, and how agents authenticate.
- Whether long-running generation needs a separate Node worker later. It is not part of the first architecture.
- Acceptance tests for saving, resuming, completion, dependency order, and authorization.

## References

- [Next.js App Router](https://nextjs.org/docs/app)
- [Next.js authentication guidance](https://nextjs.org/docs/app/guides/authentication)
- [Next.js backend guidance](https://nextjs.org/docs/app/guides/backend-for-frontend)
