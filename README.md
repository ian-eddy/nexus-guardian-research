# Nexus Guardian: a local, recommend-only security decision-support prototype

## Executive summary

- **Purpose:** a research prototype exploring how a defensive cybersecurity assistant can gather evidence, reason about it and make recommendations while holding no authority to act. Organising principle: "intelligence does not imply authority".
- **Status:** Research prototype. Local only, not deployed. Scope: LOCAL · SYNTHETIC · READ-ONLY · RECOMMEND ONLY.
- **Stack:** Python · provider-neutral repository (in-memory and local PostgreSQL) · standard-library WSGI console · deterministic fixture reasoning (no external model).
- **Verified accomplishments:**
  - 13 missions delivered between 16 and 28 September 2026, from a read-only foundation to a nine-view, read-only security console.
  - 300 automated tests passing offline (28 September 2026).
  - 19 independent AI-agent review documents; most reviewed missions had defects that review caught and their own tests had missed, and each was fixed.
  - A traceable, replayable evidence chain from source to finding, with model-style output stored as an unverified claim.
- **My responsibilities:** mission program design, safety boundaries, acceptance criteria and stage-by-stage approval; I ran the PostgreSQL verification myself.
- **Method:** human-directed, AI-assisted software engineering. AI coding agents, including OpenAI Codex, did most of the implementation, and separate AI review agents worked in distinct reviewer lanes.

```mermaid
flowchart LR
    E[Synthetic evidence] --> A[Role-separated analysis]
    A --> R[Fixture reasoning]
    R --> C[CLAIM, execution denied]
    C --> H[Human decision]
```

## Overview

Nexus Guardian is a research and development prototype that explores how a defensive cybersecurity assistant can gather evidence, reason about it and make recommendations without being given the power to act. It runs entirely on one machine, works only on synthetic or owner-provided, unverified data, and its organising principle is "intelligence does not imply authority".

Status: Research prototype. Local only, not deployed. Scope: LOCAL · SYNTHETIC · READ-ONLY · RECOMMEND ONLY.

## Research questions

Guardian is an internal research prototype, not a product. It was built to answer design questions that matter before any AI system is trusted near real security infrastructure:

1. **Can reasoning be separated from authority?** Can a system produce useful analysis while having no execution capability?
2. **Can model-style output be contained?** If a reasoning component says something confidently, how do you stop that statement from being treated as fact or as permission?
3. **Can evidence lineage be made traceable and replayable?** Can every finding be traced back through normalised observations to its source, and replayed deterministically?
4. **Can adversarial validation be bounded?** Can red/blue/purple-style validation run against finite, in-memory fixtures with explicit engagement contracts and no network or shell execution?
5. **Does independent review catch what tests miss?** Does a separate reviewer find defects that the implementer's own passing tests do not?

## My role

I designed the mission program, set the product vision consolidated in the master specification, defined the safety boundaries, set acceptance criteria and held approval authority: owner review gated each program stage. When the agent sandbox could not reach a local database, I ran the real PostgreSQL verification myself. Topics from my cybersecurity coursework and research (authorization flaws, event correlation, packet and flow analysis, detection tuning, threat hunting and recovery) shaped the design.

The build process, with separate implementer and reviewer lanes, is the genuinely multi-agent part of the project.

## Technology stack

| Layer | Technology | Status |
|---|---|---|
| Language | Python package | Local |
| Domain model | Role-separated agent contracts for evidence, detection, hunting, research, adversarial validation, recovery and decisions | Local; several partially implemented |
| Persistence | Provider-neutral repository interface; in-memory reference store and local PostgreSQL store; versioned migrations | Local |
| Reasoning | Deterministic local fixture provider, or "unavailable" mode; no external model | Local; live model evaluation is future work |
| Interface | Standard-library WSGI console, loopback only, read-only | Local |
| Data | Synthetic records, plus an owner-provided inventory held as unverified | Local |
| Testing | Automated offline suite; separate PostgreSQL-dependent tests | Local |

## Architecture

Guardian is organised in layers. Evidence flows upward to analysis and reasoning. Nothing flows across the authority boundary into an executor, because no executor exists.

