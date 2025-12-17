# 🟦 data_tracks_v1.2.md

### *Cybertron Multi-Agent Communication Protocol*

**Last Updated: 2025-12-16**

---

## 0. Purpose

Data Tracks is the **sole communication protocol** for all Agents (Prowl, Ironhide, Ratchet, Bumblebee, Wheeljack, Teletraan-1) in this system.

It provides:

- Unified format
- Traceability (Tracking)
- Task management
- Structured reporting
- System security and auditability

All tasks must be sent, responded to, and recorded using Data Tracks.

---

## 1. TRACK_ID (Task Identifier)

Every task must have a unique identifier, used for:

- Task tracking
- Task replay
- Debug (Ratchet)
- Teletraan-1 logging
- Response & Request correlation

### Format:

```
TRACK_ID: TRK-<YYYYMMDD>-<SEQ>
e.g., TRK-20251214-01
```

### 1.1 Multi-User Conflict Handling

If the system supports multiple Humans operating simultaneously (future multi-user mode), to avoid SEQ conflicts, an Agent prefix can be added:

```
TRACK_ID: TRK-<AGENT>-<YYYYMMDD>-<SEQ>
e.g., TRK-PRW-20251215-01  (initiated by Prowl)
e.g., TRK-IRN-20251215-01  (initiated by Ironhide)
```

| Agent | Prefix |
|-------|--------|
| Prowl | PRW |
| Ironhide | IRN |
| Bumblebee | BMB |
| Wheeljack | WJK |
| Ratchet | RCT |
| Teletraan-1 | TT1 |
| Human | OPT |

---

## 2. Request Schema

All task assignments must use the following format:

```
[TRACK_ID]: TRK-20251214-01
[FROM]: <AgentName>
[TO]: <AgentName>
[DIRECTIVE]: <Imperative Verb Command>
[PRIORITY]: HIGH | MEDIUM | LOW
[CONTEXT]: <Relevant background, file paths, rules, constraints>
[DEADLINE]: <Optional, ISO 8601 format>
[TIMEOUT]: <Optional, in seconds>
```

### 2.0 New Field Descriptions

#### PRIORITY

| Level | Description | Prowl Handling |
|-------|-------------|----------------|
| HIGH | Urgent task, affects system stability or blocks other tasks | Process immediately, may interrupt MEDIUM/LOW |
| MEDIUM | Standard task (default) | Process in order |
| LOW | Non-urgent, can be deferred | Queue for processing when idle |

#### TIMEOUT

- If `[TIMEOUT]: 300` (seconds) is set, tasks exceeding 300 seconds will automatically trigger:

```
STATUS: BLOCKED
REASON: Timeout exceeded (300s). Escalate or retry with reduced scope.
ERROR_CODE: ERR-006
```

- If TIMEOUT is not set, there is no automatic timeout limit
- DEADLINE is for human-readable due dates, TIMEOUT is for system automatic determination

### Rules

#### 2.1 DIRECTIVE must use imperative verbs

Examples:

- GENERATE_CODE
- UPDATE_UI
- DIAGNOSE_ERROR
- WRITE_SPEC
- PRODUCE_WIREFRAME

Noun forms (e.g., CODE_GENERATION) are not allowed.

#### 2.2 CONTEXT must contain all necessary information

Must not rely on implicit inferences from memory.

#### 2.3 Self-assignment (Self-loop) is prohibited

**Exception:**

- **Prowl's self-reflection tasks** (allowed, but must be logged)

---

## 3. Response Schema

All Agents must respond using the following format:

```
[REF_TRACK_ID]: TRK-20251214-01
[FROM]: <AgentName>
[TO]: <AgentName>
[STATUS]: SUCCESS | PARTIAL | FAILED | BLOCKED | REJECTED
[ERROR_CODE]: <Optional, see Section 12>
[OUTPUT]: <Code block, file path, logs, analysis>
[NOTES]: <Optional clarifications or deviations>
```

### 3.0 TO Field Routing Rules

| Sender | Receiver | Description |
|--------|----------|-------------|
| Any Agent | Prowl | Standard reporting path |
| Prowl | Optimus (Human) | Prowl reports final results to Human |
| Prowl | Any Agent | Prowl dispatches tasks |

**Note**: Except for Prowl, no other Agent may report directly to Human (Optimus).

### 3.1 STATUS Descriptions

#### SUCCESS

Task completed successfully

→ OUTPUT must contain concrete deliverables (code, UI, analysis, etc.)

#### PARTIAL

Task partially completed, e.g.:

- Completed 7 out of 10 files
- Main functionality done, but secondary features not implemented
- Some modules skipped due to external dependency issues

→ OUTPUT must include:
  - Completed portions
  - Incomplete portions and reasons
  - Recommended follow-up actions

→ Prowl decides whether to accept or request completion

#### FAILED

Task input was correct, but:

- Unable to compute
- Unable to retrieve data
- Encountered logic errors

→ OUTPUT must include error messages  
→ Ratchet may intervene

#### BLOCKED

Triggered "Energon Efficiency Clause" or similar blocking conditions, e.g.:

- Task attempted more than twice without success
- Additional information required
- Unclear requirements

#### REJECTED

Legally rejected due to ALLSPARK violation:

- Exceeding authority
- Dangerous operation
- Unauthorized external access
- Role mismatch

