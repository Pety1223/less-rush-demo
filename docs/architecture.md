# Architecture overview

Less Rush combines a native Android application, local SQLite task storage and a Node.js model gateway.

```mermaid
flowchart TD
    A["Native Android interface"] --> B["Assistant coordinator"]
    B --> C["Node.js gateway"]
    C --> D["Model / structured tool calling"]
    D --> C
    C --> B
    B --> E["Bounded local reads"]
    E --> F["SQLite task data"]
    E --> B
    B --> G["Validate proposal / user action policy"]
    G --> F
    G --> H["Android reminder scheduling"]
```

## Design decisions

**Constrained agency.** The model requests only supported operations, such as task search, task reading, a day overview or an existing reminder. It returns a structured proposal rather than executing arbitrary commands.

**Local control.** The Android app owns its task storage and revalidates changes against current state. Sensitive actions require review. Supported commands use recovery and undo mechanisms.

**Selective context.** The model receives the user request and limited relevant data after connection-specific consent, rather than a full database upload. The model provider key stays on the server. Voice recognition is handled by the device's selected speech service; this is not a claim that all processing takes place offline.

**Failure handling.** The prototype includes bounded requests, structured response validation, handling of ambiguous requests and controlled retries.

## Current limits

This is a single-user development architecture, not a production multi-tenant service. Public deployment would require further authentication, privacy review, durable server-side controls and testing. Real-world model reliability and device-specific reminder delivery need continued evaluation.

This overview intentionally omits private implementation details.