```mermaid
flowchart TB
    subgraph Data["Data layer (synthetic or owner-provided, unverified)"]
        SRC[Synthetic sources and inventory records]
        REPO[(Repository: in-memory or local PostgreSQL<br/>append-only revisions)]
    end

    subgraph Analysis["Analysis layer: role-separated agent contracts"]
        DEF[Defensive analysis<br/>evidence, correlation, detection library]
        PUR[Adversarial validation 'Purple'<br/>bounded synthetic fixtures]
        RES[Research intelligence<br/>source-bound claims]
        REC[Recovery readiness<br/>synthetic drills]
    end

    subgraph Reasoning["Reasoning layer"]
        GW[Reasoning gateway<br/>deterministic fixture or unavailable]
        ENV[Decision envelope<br/>output stored as CLAIM]
    end

    subgraph Review["Human review layer"]
        CON[Read-only local console<br/>GET/HEAD only, no action controls]
        HUM[Human owner<br/>reviews and decides]
    end

    SRC --> REPO --> DEF & PUR & RES & REC
    DEF & PUR & RES & REC --> GW --> ENV --> CON --> HUM

    HUM -.-x|AUTHORITY BOUNDARY<br/>no executor, no credentials,<br/>no network collection| EXT[Real systems]
```

The second diagram shows how a piece of evidence becomes a recommendation, and where a human has to step in.

```mermaid
flowchart LR
    E[Source evidence<br/>attributed, synthetic] --> O[Normalised observation]
    O --> L[Lineage record]
    L --> D[Detection evaluation]
    D --> F[Finding]
    F --> R[Reasoning component]
    R --> C["CLAIM<br/>(unverified, execution denied)"]
    C --> H{Human decision}
    H -->|accept| REC[Recorded recommendation]
    H -->|reject| ARC[Recorded rejection]
    C -.-x|no executor exists| ACT[Automated action]
```

### What "agents" means here

In the product, Guardian's "agents" are deterministic, role-separated agent contracts written in Python: Red, Blue and Purple validation functions and reasoning roles such as triage, correlation, explanation, hunting, research and recovery, each with its own contract and behavioural allow-list baseline. They are not autonomous AI agents defending systems. The multi-agent work happened in the build process, where implementer and reviewer agents worked in separate lanes.

## Key engineering decisions

**1. No external model; reasoning is a fixture.**
Decision: the reasoning layer accepts only a deterministic local fixture provider or an "unavailable" mode.
Why: it isolates the question of authority from the question of model quality, and makes every run reproducible offline.
Trade-off: the prototype does not show real model reasoning quality; live model evaluation is deferred to future work.

**2. Model-style output is a claim, not a command.**
Decision: everything a reasoning component produces is stored as an unverified `CLAIM` inside a decision envelope, and the envelope denies execution.
Why: confident output should not turn into fact or permission by accident.
Trade-off: every useful conclusion needs a human decision before it becomes a recommendation.

**3. Authority is absent, not just switched off.**
Decision: the codebase contains no provider integration, credential use, network collection, verification authority or action executor.
Why: a disabled capability can be re-enabled by a configuration mistake; a missing one would need new code.
Trade-off: Guardian has no response capability; it advises only.

**4. Real data is not accepted as verified.**
Decision: owner-provided records are held as "provided, not verified" or "needs verification", and loading evidence already marked verified is rejected.
Why: the system should not vouch for facts it has no way to check.
Trade-off: the register remains a list of open questions until a human confirms each item outside the tool.

**5. Provider-neutral, append-only persistence.**
Decision: a repository interface with in-memory and local PostgreSQL stores, append-only revisions, review provenance and deterministic JSON export.
Why: changes are recorded as new revisions rather than overwriting history, and the same tests run against both stores.
Trade-off: more schema and migration work than a single mutable table.

**6. Small, reviewed missions.**
Decision: the work was split into 13 numbered missions (plus a hardening pass), each with a report and, for most, an independent review.
Why: small scopes make review meaningful and make it possible to stop safely.
Trade-off: slower than building everything at once, and some capabilities remain partially implemented.

## Challenges and how they were resolved

**Passing tests did not mean correct code.** Most independently reviewed missions had defects that review found and the mission's own passing tests had missed. These included evidence-lineage, data-integrity, export and migration-upgrade defects; each was fixed before the mission closed. The lesson I took forward: demand independent evidence, not a green test run.

