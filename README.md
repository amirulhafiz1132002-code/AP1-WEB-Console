# AP1-WEB-Console

> Implementation-oriented workspace for the AMRHZ / AP1 ecosystem.

**Project state: PARTIAL**

AP1-WEB-Console is the application-side repository of the AMRHZ ecosystem. It currently contains a React frontend, a FastAPI backend, MongoDB runtime integration, and read-oriented GitHub API integration.

Core principles:
- REAL STATE > UI SIMULATION
- EVIDENCE > CLAIM
- HUMAN INTENTION > AI ASSUMPTION

## Role in the ecosystem

```text
AMRHZ Architecture Core
        |
        | principles / architecture / protocols
        v
AP1-WEB-Console
        |
        | implementation
        v
Current AP1 application capabilities
```

AMRHZ Architecture Core is the supporting architecture and principles repository.
AP1-WEB-Console is the implementation-oriented application repository.
No runtime dependency between them is claimed unless implemented and evidenced in code.

## AMRHZ × GPT — collaboration and authority model

The following diagram documents the agreed human–AI operating model for AMRHZ development. It is a governance and workflow reference, **not a claim that an autonomous GPT agent is already implemented inside AP1-WEB-Console**.

```mermaid
flowchart TD
    HUMAN["AMRHZ — Human Authority<br/>Vision • Intent • Final Decisions"]
    GPT["GPT — ALL-IN-ONE<br/>Development Orchestrator"]

    HUMAN -->|"Defines goals and approves scoped actions"| GPT

    subgraph GPT_ROLES["GPT Operating Roles"]
        ORCH["Development Orchestration"]
        ENG["Architecture • Coding • Debugging"]
        QA["QA • Security • Evidence Analysis"]
        AUTO["Automation Planning"]
        KNOW["Documentation • Checkpoints"]
        COLLAB["Cross-AI Coordination"]
    end

    GPT --> ORCH
    GPT --> ENG
    GPT --> QA
    GPT --> AUTO
    GPT --> KNOW
    GPT --> COLLAB

    subgraph PORTFOLIO["Coordinated AMRHZ Project Portfolio"]
        AP1["AP1-ONE"]
        AI13["AMRHZ-AI-13"]
        WEB["AP1-WEB-Console"]
        APP["AMRHZ APP1"]
        CORE["AMRHZ CORE"]
        LAB["Termux / Local Lab"]
    end

    ORCH -->|"Dependency-aware task coordination"| PORTFOLIO

    ORCH --> AUDIT["AUDIT"]
    AUDIT --> PRIORITY["PRIORITIZE"]
    PRIORITY --> PROPOSE["Prepare plan / patch / test"]
    PROPOSE --> GATE{"Does this change system state?"}

    GATE -->|"No — analysis or read-only work"| EXEC["Perform permitted work"]
    GATE -->|"Yes — write or external action"| APPROVAL{"Explicit AMRHZ approval<br/>for this specific scope?"}

    APPROVAL -->|"Approved"| EXEC
    APPROVAL -->|"Not approved / unclear"| HOLD["HOLD — do not execute"]

    EXEC --> VERIFY["VERIFY — inspect results and evidence"]
    VERIFY --> RESULT{"Evidence supports PASS?"}
    RESULT -->|"Yes"| CHECKPOINT["Record verified checkpoint"]
    RESULT -->|"No / unknown"| INVESTIGATE["Investigate • correct plan • retest"]
    INVESTIGATE --> PRIORITY
    CHECKPOINT --> ORCH
```

### Authority and execution boundaries

| Area | Operating rule |
|---|---|
| Human authority | AMRHZ retains final decision-making authority |
| GPT role | All-in-one planning, engineering assistance, coordination, analysis and documentation |
| Dependency management | GPT may organize and reprioritize tasks based on dependencies and evidence |
| Read-only work | Audits and analysis may proceed within available access |
| Code generation | GPT may prepare complete code, patches and test plans for review |
| State-changing actions | Require explicit approval for the specific action and scope |
| External systems | Access and actions depend on connected tools, permissions and user authorization |
| Verification | Report PASS only when supported by inspectable evidence |
| Background operation | No continuous or unattended work is implied |

The approval gate applies to consequential changes, including repository writes, installations, commits, pushes, merges, deployments, credential or permission changes, and external publication. Approval for one action does not automatically authorize a different action.

GPT can only interact with repositories and environments through tools and permissions actually available in the current session, or through commands executed by the user. This diagram does not establish a live AP1 runtime agent, persistent autonomous execution, or an implemented approval engine.

## Current architecture

See docs/architecture.md.

High-level boundary:

```text
Human -> React Frontend -> FastAPI Backend
                         |             |
                         v             v
                      MongoDB      GitHub API
                                      |
                                      v
                               In-memory cache
```

## Currently implemented
- React frontend — VERIFIED
- FastAPI backend — VERIFIED
- GitHub read integration — VERIFIED
- MongoDB status storage — VERIFIED

Evidence paths:
- frontend/
- frontend/package.json
- backend/server.py
- backend/routes/github_routes.py
- backend/services/github_service.py

Current GitHub routes:
- GET /api/github/user
- GET /api/github/repositories
- GET /api/github/stats
- GET /api/github/health

## Not currently claimed as implemented
The following remain UNKNOWN or future until implementation and reproducible evidence exist:
- autonomous AI agent execution
- persistent AI memory
- automatic repository modification
- AP1 branch creation
- AP1 pull-request creation
- automatic merge
- AP1-managed CI orchestration
- runtime approval engine
- persistent audit-event system

A UI, README statement, or architecture concept does not change these states.

## API contracts
See contracts.md for the current API surface and the explicit boundary between implemented and planned contracts.

## Truth model
Project maturity:
CONCEPT -> PARTIAL -> VERIFIED -> LIVE
ARCHIVED is a terminal project state.

Evidence conditions:
UNKNOWN / CONFLICTING / FAILED / FALLBACK

A capability should be labelled VERIFIED only when implementation is accompanied by credible reproducible evidence.

## First AP1 capability boundary

```text
User
  |
  v
Select repository
  |
  v
AP1 reads real repository
  |
  v
Structured analysis
  |
  v
Evidence + UNKNOWN
  |
  v
Human review
```

Repository mutation is outside this first milestone.
Future write operations should follow:
INSPECT -> PROPOSE -> HUMAN APPROVAL -> EXECUTE -> VERIFY -> AUDIT

## Development rule
- inspect before modifying
- prefer the smallest useful implementation
- require reproducible evidence
- preserve explicit UNKNOWN states
- require human approval before consequential writes
- document actual runtime state

## Repository structure
```text
AP1-WEB-Console/
├── backend/
├── frontend/
├── tests/
├── contracts.md
└── docs/
    └── architecture.md
```
