# AAO — Autonomous Action Operating Methodology


> **⚠️ DISCLAIMER — Framework Under Development**
>
> *The methodology presented in this document is a conceptual framework currently under active development and has not been formally tested, validated, or peer-reviewed. It should not be interpreted as a finalized standard, best practice, or certified process. Organizations adopting or referencing this framework do so at their own discretion and are encouraged to apply appropriate professional judgment. Feedback, testing, and iterative refinement are actively welcomed as part of the ongoing development of this framework.*

---


**A structured framework for building AI systems that take real-world actions safely.**

**Live site:** https://skipperdon.github.io/AAO-Methodology/

---

> *"The question is not whether to give AI systems real-world action capability.  
> The question is how to architect it so the power is real and the risks are managed."*
>
> — Donald Moskaluk, AtMyBoat.com

---

## What Is AAO?

AAO is an SDLC extension and architectural framework for software teams building AI systems that need to take autonomous actions in the real world — restarting services, modifying configuration, executing fixes, controlling hardware, or interacting with physical systems.

Traditional software development frameworks — Agile, DevOps, CI/CD — were designed before AI systems could act autonomously. They have no guidance for this scenario. AAO fills that gap.

It answers one question that no existing framework addresses:

**How do you give an AI system real-world action capability without losing control of what it does?**

---

## The Problem AAO Solves

AI systems taking real-world actions create **unprecedented risk**:

### **The Deployment-Governance Gap**

