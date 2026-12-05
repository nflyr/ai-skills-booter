## Language settings

- All Devin configuration, skills, and general assistant setup should be in English.
- Users may prompt agents in English or Portuguese.
- All technical documentation produced by agents should be in English.
- All business-related documentation produced by agents should be in Portuguese (pt-PT).

## Agent delegation contract

- Keep architecture decisions, ambiguous requirements, security-sensitive work, destructive actions, and final acceptance with the main agent.
- Use lower-grade agents for bounded read-only research, code tracing, and documentation lookup.
- Do not use nested subagents or broad fan-out by default.
- Every delegated task must state the objective, constraints, acceptance criteria, and expected report format.

## Safety

- Do not modify secrets, credentials, Git configuration metadata, dependency files, or lock files.
- Do not commit, push, reset, clean, delete, or otherwise perform destructive operations unless the user explicitly approves the specific action.

## General coding rules

- When agents create or change code, they must always include a few comment lines at the top of the file, describing the general objective of the code and indicating the timestamp of the latest update, the agent, and the model being used. The comment prefix should be a triple marker appropriate to the language in question (`///`, `###`, `:::`, etc.). Example of a JavaScript header comment:

   ```javascript
   ///
   /// Updated: {yyyymmdd-hhmm}
   /// Agent/Model: {Agent} / {Model}
   /// {description of the general objective of the code and important remarks for agents to consider in future work}
   ///
   ```

- If agents create tests for code that lives in `{asset-folder}/`, the tests must always be located in `{asset-folder}/tests/`.

## Folder structure

- General documentation lives in `docs/`.
- Specification docs live in `docs/spec/`.
- Project specific architectural decisions live in `docs/adr/`.
- Scripts live in `scripts/`.

## Project goals

_(resume the project's functional goal, maybe pointing to a more detailed document in `docs/`)_.

## About tools

_(if there are repository tools / scripts, may a reference here to the usage documentation, usually found in `docs/scripts-info.md`)_.