**Sandboxed agents could not reach a database or commit.** The agent sandbox blocked local database connections, so I ran the PostgreSQL verification myself (264/264, owner-reported). Missions 006–012 were built in an overnight program whose sandbox also blocked git commits; the work was committed afterwards as a single later commit.

**Keeping reviewers independent.** In the overnight program, when a reviewer wrote a component, that component was reassigned to a different lane for review.

**Adversarial validation without real attacks.** The adversarial ("Purple") lab uses explicit engagement contracts, a small set of in-memory fixtures, a single fixed fixture target and revocation, with no network or shell execution. It passed a mandatory safety review for bounded, synthetic, local execution.

## Security and privacy

- **Scope boundary:** local, synthetic, read-only, recommend-only; no live company systems, external models or production services are connected.
- **No authority:** no credentials, network collection or action executor.
- **Contained reasoning:** model-style output is an unverified claim with execution denied.
- **Read-only console:** loopback only, GET/HEAD requests only, a route allowlist, a Content Security Policy, no action controls, and zero external requests during browser verification.
- **Hardened input handling:** stricter parsing, duplicate detection, input bounds and safe error messages, added after four adversarial review workstreams.
- **Synthetic marking:** platform records carry a synthetic marker, and synthetic and real data are kept separate.
- **Backup:** an encrypted off-device backup of the project was restore-tested in October 2026.
- **Known limits, stated plainly:** not multi-user; identities and evidence integrity are not authenticated.

## Testing and quality assurance

| Date | Result | Scope | Label |
|---|---|---|---|
| 2026-09-16 | 14 passed | Mission 001 | LOCAL |
| 2026-09-17 | 55 passed | After adversarial hardening | LOCAL |
| 2026-09-22 | 152 passed offline; 154 with local PostgreSQL | Through Mission 005 | LOCAL |
| 2026-09-23 | 260 passed offline | Through Mission 012 | LOCAL |
| 2026-09-24 | 264/264 with local PostgreSQL (owner-reported) | Pre-Mission 013 checkpoint | LOCAL |
| **2026-09-28** | **300 passed offline** | **Full current suite** | **LOCAL** |

The current figure is **300 automated tests passing offline (September 28, 2026)**; four PostgreSQL-dependent tests are not run offline. A full run including PostgreSQL after Mission 013 has not been recorded.

**Independent review:** 19 review documents, written by separate AI review agents, not human reviewers. They cover the hardening workstreams, mission-specific reviews and three program-level reviews (architecture and authority, persistence and isolation, lab, recovery and tests). The program closed with no unresolved important or blocking findings. Missions 001 and 013 had no independent review; Mission 013 was self-reviewed by its implementing agent.

## Deployment and infrastructure

None. Guardian runs locally on a single developer machine with a loopback-only console and an optional local PostgreSQL database. It has not been deployed, and it is not multi-user.

## Verified results

- 13 missions delivered between September 16 and September 28, 2026, from a read-only foundation to a nine-view security console.
- 300 automated tests passing offline (September 28, 2026).
- 19 independent AI-agent review documents; most reviewed missions had defects that review caught and tests had missed, and each was fixed.
- A traceable evidence chain from source to finding with deterministic replay.
- A detection library with a versioned lifecycle (proposed, testing, validated, approved), positive and negative replay, and a rule that any tuning removes approval.
- A read-only console with nine views (overview, findings, detection library, evidence and correlation, threat hunting, research intelligence, Purple lab, recovery, assets and baselines), browser-verified at desktop widths.

## Current status

| Area | Status |
|---|---|
| Foundation, asset register, platform contracts, evidence lineage, persistence, detection library, adversarial lab, console | Implemented and tested (local, synthetic) |
| Sensor observation, threat hunting, research intelligence, recovery drills, reasoning envelopes | Partially implemented (local, synthetic) |
| Conversational interface, case management, long-duration correlation, automation workers, live telemetry, cyber range, live model evaluation | Design only |

The project is an internal research prototype, not a production security product.

## What's next

- An independent review of the Mission 013 console.
- A recorded full test run including PostgreSQL.
- Evaluation of a live reasoning model behind the same claim-only boundary.
- Case management and a conversational interface (design only today).
- Accessibility review and checks beyond desktop widths.
