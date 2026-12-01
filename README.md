<p align="center"><img src="assets/hero.svg" alt="DevKernel: governed engineering lifecycle for AI coding agents" width="100%"/></p>

<p align="center">
  <a href="https://alefm20.github.io/devkernel-architecture/"><b>▶ Interactive architecture explorer</b></a> ·
  <a href="#lifecycle">Lifecycle</a> ·
  <a href="#governance">Governance</a> ·
  <a href="#project-knowledge-graph">Knowledge Graph</a> ·
  <a href="#verification">Verification</a>
</p>

# DevKernel: architecture & governance

**DevKernel** is an engineering control system for AI coding agents (built on Claude Code). It turns an agent that "just writes code" into one that follows an engineering lifecycle: it classifies the request, reads the real code, asks what is missing, plans, **stops until a human approves**, then implements and verifies. All of this is **enforced by hooks**, not just suggested in prompts.

> The source code is private. This repository documents its architecture, its governance model and the engineering behind it.

| | |
|---|---|
| **Skills** | 1 router + 18 work-type skills + 9 domain skills |
| **Subagents** | `implementer` and `reviewer` (one slice each, clean-context review) |
| **Hook events** | SessionStart · UserPromptSubmit · SubagentStart · PreToolUse · PostToolUse |
| **Gate rules** | R0–R9: deny / ask policies, editable as JSON |
| **Approvals** | HMAC-SHA256 signed, stored outside the project, with expiry, bound to a plan fingerprint |
| **Memory** | Project Knowledge Graph with per-stack extractors (Next.js, React, Node, Laravel, Python, Postgres) |
| **Tests** | 10+ suites: classifier, gate, approvals, triage, end-to-end hook flow, KG, indexer (~14 stacks), behavior & pressure evals |

---

## Why

Coding agents are now good enough to plan and execute multi-file changes. The hard problem is no longer *generating* code. It is keeping autonomous execution **consistent, verifiable, safe and aligned with the architecture**. Prompts alone do not guarantee any of that, because a model can ignore an instruction. DevKernel puts the critical rules in code that runs **outside the model**.

## System architecture

```mermaid
flowchart LR
    U([Person]) -->|message| UPS[UserPromptSubmit hook<br/>classifier + approval channel]
    UPS -->|route: type × domain<br/>project state| A{{Agent}}
    UPS -. "signs 'aprobar plan'" .-> AP[(Approvals<br/>~/.config · HMAC)]
    A --> R[Router skill]
    R --> M[Work-type skill<br/>bug · feature · refactor · migration…]
    R --> D[Domain skills<br/>api · db · frontend · security…]
    A <-->|context · locate · impact| KG[(Project<br/>Knowledge Graph)]
    A -->|tool call| G[PreToolUse gate<br/>R0–R9]
    G -->|reads| AP
    G -->|allow| T[Tools: Edit · Bash · …]
    G -->|deny / ask| U
    T --> F[PostToolUse<br/>freshness tracker] --> KG
    A -->|slices| SA[Subagents<br/>implementer → reviewer]
    G --> L[(audit.log)]
```

<a id="lifecycle"></a>
## The engineering lifecycle (F0–F8)

```mermaid
flowchart TD
    F0[F0 · Classify<br/>type × domain, no tools] --> F1[F1 · Knowledge<br/>query Project KG]
    F1 --> F2[F2 · Real code<br/>facts with file:line]
    F2 --> F3[F3 · Brief & questions<br/>ask only what code can't answer]
    F3 --> F4[F4 · Diagnosis / design<br/>CONFIRMED vs HYPOTHESIS]
    F4 --> F5[F5 · Impact<br/>card per shared piece]
    F5 --> F6[F6 · Plan → STOP]
    F6 -->|"person: aprobar plan"| F7[F7 · Implement & verify<br/>slice by slice: test · build · lint]
    F6 -.->|no approval| X[[Gate blocks code writes]]
    F7 --> F8[F8 · Close<br/>update KG · DoD · aprobar cierre]
    style F6 fill:#3b1d3f,stroke:#f472b6,color:#fff
    style X fill:#3a1010,stroke:#ef4444,color:#fff
```

**Ceremony scales with the task.** Complexity is *measured* from the KG and the code, not guessed from the wording. Risk is set by *what* is touched. The two are independent axes:

| Level | Scope | Path |
|---|---|---|
| MICRO | 1–2 files, no logic | Fast Path (person-activated, capped) |
| SMALL | 1–2 files, one shared piece | Short plan + approval |
| MEDIUM | 3–5 files or 2 layers | Type flow, short plan |
| LARGE | 6+ files, 3+ layers | Full flow: spec / design / plan / slice / close approvals |
| CRITICAL risk | secrets, production, payments, irreversible | Always the full flow |

If a task turns out larger than it looked, it **moves up a level**. Splitting it into micro-changes to skip the plan is not allowed.

<a id="governance"></a>
## Governance model

### Only the person approves

