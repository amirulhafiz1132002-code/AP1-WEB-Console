# AMRHZ Master Project Registry

**Registry version:** 1.0  
**Evidence snapshot:** 2026-11-29  
**Registry owner:** AMRHZ  
**Operational coordinator:** GPT (Second-in-Command role, within available session capabilities)  
**Primary repository:** `amirulhafiz1132002-code/AP1-WEB-Console`

> This registry is an evidence-index and coordination document. It is not a live monitoring service, does not imply continuous background execution, and does not establish runtime health merely from repository metadata.

## 1. Operating authority

- **AMRHZ:** first authority; owns vision, intent, governance and final decisions.
- **GPT:** second-in-command for planning, dependency coordination, engineering assistance, documentation, audit preparation and verification.
- **Execution model:** autonomous task selection and work preparation are permitted within the agreed development scope and available tool permissions.
- **Consequential boundaries:** credentials, access control, destructive operations, production data, external publication, deployment, release, and irreversible actions require specific authorization and appropriate safeguards.
- **Truth rule:** repository presence, a commit, a passing CI check, or a UI representation does not independently prove live runtime capability.

## 2. Operating workflow

```mermaid
flowchart TD
    A["AMRHZ — First Authority"] --> B["GPT — Second-in-Command"]
    B --> C["Recover Context & Evidence"]
    C --> D["Audit Project State"]
    D --> E["Map Dependencies"]
    E --> F["Prioritize Work"]
    F --> G["Prepare Engineering Change"]
    G --> H{"Risk / authority boundary"}
    H -->|"Within approved scope"| I["Execute permitted task"]
    H -->|"Sensitive / consequential"| J["Hold for specific authorization"]
    I --> K["Test and Verify"]
    K --> L{"Evidence sufficient?"}
    L -->|"Yes"| M["Record checkpoint"]
    L -->|"No"| N["Investigate / revise"]
    N --> F
    M --> F
```

## 3. Evidence snapshot — primary project repositories

The following facts were retrieved from GitHub repository metadata and latest-commit endpoints on 2026-11-29. The commit is the latest returned by the API at retrieval time; it is not a code-quality or runtime verdict.

