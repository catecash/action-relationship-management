# Solution architecture

Status: initial architecture decision. See the [requirements](../README.md) for the problem and required behavior.

**Product language:** ARM means Action Relationship Management. An action is the saved goal and its tree of child actions, or subactions. Decisions, dependencies, and progress belong to that same action tree.

## Decision

Build `action-relationship-management` as a single TypeScript application using React and Next.js on Node.js. Use Next.js client components for the interactive action tree and server-side code for authenticated data access, action mutations, and future generation requests. Do not add a Django or Python service to this project.

This choice keeps one application language and one application runtime while retaining a responsive interface and server-side ownership of saved actions. React and Node are parts of the same Next.js application, not two separately deployed application services.

## Main parts

```mermaid
flowchart LR
    User[User browser] --> UI[React action interface]
    UI --> Server[Next.js server]
    Agent[Codex agent] --> Adapter[CLI or MCP interface]
    Adapter --> Server
    Server --> Auth[Authentication and authorization]
    Server --> Action[Action and dependency logic]
    Auth --> DB[(Persistent database)]
    Action --> DB
    Server --> AI[OpenAI API for requested generation]
```

- **Action interface:** Show the goal tree, current branch, unresolved questions, progress, dependency order, and actions ready now. Interaction may be client-side, but saved state comes from the server.
- **Agent interface:** Expose authorized action reads and progress updates through a CLI or MCP interface. It uses the same saved actions, domain rules, and authorization checks as the browser interface. The protocol and command or tool shape remain open design choices.
- **Action domain logic:** Keep tree operations, parent completion, dependency validation, ready-action calculation, and parallel-action calculation in plain TypeScript modules. A tree records decomposition; dependency edges can connect actions across branches. Reject dependency cycles and show uncertain dependencies for review.
- **Server boundary:** Authenticate each request and check ownership or granted access to the action before reading or changing it. Do not trust an action ID supplied by the browser as proof of access.
- **Generation boundary:** The server uses the requesting user's configured OpenAI API key to propose actions or subactions for the selected action branch. The browser and agent interface receive the proposal, never the key. The user reviews the proposed structure before it is saved.

## Proposed screens

These are the user-facing places needed to cover the current requirements. They are a screen map, not a final layout or route specification. The proposed inputs, displayed fields, and actions are in [screen fields](SCREEN_FIELDS.md). Action authoring is where the action is created and its structure revised; the action workspace is where the user navigates and completes that same action. Action detail and decision views could open within the workspace rather than navigate to separate pages.

| Screen | What the user can do | Requirements |
| --- | --- | --- |
| Sign in | Enter or restore an account session before opening private actions. | R4, R13 |
| Actions home | See saved goals, progress, blockers, and the last visited branch; resume an action or open action authoring to start one. | R1, R3, R4, R5 |
| Action authoring | State or revise the goal and context; add, expand, reorder, and review actions and subactions; request generated actions or deeper subactions for a selected branch; define dependencies, decisions, and conditional branches; see gaps before saving. Reopen authoring when new facts change the action. | R1, R2, R6, R7, R9, R10, R12, R15 |
| Action workspace | Navigate the full tree with a visible path to the current action, see unfinished siblings, track progress, and return to the next branch after finishing one. Open authoring to revise the action structure. | R2, R3, R5, R8, R12 |
| Action detail | Inspect the selected action or subaction's outcome, completion check, prerequisites, results, and blockers. Mark it done or blocked, or open authoring for deeper decomposition. | R2, R5, R6, R7, R11, R12 |
| Execution view | See actions ready now, required sequence, parallel groups, and the reasons actions are waiting. Recalculate when progress or dependencies change. | R7, R8 |
| Decisions, errors, and blockers | Answer pending questions, choose conditional paths, inspect failed checks and errors, record recovery or stopping actions, and see which actions each answer or fix unblocks. | R9, R10, R11 |
| Analytics dashboard | See completed action counts, the deepest action tree, and execution times for a selected period; open the actions behind each measure. | R4, R5, R14 |
| Configuration | Add, replace, or remove the user's OpenAI API key; see whether generation is configured and any credential error without displaying the saved key. | R15 |
| Agent | Instruct an authorized agent to create, inspect, expand, or update actions through the same validated functions as the other screens; review proposed changes, answer questions, and inspect action history. | R13, R15, R16 |