```mermaid
sequenceDiagram
    actor P as Person
    participant H as Prompt hook
    participant S as Signed store (outside repo)
    participant A as Agent
    participant G as Gate (PreToolUse)
    A->>A: dkp propose plan (fingerprinted)
    A-->>P: Plan + "This plan covers: files, commands, deps, data, git"
    P->>H: "aprobar plan"  (must open the message)
    H->>S: HMAC-signed entry · project-bound · expires 12h
    A->>G: Edit src/…
    G->>S: valid approval for this plan fingerprint?
    S-->>G: yes
    G-->>A: allow (+ audit.log)
    Note over A,S: The agent cannot read or write the store (R0),<br/>cannot self-approve (R3), and subagents bypass the prompt hook.<br/>"ok" / "sí" / pasted text approve nothing.
```

| Phrase | Grants | Default validity |
|---|---|---|
| `aprobar spec` | Greenfield specification | until revoked |
| `aprobar diseño` | Diagnosis / design (F4) | until revoked |
| `aprobar plan` | The plan **and what it covers** | 12 h |
| `aprobar slice` | One F7 checkpoint | 12 h |
| `aprobar cierre` | Merge, push or PR | 2 h |
| `activar fast-path` | Capped LOW-risk edits without a plan | 8 h |
| `revocar …` / `detener …` | Kill switches | — |

If the plan changes after approval, the fingerprint no longer matches and the approval stops being valid.

### Gate policy (PreToolUse)

| Rule | Protects against | Decision |
|---|---|---|
| R0 | Touching the approval channel | deny |
| R1 | Reading or copying secrets (`.env`, keys, cloud credentials) | ask |
| R2 | Destructive or out-of-repo commands (force push, `reset --hard`, DB drops, `curl \| sh`, publish, infra apply) | ask |
| R3 | Agent self-registering approvals | deny |
| R4 | Hand-editing KG derived state | deny / ask |
| R5 | Scaffolding a greenfield project without an approved spec | deny |
| R6 | Writing project code (incl. deps, CI, Docker, migrations) without an approved plan | deny |
| R7 | Security-testing skill outside an explicit, localhost-only activation | deny |
| R8 | Implementing on the deep path without loading a work-type skill | ask |
| R9 | Blind repo-wide search in a project without an indexed KG | ask |

The policy lives in JSON, so it can be tuned without touching code. Every `ask` and `deny` is written to a rotating audit log, with secrets redacted.

<a id="project-knowledge-graph"></a>
## Project Knowledge Graph

The agent's memory across sessions. **Before searching the code, the agent asks the graph.**

```mermaid
graph LR
    subgraph Sources
      C[Code] --> SC[dkp scan<br/>stack packs]
      DOC[Decisions · briefs] --> N
    end
    SC --> N[(Nodes<br/>markdown + YAML)]
    N --> IDX[index.md · graph.json · registry]
    IDX --> Q{{context · locate · feature<br/>impact · domain · cites}}
    Q --> AG[Agent F1/F5]
    E[PostToolUse: edited files] --> FR[dkp fresh<br/>drift detection]
    FR --> N
```

- **Epistemic status on every node.** Facts, inferences and proposals are kept apart, and a node cannot exist without a `derives_from` source. That stops assumptions from quietly becoming architecture.
- **Conflicts are first-class.** When two sources clash, a `conflict` node is created, and it only closes with `decided_by`.
- **Pluggable stack packs.** Extractors are installed only for the stacks that are decided or detected.
- **Zero-token indexing.** File location is done by a script, not by the model reading the repository.

## Team model

Built for 1–3 people per project. **Knowledge is shared through git. Authority stays personal to each machine.**

| Shared (versioned) | Local to each person |
|---|---|
| KG nodes, index, graph, tools | Signed approvals and audit log |
| Skills, hooks, team policy | Session state and task briefs |

An approval never travels to another person's machine.

<a id="verification"></a>
## Verification

DevKernel is tested like software, not like a prompt:

- **Unit:** classifier routing, gate rules, approval signing and expiry, triage.
- **Integration:** real hooks in sequence (session → message → edit), freshness hook.
- **Knowledge graph:** schema extraction (SQL, Laravel, Prisma), endpoints, indexer across ~14 stacks.
- **Behavior evals:** routing evals, retrieval evals, and *pressure tests* that check the agent still holds the rules when the user pushes it to skip them.
- **Lint:** a strict skill linter for every skill.

## Design principles

1. **Enforce in code what must not fail.** Prompts guide; hooks guarantee.
2. **Evidence over claims.** Every statement needs a `file:line`, or else it is marked HYPOTHESIS.
3. **Ask what only the person knows. Read what the code says.**
4. **Separate planning, authorization and execution.**
5. **Proportional ceremony.** A typo fix is not a migration.
6. **Honest limits.** The gate is a guardrail for a cooperative agent, not a sandbox against a hostile one, and the docs say so.

---

<p align="center"><sub>Designed and built by <a href="https://github.com/Alefm20">Alejandro Forcelledo</a> · AI Systems Engineer</sub></p>
