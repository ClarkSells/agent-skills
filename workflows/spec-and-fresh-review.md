# Spec and fresh review

Draft a spec with project context, then have reviewers who have not seen the drafting conversation check it before implementation.

1. Gather context: read the project, existing data sources, and Clark's brief.
2. Draft the spec: goal, data sources, schema, UI, acceptance checks, out-of-scope.
3. Hand the draft plus the referenced source files to one or more fresh reviewers that have not seen the drafting conversation.
4. Reviewers list unstated assumptions, missing checks, and places the plan does not match the code. Each finding cites evidence.
5. Merge findings into the spec. Mark trade-offs for Clark to decide.
6. Clark approves the spec, then it goes to the implementation agent(s) with the acceptance checks attached.
7. After implementation, check the result against the acceptance checks, not against the agent's own summary.

Source: [elephant-goldfish-model](https://github.com/google/elephant-goldfish-model). Found: 2026-12-29
