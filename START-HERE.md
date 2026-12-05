# Start here — simple student checklist

You only need to do the steps below in Herdr. The project files are already prepared.

## 1. Open the project folder

Open Herdr from the Windows Start menu.

Create a new space/project and choose this folder:

`C:\Users\joudi\Documents\Codex\2026-12-04\i-h\outputs\marketing-agency-project`

If Herdr asks which machine, choose **This computer**.

## 2. Create six tabs

Use the **+** button in Herdr to create six terminal tabs. Give them these names:

1. `Coordinator` — choose **Codex**
2. `Researcher` — choose **Codex**
3. `Persona` — choose **Claude Code**
4. `Copywriter` — choose **Codex**
5. `Channels` — choose **Claude Code**
6. `Reviewer` — choose **Codex**

If Claude Code is not listed, stop and tell the instructor or install Claude Code. The assignment specifically requires two tools.

## 3. Give each terminal its instruction

In each terminal, tell the agent:

`Read your role instructions and task packet from the agents and tasks folders in this workspace. Work only from the shared files. Save your output to the exact path in the task packet, then create the requested .done marker.`

Then add the matching role/task pair:

| Tab | Read these files |
|---|---|
| Coordinator | `agents/coordinator.md`, `inputs/client-brief.md` |
| Researcher | `agents/researcher.md`, `tasks/research-task.md` |
| Persona | `agents/persona.md`, `tasks/persona-task.md` |
| Copywriter | `agents/copywriter.md`, `tasks/copy-task.md` |
| Channels | `agents/channel-strategist.md`, `tasks/channel-task.md` |
| Reviewer | `agents/reviewer.md`, `tasks/review-task.md` |

## 4. Run in this order

Do not run all six at once. Use this order:

1. Coordinator
2. Researcher
3. Persona
4. Copywriter
5. Channels
6. Reviewer round 1
7. Coordinator asks the relevant agents to revise
8. Reviewer round 2
9. Coordinator creates/updates `deliverables/final-campaign.md`

## 5. What to show in the demo

Show the Herdr window with the six tabs, the shared `deliverables` folder, the first review feedback, the revised files, and the final campaign. Explain that the single-AI baseline is in `baseline-single-ai.md`.

## If you are running out of time

At minimum, create the six tabs, show the two tools, open `herdr-runbook.md`, and show the already-prepared final campaign and review files. Do not say the live run happened unless you actually ran the tabs.
