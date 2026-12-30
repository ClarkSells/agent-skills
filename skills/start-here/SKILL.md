---
name: start-here
description: Run first in any project connected to agent-skills. Reads the current project, matches it against this repo's skills, workflows and tools, and reports which apply and how.
---

# start-here

1. Read the project: README, AGENTS.md/CLAUDE.md, dependency files (requirements.txt, pyproject.toml, package.json), folder layout, and a sample of the main code.
2. Note what kind of build it is: scraper/pipeline, SQLite or DuckDB data store, map console, Excel model, desktop app, notebook, or something else. Note the data sources it touches.
3. List this repo's contents: skills/*/SKILL.md (read each description), workflows/*.md, tools.md.
4. Match. For each skill, workflow or tool, decide: applies now, applies later, or not relevant. Base it on what the project actually uses or needs, not on keywords alone.
5. Report back in a short list:
   - Project: one line on what it is and its stack.
   - Applies now: each item with the file path and one line on how to use it in this project.
   - Applies later: each item with the trigger that would make it useful.
   - Gaps: anything the project needs that this repo doesn't cover.
6. Don't install tools, change project files, or start building from this skill. It only reports.
7. If a skill in this repo conflicts with the project's own instructions, the project's instructions win; mention the conflict.