The agent CLI or MCP interface operates on the same actions but is not a browser screen. The Agent screen is the user's in-app conversation and activity view for invoking these same action functions. Both interfaces must call the same server-side authorization and validation rules rather than create a second source of truth.

### Generated action structure

Generation is explicitly requested in Action authoring. The server sends the selected action context and relevant ancestor actions to the OpenAI API using that user's configured key, then returns a proposed structure for review. A proposal must identify assumptions, unanswered decisions, possible errors, and uncertain dependencies where applicable. Saving the proposal is a separate operation so generated actions do not silently alter the tree. Missing, invalid, or rejected credentials leave the existing action unchanged and produce a clear error.

### Analytics measures

- **Completed actions:** Count distinct top-level actions marked done in the selected period. Show completed subactions separately so a deeply decomposed action does not inflate the headline count.
- **Deepest tree:** Show the greatest descendant depth among actions created in the selected period, counting the top-level action as depth zero, and link to the action and deepest branch.
- **Execution time:** For actions completed in the selected period, show elapsed time from the first recorded start to completion. Show active work time only when start, pause, and resume events or explicit time entries support it. Label missing timing data as unavailable. Keep the underlying timestamps so the metric can be checked.

## Authentication

Use a maintained authentication library compatible with Next.js. It must support account sign-in, sign-out, secure server-managed sessions, and authorization checks on every action read and mutation. Store session state in the database when the selected library supports it. Keep session cookies HTTP-only, secure in production, and scoped appropriately. The exact library and sign-in methods are open design choices; do not implement password storage or session cryptography from scratch.

The first authorization rule is simple: a user can access only their own actions. Sharing and collaboration, if needed later, require an explicit access model rather than relying on obscured URLs.

## Persistence

Store actions and progress on the server so they survive browser restarts and devices. Start with SQLite for the first single-instance version, using a persistent data volume. Define a migration path to PostgreSQL if hosted usage or concurrent writes outgrow that setup. The database is the source of truth; browser storage may remember view preferences, but must not be the only copy of an action.

The data model should cover at least an action and owner, actions with parent relationships and stable IDs, dependency edges, decisions and branches, action status, and enough change history to preserve completed work when an action is revised. Record completion and timing events needed for the analytics measures. Store each user's configured API credential separately from action content, protected with encryption at rest and accessible only to server-side generation code for that user. Choose the exact schema and TypeScript database tooling in the design pass.

## Deployment and secrets

Package the Next.js application as a container. Mount database storage as a persistent volume. Keep server-held secrets, including the credential-encryption key, session secrets, and database credentials, outside the image and build context, mounted as read-only secret files at runtime. User-supplied OpenAI API keys must be encrypted before database persistence, never returned to the browser after submission, and excluded from logs, action exports, and agent responses. Use environment variables only for nonsecret settings. No Python runtime or host-installed application service is required.

## Open design decisions

- Authentication library and supported sign-in methods.
- Database schema, migrations, and TypeScript database access library.
- Generation prompts, model selection, usage limits, and how proposed actions and dependencies are reviewed.
- Whether the first agent interface is a CLI or MCP server, and how agents authenticate.
- Whether long-running generation needs a separate Node worker later. It is not part of the first architecture.
- Acceptance tests for saving, resuming, completion, dependency order, and authorization.

## References

- [Next.js App Router](https://nextjs.org/docs/app)
- [Next.js authentication guidance](https://nextjs.org/docs/app/guides/authentication)
- [Next.js backend guidance](https://nextjs.org/docs/app/guides/backend-for-frontend)
