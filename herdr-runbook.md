# Herdr runbook

## Shared workspace

Use the absolute workspace folder containing this file as the single workspace. Mount it into every terminal with read/write access. Do not create separate copies.

## Agent terminal setup

Create six Herdr terminals. Set the tool on terminals 1, 2, 4, and 6 to Codex; set it on terminals 3 and 5 to Claude Code. Paste the corresponding role instruction as the system/instruction text. The coordinator receives only the user's brief and is the sole conversational endpoint.

## Execution order

1. Coordinator reads the brief and creates/validates all task packets.
2. Researcher completes `research-task.md`.
3. Persona strategist waits for research, then completes `persona-task.md`.
4. Copywriter waits for research and persona, then completes `copy-task.md`.
5. Channel strategist waits for copy, then completes `channel-task.md`.
6. Reviewer completes round 1 and writes actionable fixes.
7. Coordinator routes fixes back to the relevant agents; those agents revise their own files.
8. Reviewer completes round 2 and marks the review done.
9. Coordinator synthesizes the final campaign from files, not copied chat text.

## Terminal instruction suffix

Append this to every agent prompt: “Work only from the shared workspace files. Save your deliverable at the exact path in the task packet. After saving, create the `.done` marker requested by the task. Do not paste your output into another agent's prompt or wait for manual copying.”

## Evidence to capture for the demo

Show the six terminals, the shared folder, task markers appearing, round-one feedback, changed deliverables, round-two approval, and the final campaign. The assignment's requirement is met only if the terminals are separate and both Codex and Claude Code are visibly used.
