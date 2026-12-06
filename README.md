<div align="center">

<img src="assets/less-rush.svg" alt="Less Rush — voice-first personal planning" width="100%">

**Speak your plans. Spend less time organizing them.**

Native Android · Kotlin · Node.js · AI tool calling

[Screenshots](#screenshots) · [Product walkthrough](docs/walkthrough.md) · [Architecture](docs/architecture.md) · [Tool schemas](schemas/assistant-tools.json) · [Development evidence](docs/development.md) · [Grok evaluation plan](docs/grok-evaluation.md)

</div>

## The idea

Planning should feel as natural as telling someone what you need to do. Less Rush is an independent Android project that turns everyday speech and text into actionable tasks, reminders and schedule changes, rather than asking users to fill out a form for every task.

**Current status:** development prototype (0.16.0-dev, documented October 25, 2026). Not a public release.

## What it can do

| Capability | Experience |
| --- | --- |
| Voice-first capture | Dictate several tasks in one request. |
| Contextual planning | Search existing tasks, review a day and propose changes. |
| Reminders | Set or change a reminder for an existing task. |
| Controlled memory | Remember explicitly requested working hours and preferred reminder times. |
| Safe actions | Review sensitive or ambiguous changes and undo supported task actions. |
| Local storage | Keep the task database on the Android device. |

## Screenshots

> Actual native Android development build (`0.16.0-dev`, isolated QA package `ru.plane.app.qa`) running on **Android 16 (API 36)** via Google Cloud Firebase Test Lab (`MediumPhone.arm`, 1080×2400 portrait, captured December 6, 2026) using synthetic tasks only.
>
> To make this showcase readable for international reviewers, these frames were captured from an isolated English-localized UI build of the `0.16.0-dev` prototype (the private core prototype currently targets Russian-language UI and assistant prompts). All AI-dependent flows use deterministic local loopback QA fixtures (`X-Plane-AI-Mode: mock`, visibly labelled `· Test mode (no model)` in the app); **these are not live Grok API results**.

<table>
  <tr>
    <td align="center" valign="top" width="33%">
      <img src="assets/screenshots/01-today-plan.png" alt="Today plan screen with tasks, active reminder badge, and Type/Speak bar" width="240"><br>
      <sub><b>1. Today view</b><br>Local tasks, active reminder badge, and voice/text entry bar.</sub>
    </td>
    <td align="center" valign="top" width="33%">
      <img src="assets/screenshots/02-assistant-capture-proposal.png" alt="Assistant multi-task capture proposal with explicit confirmation button" width="240"><br>
      <sub><b>2. Multi-task capture proposal</b><br>Structured proposal from local QA fixture before saving.</sub>
    </td>
    <td align="center" valign="top" width="33%">
      <img src="assets/screenshots/03-assistant-reschedule-proposal.png" alt="Assistant reschedule diff review showing before and after dates" width="240"><br>
      <sub><b>3. Bounded task lookup &amp; diff</b><br><code>query_tasks</code> → <code>get_tasks</code> → before/after reschedule review.</sub>
    </td>
  </tr>
  <tr>
    <td align="center" valign="top" width="33%">
      <img src="assets/screenshots/04-assistant-reminder-proposal.png" alt="Assistant reminder proposal showing timezone-anchored time before confirmation" width="240"><br>
      <sub><b>4. Existing-task reminder</b><br><code>get_reminder</code> → timezone-anchored reminder confirmation.</sub>
    </td>
    <td align="center" valign="top" width="33%">
      <img src="assets/screenshots/05-memory-proposal-review.png" alt="Controlled preference memory proposal showing before and after workday and reminder time" width="240"><br>
      <sub><b>5. Memory update review</b><br>Explicit before/after diff for structured preferences.</sub>
    </td>
    <td align="center" valign="top" width="33%">
      <img src="assets/screenshots/06-controlled-memory.png" alt="What I remember settings screen with opt-in toggle and saved workday hours" width="240"><br>
      <sub><b>6. Controlled memory settings</b><br>Opt-in toggle and 3 structured fields only — no hidden memory.</sub>
    </td>
  </tr>
</table>

See [Product walkthrough](docs/walkthrough.md) for step-by-step notes on each screen.

## More than a chatbot

The assistant uses bounded tools to read relevant task information and return structured proposals. The model cannot write to the database directly. The native application validates proposals against its current local state and handles execution, recovery and confirmation policies itself. See the full 10-tool JSON contract in [schemas/assistant-tools.json](schemas/assistant-tools.json).

```mermaid
flowchart LR
    A["Voice / text"] --> B["Android app"]
    B --> C["Model gateway"]
    C --> D["Language model"]
    D --> C
    C --> B
    B --> E["Validation and action policy"]
    E --> F["Local tasks"]
    E --> G["Reminders"]
```

## Development evidence

The documented October 25 checkpoint includes a successful APK build, Android lint with no issues reported, 12 focused JVM checks and 8 focused on-device checks on Android 16 (API 36). Earlier work includes limited live model testing through an external model gateway; the newest checkpoint used local fixtures for AI-dependent QA.

[Read the development summary →](docs/development.md)

## Why Grok

The next step is to evaluate Grok for real mobile agent workflows: extracting tasks from natural language, identifying the correct existing task, asking for clarification and returning reliable structured actions. The existing model gateway provides a starting point for integrating the native Grok API. OpenRouter is another possible provider for future comparison.

I want to use Grok Build to improve the native application and regression tests, and share practical feedback about model reliability, latency and tool calling in real-world mobile workflows.

**Grok integration is planned, not yet verified.** [Evaluation plan →](docs/grok-evaluation.md)

## About this repository

This is a product showcase, not the application source repository. The implementation remains private. The application is still under development; no public APK or production service is offered here.

Developed independently by [Pety1223](https://github.com/Pety1223).
