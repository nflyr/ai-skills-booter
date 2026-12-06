Implementation requires agents to be aware of:

- Established architecture patterns in `architecture.md`.
- Specific project-related decisions live in `docs/adr/`.
- The requested Feature and its Specification context.

If the user invokes the skill in this mode without any other text (e.g. `/drive implement`), find the first Feature in the `scheduled` array of the planner and start its implementation. If no Feature is in this state, warn the user and terminate.

The agent may ask the user about specific details that are missing or ambiguous in the user prompt. The agent develops the proposed implementation of the Feature, reports the results to the user, and asks the user to approve it. The user may request modifications that require corrections to the implementation, provided that they remain within the scope of the Feature. Repeat this cycle until the user accepts the implementation or asks for a rollback.

Implementation ends with success or failure. The agent creates a handover document for the Feature, using `write-handover.md`.

If the user asks for a commit, use the commit message `"{feature-index}/{feature-title}"`.

Do not continue with another Feature or change mode in the same session.