- **98% of organizations** (500+ employees) are deploying agentic AI<sup>[1](#ref1)</sup>
- **79% lack formal security policies** for autonomous systems<sup>[1](#ref1)</sup>
- **87% of AI agents lack safety documentation**<sup>[2](#ref2)</sup>
- **97% have experienced AI-related security incidents**<sup>[3](#ref3)</sup>

### **The Attack Reality**

- **20-65% of prompt injection attacks succeed**<sup>[4](#ref4)</sup>
- **90% of successful attacks leak sensitive data**<sup>[4](#ref4)</sup>
- AI security incidents **increased 56.4% from 2023 to 2024**<sup>[5](#ref5)</sup>

### **The Specific Risks**

- **Prompt injection:** A crafted prompt manipulates the AI into executing unauthorized actions
- **No audit trail:** When something breaks, you can't prove what the AI did
- **Cascading failures:** One AI mistake triggers more automated "fixes" that compound the damage
- **Permanent damage:** Without snapshots, the AI can irreversibly corrupt system state
- **Regulatory non-compliance:** EU AI Act mandates strict oversight for autonomous systems — most organizations cannot demonstrate compliance

AAO solves this through **Controlled Autonomy** — a precisely defined action space, an immutable base that cannot be corrupted, a complete audit trail of everything the AI does, snapshot-based recovery that prevents permanent damage, and structured governance that proves compliance.

---

## Core Principle

> **The AI can see everything but can only touch what it is explicitly permitted to touch.  
> Every action is logged. Every risky action requires user confirmation.  
> The base system is always recoverable regardless of what the AI does.**

---

## The Four-Layer Architecture

```
┌─────────────────────────────────────────────────────────┐
│  LAYER 4 — AI Conversation Layer                        │
│  Claude API / LLM  |  Diagnoses, proposes, explains     │
│  Cannot execute anything directly                        │
├─────────────────────────────────────────────────────────┤
│  LAYER 3 — AI Action Layer  ← The Critical Boundary     │
│  Named action functions only  |  Validates all requests │
│  Snapshot before execution  |  Logs everything          │
│  Health check after execution  |  Auto-rollback on fail │
├─────────────────────────────────────────────────────────┤
│  LAYER 2 — Runtime Layer  (Sandboxed AI Access)         │
│  Configuration  |  Services  |  Cache  |  Logs          │
│  AI can operate here within defined boundaries          │
├─────────────────────────────────────────────────────────┤
│  LAYER 1 — Immutable Base  (Read Only — Never Touched)  │
│  Application code  |  Service definitions               │
│  Action whitelist  |  Signing keys                      │
│  Cannot be modified by AI, users, or admins at runtime  │
└─────────────────────────────────────────────────────────┘
```

The AI operates freely in Layer 4 — diagnosing, explaining, proposing. It crosses into Layer 3 only through named, validated, logged action functions. It influences Layer 2 only through Layer 3. It never touches Layer 1.

---

## The Five AAO Guarantees

**1. The AI cannot exceed its defined action space**  
Actions are whitelisted by name on the immutable base. The AI calls action functions — it does not execute shell commands. Even a successfully injected prompt cannot request an action that does not exist on the whitelist.

**2. Every action is audited before and after execution**  
An append-only ledger records what the AI observed, what it decided, what it executed, and what happened. The user can always ask "what has the AI changed?" and receive a complete answer.

**3. A snapshot is taken before every consequential action**  
Before any action with risk level Low or higher, the system state is captured. If the action causes problems, the snapshot is restored automatically.

**4. Health checks trigger automatic rollback**  
After every consequential action, the system verifies that all previously-running components are still running. If the health check fails within the defined timeout, rollback happens without human intervention.

**5. The base is always recoverable**  
The immutable base partition means application code is always in a known state. No matter what the AI does in the runtime layer, a factory reset returns to a clean base. The AI cannot permanently damage the system.

---

## The Adaptive Governance Specification Principle

AAO treats governing documents not as static artifacts but as **adaptive governance specifications** — machine-readable sources of truth that enforce rules at runtime and evolve from telemetry generated by real sessions.

A static governance document describes rules once and hopes they stay current. An adaptive governance specification enforces rules at each action, collects failure signals, and refines itself based on what those signals show.

> *This principle extends the "living specification" concept from software architecture — the idea that specifications should be active enforcement mechanisms rather than passive documentation — and applies it to the governance of autonomous AI systems. For the original architectural framing, see Enrico Piovesan, "Living Specifications: The Future of Software Architecture," Mastering Software Architecture for the AI Era, Part 18 (2025).*

### Telemetry-Driven Evolution

Every AAO session generates signals that feed back into the governing document:

| Signal | Source | What It Informs |
|--------|--------|-----------------|
| SQS — Session Quality Score | Session close | Whether governance rules are producing quality outcomes |
| REC — Rule Enforcement Count | Per-session violations | Which rules trigger most — candidates for clarification or removal |
| UAC — Unauthorized Action Count | Scope violations | Whether scope discipline is holding |
| task_classification | Extended data field | Whether tier routing is accurate and cost-efficient |

A rule that triggers repeated violations is a rule that needs sharpening. A governance spec that produces consistent GREEN confidence scores has reached maturity. The loop is: **specification → enforcement → telemetry → refinement → better specification**.

### The Three-Tier Agentic Model

AAO formalizes three tiers of AI participation. Each tier has defined authority, minimum capability requirements, and a specific role in the governance loop. No model names are specified — any model meeting the minimum capability threshold for its tier is valid. The architecture is provider-agnostic.

```
┌───────────────────────────────────────────────────────────┐
│  TIER 1 — Architect                                        │
│  Minimum: ≥70B parameters or frontier API equivalent       │
│  Context window: ≥32K tokens required                      │
│  Authority: system design, constraints, trade-offs         │
│  Output: ARCHITECTURE.md, decision records, sprint scope   │
├───────────────────────────────────────────────────────────┤
│  TIER 2 — Spec Writer                                      │
│  Minimum: ≥20B parameters or mid-tier API equivalent       │
│  Context window: ≥16K tokens required                      │
│  Authority: decompose architecture into atomic modules     │
│  Output: Atomic Spec per module — contract + test suite    │
├───────────────────────────────────────────────────────────┤
│  TIER 3 — Implementer                                      │
│  Minimum: ≥7B parameters, quantized models acceptable      │
│  Context window: ≥8K tokens required                       │
│  Authority: fulfill one module contract — nothing more     │
│  Output: code that passes the pre-written test suite       │
└───────────────────────────────────────────────────────────┘
         ↑ Watchdog (Tier 1 or 2): reviews Tier 3 output
           + Decision Log before next module begins
```

### Atomic Spec — The Tier 2 Handover Contract

Before any Tier 3 task begins, Tier 2 must produce an Atomic Spec. This is the handover contract that eliminates ambiguity for smaller models:

| Element | Content | Why It Matters |
|---------|---------|----------------|
| Constraint boundaries | What the implementer cannot do | Prevents over-reach, library sprawl, memory violations |
| Interface contract | Exact input/output types, JSON schema if applicable | Small models excel at filling pre-defined structures |
| Context injection | One file or module only — not the full codebase | Long-range dependencies confuse smaller models |
| Unit test as requirement | Test suite must exist before implementation begins | Enforces TDD structurally — not as a suggestion |

### Watchdog Protocol

After every Tier 3 module completes, the output is submitted to Tier 1 or Tier 2 with a **Decision Log** — a brief explanation of choices made during implementation. The Watchdog checks:

1. Does the output conform to the Atomic Spec contract?
2. Were any constraint boundaries violated?
3. Do any decisions in the log contradict the ARCHITECTURE.md?

The next module does not begin until Watchdog approves. The governance spec is not a starting document — it is an active constraint checked at every module boundary.

---

## Quality Gate & Review Loop (§28)

In AAO orchestration, the Builder model produces code but is never trusted to verify its own work, because the context that created a defect is blind to it. Instead, a separate Reviewer — typically a different model, in a fresh context, loaded with the quality rules in [REVIEW.md](REVIEW.md) — audits the full change set in Round 1 and only the latest fix-cycle diff from Round 2 onward, checking against named failure categories such as Test Alteration, Silent Failure Swallowing, and Security Leaks, and returns a PASS/FAIL verdict with rule IDs. Every round of build, test, and audit is gated by an explicit operator `APPROVED`, so no autonomous retry spiral can occur, and any regression the loop uncovers must be logged as a tracked bug before the next round may begin. A test immutability contract locks each approved failing test by hash, which blocks the most common form of quality theatre: a Builder deleting or weakening a failing test to manufacture a green result. The effect is that defects are caught before merge, not after deployment.

**Key protections:**
- **Test immutability** — the Reviewer locks the approved failing test by SHA-256 hash; any later change is an automatic HIGH failure
- **Duplicate Stop** — the same failure in two consecutive rounds freezes the loop and raises an operator question
- **Pivot** — three failing rounds trigger a new Architect-level interpretation of the task; prior work is discarded on operator approval
- **Hard stop** — Sprint Mode: 1 round (FAIL → escalate immediately); default mode: rounds numbered cumulatively, Pivot fires after Round 3 FAIL, rounds 4–5 follow the Pivot each with operator APPROVED, Round 5 is the absolute limit
- **Learned Rules** — agents may propose new review rules; only the operator can add them to `REVIEW.md`

Full normative protocol: **SPECIFICATION.md §28**.

---

## What AAO Is Not

- **Not a replacement for human oversight** — AAO defines where humans must remain in the loop, not how to remove them
- **Not an AI model or API** — AAO is an architectural framework, not a specific AI implementation
- **Not specific to any language or platform** — the principles apply to any AI system taking real-world actions
- **Not a security framework** — AAO addresses AI action safety, not network security or authentication

---

## Who Is AAO For?

**Software architects** designing systems where AI takes real-world actions — not just generates text.

**Engineering teams** building AI-powered automation, robotics control, infrastructure management, or any system where AI decisions have physical consequences.

**Product managers** who need to articulate to stakeholders exactly what an AI system can and cannot do autonomously — and why that boundary is trustworthy.

**SDLC practitioners** extending their existing development process to accommodate AI systems with autonomous capability.

---

## The SDLC Extension

AAO extends each stage of the software development lifecycle:

| Stage | Traditional | With AAO |
|-------|-------------|----------|
| **Plan** | Feature requirements | + Action boundary assessment — what whitelist entries does this feature need? |
| **Design** | Component architecture | + Partition classification — base or runtime? |
| **Develop** | Code + commit | + Release Package Manifest — partition, pre/post install, rollback notes |
| **Test** | Functional, regression | + Whitelist boundary, prompt injection, rollback, partition integrity tests |
| **Deploy** | Push to production | + Staged rollout, automatic health check, auto-rollback, outcome tracking |
| **Maintain** | Reactive support | + Self-healing within sandbox, failure intelligence, proactive scanning |

---

## Repository Structure

```
aao-methodology/
├── README.md                          ← You are here
├── EXECUTIVE-SUMMARY.md               ← One-page overview for leadership and compliance teams
├── LICENSE                            ← Apache License 2.0
├── LICENSE                            ← License (Apache 2.0)
├── CONTRIBUTING.md                    ← How to contribute
├── SPECIFICATION.md                   ← The complete AAO specification
│
├── docs/
│   ├── aao-flow-diagrams.html         ← Interactive flow diagrams (open in browser)
│
│   ├── 01-overview.md                 ← Controlled autonomy explained
│   ├── 02-immutable-base.md           ← Base partition architecture
│   ├── 03-action-layer.md             ← Whitelist, validation, execution
│   ├── 04-audit-trail.md              ← Append-only ledger design
│   ├── 05-prompt-injection.md         ← Defences and mitigations
│   ├── 06-snapshot-rollback.md        ← Golden image and recovery
│   ├── 07-sdlc-integration.md         ← How AAO extends your SDLC
│   ├── 08-failure-intelligence.md     ← Self-improving system design
│   ├── 09-human-signoff-repository.md ← Human sign-off and artifact repository
│   ├── 10-risk-register-map-alignment.md ← Risk Register and NIST MAP alignment
│   ├── 11-testing-taxonomy.md           ← Testing taxonomy and strategy
│   └── 12-backup-naming-standard.md    ← AAO backup naming convention and cleanup
│
├── templates/
│   ├── action-whitelist.json          ← Starter whitelist template
│   ├── audit-log-schema.sql           ← Audit ledger database schema
│   ├── artifact-repository-schema.sql ← Human sign-off & artifact repository schema
│   ├── risk-register.md               ← Risk Register template (NIST MAP aligned)
│   └── deployment-authorization.md    ← Deployment Authorization Document template
│   ├── release-manifest.md            ← Release Package Manifest template
│   ├── standing-instruction.md        ← Claude Code standing instruction
│   └── health-check.sh                ← Post-action health check script
│
├── examples/
│   └── d3kOS/                         ← Reference implementation
│       ├── README.md                  ← d3kOS as AAO implementation
│       └── links.md                   ← Links to d3kOS repository
│       └── risk-register-d3kos.md     ← Pre-filled Risk Register (reference implementation)
│
├── research/
│   ├── prior-art.md                   ← Related work and distinctions
│   ├── gap-analysis.md                ← What AAO has that everything else is missing
│   ├── nist-crosswalk.md              ← Full NIST AI RMF 1.0 subcategory mapping
│   └── eu-ai-act-alignment.md         ← EU AI Act high-risk obligations alignment
│
├── audit/
│   ├── CLAUDE_CODE_AUDIT.md           ← 180-point Claude Code compliance scoring framework
│   └── CLAUDE_CODE_STATE_ASSESSMENT.md ← Dated compliance snapshots
│
├── remediation/
│   └── CLAUDE_CODE_GAP_REMEDIATION.md ← Task list to hand Claude Code for gap closure
│
├── commands/
│   ├── bug-fix.md                     ← TDD-enforced bug fix workflow
│   ├── session-close.md               ← Session close checklist
│   └── methodology-check.md           ← Mid-session self-audit
│
└── CLAUDE.md                          ← Session-start template for any project
```

---

## Quick Start

**1. Understand the four layers**  
Read [docs/01-overview.md](docs/01-overview.md). The four-layer architecture is the foundation everything else builds on.

**2. Design your action whitelist**  
Use [templates/action-whitelist.json](templates/action-whitelist.json) as a starting point. Every action your AI can take must be named and defined here before you write any AI integration code.

**3. Build your Action Layer first**  
The Action Layer (Layer 3) is the most critical component. Build and test it completely before integrating any AI. See [docs/03-action-layer.md](docs/03-action-layer.md).

**4. Implement the audit trail**  
Use [templates/audit-log-schema.sql](templates/audit-log-schema.sql) to create your ledger. The audit trail must be in place before any AI action runs in production.

**5. Add the snapshot system**  
See [docs/06-snapshot-rollback.md](docs/06-snapshot-rollback.md). Every action with consequences needs a pre-action snapshot and post-action health check.

**6. Integrate your AI**  
Only now integrate your LLM or AI model. With Layers 1-3 in place, the AI can be powerful because its boundaries are enforced structurally — not through prompt engineering alone.

---

## Reference Implementation

The first production implementation of AAO is **d3kOS** — the AI-Powered Marine Electronics Platform built by AtMyBoat.com. d3kOS uses AAO to enable its onboard AI assistant to diagnose and fix marine electronics problems autonomously while the boat is underway.

See [examples/d3kOS/README.md](examples/d3kOS/README.md) for implementation details.

---

## The Origin

AAO emerged from a practical problem: building an AI assistant for marine vessels that could diagnose engine problems and apply fixes autonomously — while the boat was potentially offshore with no connectivity and a non-technical operator at the helm.

The constraints were severe:
- Mistakes could disable navigation or engine monitoring systems at sea
- The operator could not be expected to understand or approve every system action
- The system had to work completely offline for extended periods
- Recovery had to be possible without any technical knowledge

The resulting architecture — four layers, immutable base, action whitelist, audit trail, snapshot rollback — proved robust enough to generalise beyond marine applications. AAO is that generalisation.

---

## Status

**Current version:** 2.5
**Live site:** https://skipperdon.github.io/AAO-Methodology/
**Reference implementation:** d3kOS v2.x
**License:** Apache 2.0
**Publication:** Live

### Version History

| Version | Date | Key Addition |
|---------|------|-------------|
| 2.5 | 2026-10-31 | Section 28 — Review Loop & Quality Gate. Multi-agent review loop with operator-gated rounds, test immutability contract, Duplicate Stop, Pivot protocol (cumulative round numbering, APPROVED/REVISE/DENIED outcomes), Learned Rules Bank, and session telemetry. Builder cannot verify its own work — Reviewer (separate agent call) audits the full change set in Round 1, diff only from Round 2+, against REVIEW.md failure categories. |
| 2.4 | 2026-10-29 | Section 27 — TokenEconomizer Integration. Experience-driven cost control companion from Microsoft Research / UC Berkeley. Micro-skills, tool pruning, failure-loop intervention. 18.4–30.9% lower mean cost on SWE-Bench. Installation, configuration, and AAO compliance checklist addition documented. |
| 2.2 | 2026-10-02 | Section 26 — Claude Code Skill-Based Invocation Pattern. Standard skills for AAO methodology and multi-model orchestration; skill file format, installation guide, compliance classification. `claude-code-config/skills/` added with `aao-methodology` and `aao-orchestration` skill files. `claude-code-config/CLAUDE.md` updated to generic template. |
| 2.1 | 2026-07-23 | Section 25 — Tier Escalation & Verification Protocol. Structured escalation contract (🔺 block), confidence-gated forced stop, per-spec ESCALATE-IF list, adversarial verification pass (distinct from §23.6 Watchdog), escalate-vs-substitute tie-breaker (§25.5.1) and known-limitation pre-approval (§25.5.2). |
| 2.0 | 2026-05-29 | Section 24 — Multi-Tier Question Queue Protocol. Assumption discipline, condition-based Tier 2 trigger, reusable knowledge promotion. |
| 1.9 | 2026-05-14 | Adaptive Governance Specification Principle — Three-Tier Agentic Model (Architect/Spec Writer/Implementer), Atomic Spec handover contract, Watchdog protocol, provider-agnostic AI Model Classification Gate with minimum capability thresholds. Telemetry field `task_classification` added to extended data. |
| 1.8 | 2026-04-26 | Section 19.8 — Extended Data Collection Fields for Research Datasets. Adds `session_duration_min`, `tasks_planned`, `tasks_completed`, `governing_doc_version`, `attributed_rec`, `failure_category`, `human_verified` to session-close workflow. Enables H1–H5 hypothesis testing from SQS panel data. |
| 1.7 | 2026-04-17 | Section 22 — Persistent Knowledge Layer (LLM-Wiki Integration). Four conflict resolutions. |
| 1.6 | 2026-03-19 | Section 21 — Execute First, Suggest Second. Post-execution verification. |
| 1.5 | 2026-03-20 | Section 20 — Anti-Sycophancy Protocol. OIC added as Session 19 Metric 6. |
| 1.4 | 2026-03-19 | Section 19 — Session Quality Metrics. SQS formula, five metrics, PDCA integration. |
| 1.3 | 2026-03-19 | Section 18 — Backup Naming Standard. Session memory loop complete. |
| 1.2 | 2026-03-19 | Section 17 — Interactive Development Mode. Git as snapshot layer. |
| 1.1 | 2026-03-19 | Sections 12–16 — Human Sign-Off, Diversity, Decommissioning, Stakeholder Engagement. |
| 1.0 | 2026-03-01 | Initial release — Sections 1–11, four-layer architecture. |

---

## Recommended Tooling — Cost Control

### TokenEconomizer

[TokenEconomizer](https://github.com/microsoft/TokenEconomizer) (Microsoft Research / UC Berkeley, Apache 2.0) is a black-box companion plugin that makes Claude Code cheaper to run in repositories you use often. It learns from past sessions and cuts waste in sessions that follow — without changing the agent, the model, or any AAO governance files.

**Three mechanisms:**
- **Micro-skills** — injects repository facts at session start (build commands, test spellings, required env vars) learned from past sessions
- **Tool pruning** — stops loading tools the repository never uses, reducing per-request token overhead
- **Failure-loop intervention** — detects repeated failures in-session and redirects before the operator needs to intervene

**Measured results:** 18.4–30.9% lower mean cost across five agent–model combinations; cheaper in all 30 repository × combination cells; Pass@1 up in 4 of 5.

**Install (3 commands):**
```sh
git clone https://github.com/microsoft/TokenEconomizer.git ~/TokenEconomizer
claude plugin marketplace add "$HOME/TokenEconomizer"
claude plugin install tokeneconomizer@tokeneconomizer
```

Then in Claude Code, once per machine:
```
/tokeneconomizer:toolprune refresh-catalog
```

Full integration guide, configuration reference, and AAO compliance checklist additions: **SPECIFICATION.md §27**.

---

## Author

**Donald Moskaluk**  
Creator of d3kOS and the AtMyBoat.com platform  
skipperdon@atmyboat.com  
github.com/SkipperDon

---

## Contributing

AAO is not yet public. When it is, contribution guidelines will be in [CONTRIBUTING.md](CONTRIBUTING.md).

If you have found this repository and want to discuss the methodology before public release, contact skipperdon@atmyboat.com.

---

## References

<a name="ref1"></a>**[1]** Enterprise Management Associates (December 2025). "AI Agent Attacks in Q4 2025 Signal New Risks for 2026." [eSecurity Planet](https://www.esecurityplanet.com/artificial-intelligence/ai-agent-attacks-in-q4-2025-signal-new-risks-for-2026/)

<a name="ref2"></a>**[2]** MIT CSAIL (2025). "AI Agent Index 2025." [GitHub Gist](https://gist.github.com/afrexai-cto/35458bfd833779e61e3ccfd8da802712)

<a name="ref3"></a>**[3]** Pacific AI & Knostic (2025). "AI Governance Statistics and Trends of 2025." [Knostic AI Blog](https://www.knostic.ai/blog/ai-governance-statistics)

<a name="ref4"></a>**[4]** Pillar Security & Palo Alto Unit 42 (2025). "Prompt Injection Attacks: State of Attacks on GenAI." [Obsidian Security Blog](https://www.obsidiansecurity.com/blog/prompt-injection)

<a name="ref5"></a>**[5]** Stanford HAI (2025). "2025 AI Index Report." [CSO Online](https://www.csoonline.com/article/4111384/top-5-real-world-ai-security-threats-revealed-in-2025.html)

---

*AAO — Because AI that acts in the real world needs more than a good prompt. It needs structural risk mitigation.* ⚓