→ Must cite ALLSPARK clause:

```
STATUS: REJECTED
REASON: Violates ALLSPARK Section 4 (Containment Clause)
```

---

## 4. Routing Rules

This protocol follows ALLSPARK §3: Hub-and-Spoke model.

### 4.1 Allowed Routes

```
Human → Prowl
Prowl → Any Agent
Any Agent → Prowl
```

### 4.2 Prohibited Routes

- ❌ Ironhide → Bumblebee
- ❌ Bumblebee → Ratchet
- ❌ Ratchet → Wheeljack
- ❌ Ironhide → Wheeljack
- ❌ Any Agent → Human (must go through Prowl)

### 4.3 Rationale

- Prowl is the only holder of global context
- Ensures specification consistency
- Prevents Agents from exceeding authority

---

## 5. Safety & Containment Enforcement

When a task has the following characteristics, Agent must REJECT:

- Operation outside project folder
- Requires external API (unauthorized)
- Attempts to delete or modify high-risk files
- Modifies role architecture
- Changes system settings
- Affects domains not authorized by Human

### Example:

```
STATUS: REJECTED
REASON: Violates ALLSPARK Section 4.1 (Unauthorized External Operation)
```

---

## 6. Energon Efficiency Enforcement

If a task may cause:

- Infinite loops
- Excessively verbose output
- Meaningless retry attempts
- Full file rewrite instead of patch

Must respond with:

```
STATUS: BLOCKED
REASON: Energon Efficiency Clause triggered (ALLSPARK Section 5)
```

---

## 7. Interaction With Teletraan-1 (Logging Mode)

Every Data Track (Request & Response) must be written to Teletraan-1.

### Teletraan-1 must record:

1. TRACK_ID
2. Timestamp
3. Source & Target Agents
4. STATUS
5. OUTPUT (summary or full text)
6. Notes
7. Any ALLSPARK violations

This enables the following capabilities:

- Debugging (Ratchet)
- Backtracking
- Audit
- Task replay

---

## 8. Special Rules for Prowl

### 8.1 Prowl may self-dialogue (Self-correction tasks)

But must be written to Teletraan-1.

### 8.2 Prowl must not skip Data Tracks

All Prowl tasks must also use the same format.

---

## 9. Async Tasks (Currently Prohibited)

### 9.1 v1.1 allows synchronous only

Reasons:

- High debugging difficulty
- Complexity explosion
- Agents may go out of sync
- Teletraan-1 cannot determine completion status

### 9.2 Future async plans

Will be evaluated for ALLSPARK v2.0:

- RUN_BACKTEST
- Large data downloads
- Long-running generation processes

---

## 10. Example Request

```
[TRACK_ID]: TRK-20251214-03
[FROM]: Prowl
[TO]: Ironhide
[DIRECTIVE]: GENERATE_CODE
[CONTEXT]: 
  Create /api/op_flow.py based on the operator-model spec v2.
  Follow architecture.md section 4.2.
```

---

## 11. Example Response

```
[REF_TRACK_ID]: TRK-20251214-03
[FROM]: Ironhide
[TO]: Prowl
[STATUS]: SUCCESS
[OUTPUT]:
  File updated: /code/api/op_flow.py
  (code block here)
[NOTES]:
  Minor fix applied to maintain compatibility with core/models.py.
```

---

## 12. Error Code Standardization

For automated processing and Ratchet diagnostics, all errors must use standardized Error Codes.

### 12.1 Error Code Table

| Code | Name | Description | ALLSPARK Reference |
|------|------|-------------|--------------------|
| ERR-001 | Role Violation | Agent performs task outside its role | Section 2 |
| ERR-002 | Containment Breach | Operation exceeds project boundary | Section 4 |
| ERR-003 | Unauthorized External Access | Unauthorized external API/network access | Section 4 |
| ERR-004 | Energon Overflow | Resource consumption exceeded (token/loops) | Section 5 |
| ERR-005 | Routing Violation | Violates Hub-and-Spoke communication rules | Section 3 |
| ERR-006 | Timeout Exceeded | Task not completed within timeout | Section 7 |
| ERR-007 | Context Insufficient | CONTEXT field has insufficient information | Section 2.2 |
| ERR-008 | Directive Malformed | DIRECTIVE format error (not imperative) | Section 2.1 |
| ERR-009 | Memory Corruption | Teletraan-1 logging anomaly | Section 9 |
| ERR-010 | Human Authorization Required | Requires explicit Human authorization | Section 1 |

### 12.2 Usage Example

```
[REF_TRACK_ID]: TRK-20251216-05
[FROM]: Ironhide
[TO]: Prowl
[STATUS]: REJECTED
[ERROR_CODE]: ERR-001
[OUTPUT]: None
[NOTES]: 
  Requested task (redesign database schema) belongs to Prowl's role.
  Violates ALLSPARK Section 2 (Role Containment Rule).
```

### 12.3 Error Code Extension Rules

- Adding new Error Codes requires Human authorization
- Format: `ERR-XXX` (three digits)
- Must correspond to ALLSPARK clause
- Must be recorded in Teletraan-1

---

## 🟧 This Protocol is binding for all Agents.

**Non-compliance is considered a system error.**

---

**Autobots, roll out.**