| Repository | Default branch | Latest commit (short) | Latest commit message | Evidence interpretation |
|---|---|---|---|---|
| [AP1-WEB-Console](https://github.com/amirulhafiz1132002-code/AP1-WEB-Console) | `Amrhz` | `a133601e` | docs: clarify AMRHZ × GPT operating model | README role-model documentation merged and re-read from target branch |
| [AP1-ONE](https://github.com/amirulhafiz1132002-code/AP1-ONE) | `main` | `38c687b6` | feat(ap1-one): publish baseline 01 core | Repository and baseline commit observed; current device state not verified |
| [AMRHZ-AI-13](https://github.com/amirulhafiz1132002-code/AMRHZ-AI-13) | `main` | `dddc795b` | docs: add human-AI collaboration protocol | Repository and latest commit observed; native runtime status not re-tested |
| [amrhz-architecture-core](https://github.com/amirulhafiz1132002-code/amrhz-architecture-core) | `main` | `5e535db9` | docs: index shared understanding principle | Architecture repository observed |
| [AMRHZ-ACCESS-GOVERNANCE](https://github.com/amirulhafiz1132002-code/AMRHZ-ACCESS-GOVERNANCE) | `main` | `2f7b1b26` | docs(governance): establish repository framework README | Governance repository observed |
| [AP1-BUILD-HUB](https://github.com/amirulhafiz1132002-code/AP1-BUILD-HUB) | `main` | `dff7ca8a` | BUILD 02.2: Correct Markdown formatting in collector design | Build coordination repository observed |
| [ap1-ecosystem](https://github.com/amirulhafiz1132002-code/ap1-ecosystem) | `main` | `ae3d0c0c` | Changes | Ecosystem repository observed; commit intent needs inspection |
| [amrhz-ecosystem](https://github.com/amirulhafiz1132002-code/amrhz-ecosystem) | `main` | `31e7853b` | docs: Add CONTRIBUTING.md guidelines | Ecosystem repository observed; latest commit is older than latest push metadata |

### Important AP1-WEB-Console merge evidence

- Pull request: [#43](https://github.com/amirulhafiz1132002-code/AP1-WEB-Console/pull/43)
- Merge commit: `a133601e726e50c1ac4aa5ba987ced2ee9b722ba`
- Target branch: `Amrhz`
- Post-merge README retrieval confirmed the Mermaid diagram, ALL-IN-ONE role model and explicit approval gate are present.

## 4. Accessible repository inventory

GitHub returned 37 repositories for the connected account owner filter at the time of retrieval. The list below is an access inventory, not a declaration that every repository is an active AMRHZ product.

1. `AP1-WEB-Console`
2. `docs`
3. `rye`
4. `vscode-expo`
5. `expo`
6. `awesome`
7. `chatgpt-retrieval-plugin`
8. `proto-neural-zkp`
9. `Hello-World`
10. `ext-auth`
11. `PuppyGit`
12. `jwt-skills`
13. `Amrhz`
14. `WedemyServer`
15. `dev`
16. `starter-workflows`
17. `Openai`
18. `AP1-ONE`
19. `quickstart-android`
20. `AMRHZ-AI-13`
21. `webpack`
22. `python-genai`
23. `7ab603f4b80748fbfdbdc7beaa8e6c9eb7cec00a`
24. `AP1-BUILD-HUB`
25. `AP1_System.co`
26. `amrhz-architecture-core`
27. `deploy-pages`
28. `AP1-WEB-Console-Amrhz`
29. `amirulhafiz1132002-code`
30. `AP1-WEB-Console-Am`
31. `amrhz-ecosystem`
32. `ap1-ecosystem`
33. `ap1-ecosystem-main`
34. `vscode`
35. `AMRHZ-Website`
36. `AMRHZAP1-REPOSITORY-SYSBLOG`
37. `AMRHZ-ACCESS-GOVERNANCE`

## 5. Initial project classification

| Workstream | Current classification | Next evidence required |
|---|---|---|
| AP1-ONE | Active development repository observed | Reconcile current repository tree, Gate 02 state, tests and device workspace |
| AMRHZ-AI-13 | Active technical investigation repository observed | Inspect current NXT checkpoints, native dependency state and reproducible runtime tests |
| AP1-WEB-Console | Documentation milestone merged | Audit CI, application architecture, auth boundaries, open PRs and deployment topology |
| AMRHZ APP1 / Lovable | Prior checkpoint says DEMO / partial | Reconfirm current source, MCP tools, GitHub boundary and Supabase RLS evidence |
| AMRHZ CORE | Architecture and governance workstreams observed | Map authoritative documents, duplication and cross-repository references |
| Termux Local Lab | Device environment baseline exists in prior checkpoint | Obtain fresh read-only device inventory from user-run Termux output |
| ASIP / RWCAI | Protocol documentation exists in prior checkpoint | Identify canonical versions and map implementation/usage evidence |

**Classification note:** Prior conversation checkpoints are useful historical evidence, not proof of current state. All rows above remain subject to fresh reconciliation.

## 6. Dependency and execution policy

1. Recover the latest project-specific checkpoint.
2. Read the current repository and branch state before planning a change.
3. Identify cross-project dependencies and authoritative sources.
4. Prioritize blockers that prevent downstream work.
5. Prepare the smallest complete engineering change.
6. Run relevant tests and inspect the resulting diff.
7. Record commit, test output, and remaining uncertainty.
8. Do not merge or deploy solely because a change was generated or tests passed.

## 7. Initial priority queue

| Priority | Workstream | Next action | Why |
|---|---|---|---|
| P0 | Portfolio registry | Review and refine this registry against project owners and canonical sources | Establish a shared evidence index |
| P1 | AP1-ONE | Reconcile Gate 02 recovery and current branch/tree | Known outstanding recovery work |
| P2 | AMRHZ-AI-13 | Reconcile NXT-01 to NXT-02D evidence | Native runtime compatibility remains unresolved in prior checkpoint |
| P3 | AP1-WEB-Console | Audit open PRs, CI, security boundaries and deployment topology | Avoid confusing documentation completion with production readiness |
| P4 | APP1 / Lovable | Revalidate demo/live boundary and MCP integration evidence | Prior checkpoint is partial |
| P5 | CORE / governance | Map canonical governance and architecture references | Reduce duplicated or conflicting project guidance |
| P6 | Termux Local Lab | Refresh device/toolchain baseline | Historical environment details can become stale |

Priorities are provisional and may change when fresh evidence reveals a blocking dependency or higher-risk issue.

## 8. Status vocabulary

- **VERIFIED:** supported by current, inspectable evidence.
- **PARTIAL:** some requirements are evidenced, but acceptance criteria remain incomplete.
- **UNKNOWN:** insufficient current evidence.
- **BLOCKED:** a dependency, permission, environment or unresolved issue prevents progress.
- **HOLD:** intentionally paused pending a decision or authorization.
- **FAILED:** a reproducible test or acceptance criterion did not pass.

Do not use percentages unless they are calculated from explicit, tracked acceptance criteria.

## 9. Operational limitations

- This document is a manually updated registry, not a live dashboard.
- GPT does not continue executing between conversations unless a separately configured automation or agent feature is available and explicitly set up.
- Repository access is limited to the connected GitHub integration and its granted permissions.
- Device-side Termux commands must be run in the user's environment unless an authorized execution bridge exists.
- A PR is not a merge; a merge is not a deployment; a successful deployment is not proof of all runtime requirements.
- No secrets, tokens, private contact details or sensitive credentials belong in this registry.

## 10. Next checkpoint

**Checkpoint ID:** AMRHZ-MPR-001  
**Milestone:** Initial portfolio discovery and evidence registry drafted  
**Evidence date:** 2026-11-29  
**Next task:** Reconcile AP1-ONE repository and Gate 02 recovery against current GitHub state, then update this registry with verified file/test evidence.
