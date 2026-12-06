# Product walkthrough

Less Rush aims to reduce the friction between having something to do and putting it into a plan.

The following are illustrative requests describing the intended workflows of the existing prototype, not a recording or verified transcript from a live Grok session.

| User request (English illustration) | Expected workflow |
| --- | --- |
| "Tomorrow I need to buy groceries and call the dentist." | Propose two separate tasks for tomorrow. |
| "Move my dentist appointment to Friday." | Find the matching task and propose a change using its current state. |
| "Remind me about the dentist tomorrow at ten." | Find the existing task, read its reminder and propose the requested time. |
| "Remember that I usually work from nine to six." | Update the explicitly requested preference if memory is enabled. |
| "What do I have planned today?" | Read the day's tasks and summarize the result. |

The prototype's existing assistant is designed for Russian-language interaction. English examples here explain the product to an international audience; English model behavior has not been validated.

## Interaction design

- Voice capture is intended to be fast, with visible undo for supported actions.
- Text-based proposals remain editable and require application by the user.
- Deletion, bulk changes and ambiguous times require review.
- Reminders currently apply to one existing task; creating a new task and its reminder together is not supported.

## Captured Android screens

The screenshots below come from an actual Android `0.16.0-dev` isolated QA build (`ru.plane.app.qa`) with an isolated English UI overlay prepared for this showcase, executed on **Android 16 (API 36)** via Google Cloud Firebase Test Lab (`MediumPhone.arm`, 1080×2400 portrait, December 6, 2026). All tasks are synthetic, and all AI-dependent proposals come from deterministic local loopback QA fixtures (`X-Plane-AI-Mode: mock`, visibly indicated by `· Test mode (no model)`). These are not live Grok API responses.

| Screen | Workflow demonstrated | Capture |
| --- | --- | --- |
| **1. Today plan** | Local SQLite task list (`Today / Tomorrow / All`), active reminder indicator (`Remind at 18:30`), and dual `Type` / `Speak` assistant bar. | [01-today-plan.png](../assets/screenshots/01-today-plan.png) |
| **2. Multi-task capture proposal** | Text request producing two structured task cards (`Buy milk`, `Pick up parcel`) held behind explicit `Add to plan` confirmation. | [02-assistant-capture-proposal.png](../assets/screenshots/02-assistant-capture-proposal.png) |
| **3. Bounded task lookup & reschedule diff** | Multi-step local read cycle (`query_tasks` → `get_tasks`) followed by a validated before/after date diff (`Dec 6` → `Dec 7`) awaiting `Confirm changes`. | [03-assistant-reschedule-proposal.png](../assets/screenshots/03-assistant-reschedule-proposal.png) |
| **4. Existing-task reminder proposal** | Multi-step lookup (`query_tasks` → `get_tasks` → `get_reminder`) proposing a timezone-anchored reminder (`Dec 7, 2026, 10:00 · America/Los_Angeles · UTC-08:00`) before `Set reminder`. | [04-assistant-reminder-proposal.png](../assets/screenshots/04-assistant-reminder-proposal.png) |
| **5. Controlled memory proposal** | Explicit before/after diff (`Work hours: 09:00–18:00`, `Default reminder: 10:00`) requiring `Remember` confirmation before writing. | [05-memory-proposal-review.png](../assets/screenshots/05-memory-proposal-review.png) |
| **6. Controlled memory settings** | `What I remember` screen after applying the assistant-confirmed update, showing the opt-in toggle and the three bounded preference fields. | [06-controlled-memory.png](../assets/screenshots/06-controlled-memory.png) |
