# Developer best practices: utility-step-manager

Read [Catecash developer best practices](https://github.com/catecash/.github/blob/main/docs/DEVELOPER_BEST_PRACTICES.md) first. Ask the coding agent for the full task list, review and split vague tasks into atomic leaves, and execute the approved dependency tree. For any build or test, instruct the agent to start it without active monitoring. The developer will prompt a result check; that check reports only passed, failed, or still running and triggers no follow-up action.

## Project checks

Review the task graph examples and requirements in [README.md](README.md) and `docs/` against the changed behavior. Add executable checks when implementation is introduced.

## Review and release

Keep task identifiers, parent-child relationships, and execution order explicit. Review changes against the documented step-manager scope.

## Naming

Use the shared repository naming conventions for this developer utility. Keep task and step names consistent with the vocabulary in [README.md](README.md).

Use the shared [repository naming conventions](https://github.com/catecash/.github/blob/main/docs/REPOSITORY_NAMING.md). The shared naming document will be expanded as new conventions are defined. Read local `AGENTS.md` and `CONTRIBUTING.md` when present before editing.
