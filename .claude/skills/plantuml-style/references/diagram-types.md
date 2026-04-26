# Diagram Type Templates

Complete starter templates for each supported diagram type. Copy the relevant template,
import root `style.iuml` via relative path, and adapt to your domain.

---

## 1. State Machine

Best for: lifecycle statuses, order states, workflow phases.

```plantuml
@startuml example-lifecycle-states
!include ../../style.iuml

title <size:16><b>Domain Name</b> — Lifecycle States</size>

' ── States with semantic colors ────────────────
state INITIAL   as "INITIAL"   #BBDEFB : Awaiting activation
state ACTIVE    as "ACTIVE"    #C8E6C9 : Processing in progress
state SUSPENDED as "SUSPENDED" #FFE0B2 : Temporarily paused
state COMPLETED as "COMPLETED" #A5D6A7 : Successfully finished
state FAILED    as "FAILED"    #EF9A9A : Error occurred
state EXPIRED   as "EXPIRED"   #E0E0E0 : Timed out

' ── Choice pseudostate for branching ───────────
state check <<choice>>

' ═══ Transitions ═══════════════════════════════
[*] --> INITIAL : created

INITIAL --> ACTIVE    : activate
INITIAL --> EXPIRED   : timeout

ACTIVE --> check      : evaluation
check --> COMPLETED   : criteria met
check --> FAILED      : error detected

ACTIVE --> SUSPENDED  : pause signal
SUSPENDED --> ACTIVE  : resume

COMPLETED --> [*]
FAILED    --> [*]
EXPIRED   --> [*]

' ── Legend ──────────────────────────────────────
legend bottom right
  |<#BBDEFB>  | Initial |
  |<#C8E6C9>  | Active |
  |<#FFE0B2>  | Suspended |
  |<#A5D6A7>  | Terminal (success) |
  |<#EF9A9A>  | Terminal (failure) |
  |<#E0E0E0>  | Terminal (expired) |
end legend

@enduml
```

### Key rules

- Every state uses the `: description` syntax for inline explanation
- Colors come from the semantic palette (see `style-include.md`)
- Terminal states always connect to `[*]`
- `<<choice>>` pseudostate for conditional branches — keeps diagram clean
- Legend is mandatory — maps colors to categories
- Section comments (`' ── States ──`) organize the source for maintainability
- Use `[hidden]` arrows sparingly, only for layout tweaks

---

## 2. Sequence Diagram

Best for: multi-service coordination, API request flows, event choreography.

```plantuml
@startuml example-service-flow
!include ../../style.iuml

title <size:16><b>Domain Name</b> — Service Interaction Flow</size>

' ── Participants colored by role ───────────────
participant "Orchestrator" as orch #E8F5E9
participant "Service A"    as svcA #BBDEFB
participant "Service B"    as svcB #E1BEE7

== <b>(1) Initialization</b> ==

orch -> svcA : start (gRPC)
orch -> svcB : start (gRPC)
svcA --> orch : OK
svcB --> orch : OK
orch -> orch : status = **ACTIVE**

== <b>(2) Processing</b> ==

note over svcA #E8F5E9
  Service A processes
  independently
end note

note over svcB #F3E5F5
  Service B processes
  independently
end note

== <b>(3) Completion</b> ==

svcA -> orch : COMPLETED (Kafka)
orch -> orch : status = **COMPLETING**
orch -> svcB : finalize (gRPC)

== <b>(4) Terminal</b> ==

svcB -> orch : COMPLETED (Kafka)
orch -> orch : status = **DONE**

note over orch #C8E6C9
  <b>Cleanup:</b>
  -- Finalize records
  -- Notify downstream
end note

@enduml
```

### Key rules

- Dividers use bold numbered labels: `== <b>(1) Phase Name</b> ==`
- Participants are colored by role (orchestrator green, services blue/purple)
- Status updates use bold: `status = **ACTIVE**`
- Notes match participant color
- Note content uses `--` for bullet lists (PlantUML renders as dash lines)
- Max 5-7 participants. Split if more needed
- Show happy path. Errors get separate diagrams
- Arrow style: `->` for sync calls, `-->` for responses, `->` with Kafka label for async

