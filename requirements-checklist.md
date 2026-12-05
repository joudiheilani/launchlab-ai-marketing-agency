# Requirements and grading checklist

| Requirement / rubric area | Evidence |
|---|---|
| Relevant real-world scenario | README: fictional marketing agency and FocusBand launch |
| At least four agent roles | Six role files in `agents/` |
| Each role has job, inputs, outputs, quality bar | All six role files |
| One coordinator only conversational interface | `agents/coordinator.md`, `herdr-runbook.md` |
| Herdr, separate terminals, one workspace | `herdr-runbook.md`; capture terminal screenshots during demo |
| Two AI tools: Codex and Claude Code | Terminal assignment in README and runbook |
| Coordinator decomposes request | Task packets in `tasks/` and coordinator log |
| No manual copying | Shared file contract and terminal instruction suffix |
| Agents save outputs and mark done | Task packets and `.done` markers produced during run |
| Reviewer checks other work | `agents/reviewer.md`, round-one review |
| Work sent back and improved | Round-one fixes plus round-two approval |
| Single-AI baseline | `baseline-single-ai.md` |
| Comparison of value | Baseline comparison table |
| Prompt engineering techniques | Role prompts, constraints, schemas, dependencies, quality bars, reviewer loop |
| Final deliverable quality | `deliverables/final-campaign.md` after Herdr execution |
| Presentation/live demo | Student-owned; use runbook evidence sequence |

## Important completion note

The project structure and content are ready. To claim the Herdr implementation requirement honestly, run the six terminals in Herdr and let the agents generate the files in `deliverables/` and `.done` markers. The local environment available to this chat did not contain a Herdr executable or Claude Code executable.
