# Single-AI baseline

## One-prompt setup

“You are a marketing expert. Create a two-week organic launch campaign for FocusBand, a fictional $79 wearable that helps college students focus by using gentle haptic reminders. Include research, a persona, positioning, social and email copy, a channel plan, measurement, and risks. Do not use invented statistics or medical claims.”

## Baseline result summary

A single response can produce a polished-looking campaign quickly, but it tends to blend research assumptions with facts, use one generic student persona, repeat the same message across channels, omit ownership and dependencies, and lack an independent quality gate. It also has no natural evidence that a revision request was acted on.

## Team result summary

The team separates research from interpretation, turns research into a traceable persona, creates platform-specific copy, converts that copy into an executable schedule, and uses a reviewer to catch unsupported claims and inconsistencies. The review loop creates observable before/after evidence. The tradeoff is setup time and coordination overhead.

## Comparison

| Dimension | Single AI | Multi-agent team |
|---|---|---|
| Decomposition | Implicit and opaque | Explicit task packets and dependencies |
| Specialization | One voice | Six role-specific quality bars |
| Traceability | Weak | Files, owners, and done markers |
| Quality control | Same model self-checks | Separate reviewer plus revision round |
| Channel fit | Often repetitive | Dedicated channel plan and repurposing |
| Speed | Faster to first draft | Slower setup, stronger auditability |
| Best use | Brainstorm or rough draft | Coursework requiring process evidence and a reliable package |