---

## 3. Component / C4 Diagram

Best for: high-level architecture, service topology, bounded contexts.

```plantuml
@startuml example-high-level-flow
!include ../../style.iuml

title <size:16><b>Domain Name</b> — High-Level Architecture</size>

' ── External triggers ──────────────────────────
agent "Operator /\nExternal System" as trigger

' ── Bounded contexts ───────────────────────────
rectangle "<b>Configuration</b>" as config #F0F4FF {
  component "Template\nManagement" as template
}

rectangle "<b>Processing</b>" as processing #E8F5E9 {
  component "Engine A" as engineA #E8F5E9
  component "Engine B" as engineB #E8F5E9
}

rectangle "<b>Outcomes</b>" as outcomes #FFEBEE {
  component "Success"   as success   #C8E6C9
  component "Failure"   as failure   #FFCDD2
}

rectangle "<b>Reporting</b>" as reporting #F3E5F5 {
  component "Read Model" as readModel
}

' ── External systems ───────────────────────────
cloud "External\nConsumers" as external
queue "Event Bus\n(Kafka)" as kafka #FFF8E1
database "Data Store" as db

' ═══ Connections ═══════════════════════════════
trigger  --> template   : configure
template --> kafka      : trigger event
kafka    --> processing : start processing

engineA --> outcomes  : status events
engineB --> outcomes  : status events

processing ..> reporting : state events
reporting  --> external  : enriched events
processing --> db        : persist state

@enduml
```

### Key rules

- Rectangles = bounded contexts, colored by concern
- Components inside rectangles = internal parts
- `cloud` = external systems, `queue` = message brokers, `database` = stores
- Solid arrows (`-->`) = synchronous / direct, dotted (`..>`) = async / events
- Every arrow labeled with protocol + purpose
- Bold rectangle titles: `"<b>Context Name</b>"`
- Max 12 elements per diagram
- Group related components inside their bounded context rectangle

---

## 4. Activity / Flow Diagram

Best for: business processes, decision trees, algorithms with steps.

```plantuml
@startuml example-process-flow
!include ../../style.iuml

title <size:16><b>Domain Name</b> — Process Flow</size>

start

:(1) Receive request;

:(2) Validate input;

if (Valid?) then (yes)
  :(3) Check eligibility;
else (no)
  :(3) Return validation error;
  stop
endif

if (Eligible?) then (yes)
  :(4) Process request;
else (no)
  :(4) Return rejection;
  stop
endif

:(5) Persist result;

:(6) Emit event;

stop

@enduml
```

### With swimlanes (cross-service)

```plantuml
@startuml example-cross-service-flow
!include ../../style.iuml

title <size:16><b>Domain Name</b> — Cross-Service Process</size>

|#E8F5E9| Service A |
start
:(1) Receive trigger;
:(2) Validate & resolve;

|#BBDEFB| Service B |
:(3) Create record;
:(4) Provision resources;

|#E1BEE7| Service C |
:(5) Activate;

if (Dual-mode?) then (yes)
  |#BBDEFB| Service B |
  :(6a) Process track B;
  |#E1BEE7| Service C |
  :(6b) Process track C;
else (no)
  :(6) Process single track;
endif

|#E8F5E9| Service A |
:(7) Finalize & report;
stop

@enduml
```

### Key rules

- Every action step is numbered: `:(1) Action description;`
- Numbers are sequential and continuous — no gaps
- Decision diamonds keep conditions short (< 40 chars)
- Swimlanes use semantic colors matching the palette
- Max 15 steps. Decompose longer flows into sub-activities
- `start` and `stop` bookend every flow
- Avoid nested conditionals deeper than 2 levels

---

## Choosing the Right Type

| Question | Diagram type |
|----------|-------------|
| What statuses can an entity have? | State machine |
| How do services talk to each other over time? | Sequence |
| What are the major building blocks? | Component / C4 |
| What are the sequential steps of a process? | Activity / Flow |

When in doubt, prefer state machines for entities with lifecycle, and sequence diagrams for
multi-service interactions. Component diagrams are for the "big picture" overview only.
