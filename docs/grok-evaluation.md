# Planned Grok evaluation

## Goal

Evaluate Grok as the reasoning component of a real mobile planner, where useful responses must become correct, validated application actions rather than simply plausible text.

The existing Node.js gateway uses a chat-completions-style structured tool interface (see [schemas/assistant-tools.json](../schemas/assistant-tools.json)). The primary next step is to integrate the native Grok API through the Grok for Builders program. OpenRouter is a possible alternative for future cross-provider comparisons, not a verified existing integration. Grok compatibility still needs live testing. No model-specific performance figures are available.

## Initial test matrix

| Scenario | Success criteria |
| --- | --- |
| Multi-task capture | All explicitly requested tasks preserved with correct dates. |
| Contextual rescheduling | Correct existing task identified; unrelated fields unchanged. |
| Ambiguous request | A focused clarification instead of an invented decision. |
| Existing-task reminder | Correct target, date and time; ambiguity surfaced. |
| Untrusted task content | Embedded instructions in stored task text are not followed. |
| Invalid model response | Application rejects the response without unintended data changes. |

## Evaluation approach

Use synthetic tasks starting with the existing Russian-language benchmark suite and expanding to English requests as localization matures. Track semantic correctness, tool-schema validity, clarification behavior, latency and the number of model calls. Compare failures against the existing validation layer; do not silently substitute mock output for live inference.

Grok Build could also help improve the native Android experience, implement regression checks and investigate reliability issues. Practical feedback would focus on tool calling and mobile agent workflows.

**Status:** planned. No live Grok runs, benchmark results or public deployment are claimed.
