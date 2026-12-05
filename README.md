# LaunchLab AI: Multi-Agent Marketing Agency

## Scenario

LaunchLab AI is a one-person marketing agency. The owner gives one brief to a coordinator. The coordinator decomposes the brief, assigns files to specialists, collects outputs, sends them to a reviewer, and requests one revision cycle before approving the campaign.

## Client assignment

Create a launch campaign for **FocusBand**, a fictional $79 wearable that uses gentle haptic reminders to help students complete focused study sessions without distracting notifications.

Audience: college students ages 18–24. Budget: small organic launch. Channels: Instagram, TikTok, email, and campus ambassadors. Campaign length: two weeks.

## Required implementation evidence

- Four specialist roles plus one coordinator and one reviewer.
- Every role has an instruction file with job, inputs, outputs, and quality bar.
- Coordinator task packets are stored in `tasks/`.
- Agents write to `deliverables/`; no hand-copying is required in the designed workflow.
- Reviewer feedback and revised work are recorded in `evidence/`.
- `baseline-single-ai.md` compares a one-prompt response with the coordinated result.
- `requirements-checklist.md` maps every rubric item to evidence.

## Herdr execution plan

Run each role in its own Herdr terminal within this workspace. Use Codex for the coordinator, researcher, copywriter, and reviewer terminals; use Claude Code for the persona and channel-strategy terminals. The coordinator is the only conversational interface. All other agents consume task files and save files to the shared `deliverables/` directory.

Suggested terminal labels:

1. `LL-Coordinator` — Codex
2. `LL-Research` — Codex
3. `LL-Persona` — Claude Code
4. `LL-Copy` — Codex
5. `LL-Channels` — Claude Code
6. `LL-Reviewer` — Codex

The environment did not expose a Herdr CLI during artifact creation, so the exact Herdr clicks/commands must be performed in the student's installed Herdr interface. The complete workspace contract and terminal prompts are provided in `herdr-runbook.md`.

## Project UI

Open `ui/index.html` in a browser to view the LaunchLab AI dashboard. It presents the company, six agents, handoff workflow, review loop, deliverables, baseline comparison, and links to the underlying files. It is a static demo UI; the actual agent execution happens in Herdr.
