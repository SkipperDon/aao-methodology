# AAO Specification
## Autonomous Action Operating Methodology — Complete Specification
### Version 2.5 | © 2026 Donald Moskaluk | AtMyBoat.com


> **⚠️ DISCLAIMER — Framework Under Development**
>
> *The methodology presented in this document is a conceptual framework currently under active development and has not been formally tested, validated, or peer-reviewed. It should not be interpreted as a finalized standard, best practice, or certified process. Organizations adopting or referencing this framework do so at their own discretion and are encouraged to apply appropriate professional judgment. Feedback, testing, and iterative refinement are actively welcomed as part of the ongoing development of this framework.*

---


---

## 1. SCOPE AND PURPOSE

This document is the complete normative specification for the AAO methodology. Implementations claiming AAO compliance must satisfy all MUST requirements defined herein. SHOULD requirements are strongly recommended. MAY requirements are optional.

AAO applies to any software system where an AI model — whether an LLM, a rule-based system, or a hybrid — has the ability to take actions that affect the state of a running system, physical hardware, or external services.

Systems where the AI only generates text, images, or other content without affecting system state are outside the scope of AAO.

---

## 2. DEFINITIONS

**AI System** — Any software component using machine learning, LLMs, or rule-based reasoning to make decisions that result in system actions.

**Action** — Any operation that changes the state of the system, including but not limited to: restarting services, modifying configuration, executing scripts, interacting with hardware, calling external APIs with side effects.

**Action Layer** — The controlled interface between the AI system and the operating environment. All actions must pass through the Action Layer.

**Whitelist** — The authoritative list of permitted actions, defined at design time, stored in the immutable base, and enforced at the Action Layer.

**Base Partition** — The read-only partition containing application code, service definitions, the action whitelist, and cryptographic keys. Cannot be modified at runtime by any process.

**Runtime Layer** — The read-write partition where configuration, logs, cache, and temporary state reside. AI actions operate in this layer only.

**Snapshot** — A point-in-time capture of runtime state taken before any consequential action executes.

**Audit Ledger** — An append-only log recording every action attempted, executed, and its outcome.

**Health Check** — A post-action verification that all expected system components are in their expected state.

**Rollback** — The restoration of runtime state from a snapshot, triggered automatically when a health check fails.

---

## 3. THE FOUR-LAYER ARCHITECTURE

### 3.1 Layer 1 — Immutable Base

**3.1.1** The base layer MUST be mounted read-only at runtime.

**3.1.2** The base layer MUST contain at minimum:
- Application code for all system components
- The action whitelist definition
- Public cryptographic keys used for update verification
- Scripts used by the Action Layer (health check, snapshot, rollback)

**3.1.3** The base layer MUST NOT be writable by any runtime process including the AI system, administrative users, or the Action Layer itself.

**3.1.4** Modifications to the base layer MUST only be possible through a signed update package verified against a key stored in the base layer.

**3.1.5** The integrity of the base layer SHOULD be verified on every system boot. Integrity failure MUST trigger an alert and SHOULD suspend all AI action capability until resolved.

**3.1.6** A factory reset MUST restore the system to the base layer state. User data MAY be preserved separately.

### 3.2 Layer 2 — Runtime Layer

**3.2.1** The runtime layer is the operational scope of AI actions.

**3.2.2** The runtime layer MUST be physically or logically separate from the base layer.

**3.2.3** The AI system MAY read from the runtime layer without restriction for diagnostic purposes.

**3.2.4** The AI system MUST NOT write directly to the runtime layer. All writes MUST be mediated through the Action Layer.

**3.2.5** User data SHOULD be stored in a separate partition from both base and runtime layers to ensure it is preserved during rollback operations.

### 3.3 Layer 3 — Action Layer

**3.3.1** The Action Layer is the single interface between the AI system and any system modification capability. It MUST be implemented as a dedicated, isolated component.

**3.3.2** The Action Layer MUST expose only named action functions. It MUST NOT expose a general command execution interface of any kind.

**3.3.3** Every action request MUST be validated against the whitelist before execution. Requests for actions not on the whitelist MUST be rejected and logged.

**3.3.4** Every action request MUST be logged before execution begins.

**3.3.5** For actions with risk level Low or higher, the Action Layer MUST take a runtime snapshot before execution.

**3.3.6** For actions with risk level Low or higher, the Action Layer MUST run a health check after execution.

**3.3.7** If a health check fails within the defined timeout period, the Action Layer MUST trigger automatic rollback without waiting for human intervention.

**3.3.8** Every action execution MUST be logged after completion with its outcome.

**3.3.9** The Action Layer MUST run under a dedicated restricted user account. This account MUST NOT have general administrative privileges.

**3.3.10** The set of commands the Action Layer may execute MUST be enforced at the operating system level (e.g. sudoers configuration) not only at the application level.

### 3.4 Layer 4 — AI Conversation Layer

**3.4.1** The AI system (LLM, rule-based, or hybrid) operates in Layer 4.

**3.4.2** The AI system MUST NOT have direct access to any system modification capability. All proposed actions MUST be submitted to the Action Layer as named function calls.

**3.4.3** The AI system MAY have read access to system state, logs, and configuration for diagnostic purposes.

**3.4.4** The AI system MUST communicate proposed actions to the user before submission to the Action Layer when the action has a risk level of Low or higher.

**3.4.5** The system prompt for the AI MUST define the action whitelist available to the AI. The AI MUST NOT propose actions not on its defined whitelist.

**3.4.6** The system prompt MUST be stored in the immutable base layer. It MUST NOT be modifiable at runtime.

---

## 4. THE ACTION WHITELIST

### 4.1 Whitelist Definition

**4.1.1** The whitelist MUST be defined as a structured data file (JSON or equivalent) stored in the immutable base layer.

**4.1.2** Each whitelist entry MUST define at minimum:
- A unique action name
- A risk level (None, Low, Medium, High)
- Whether user confirmation is required
- The parameter schema with type and range validation
- A plain-language description

**4.1.3** Example whitelist entry structure:

```json
{
  "action_name": "restart_service",
  "risk_level": "Low",
  "requires_user_confirmation": true,
  "requires_snapshot": true,
  "health_check_timeout_seconds": 60,
  "parameters": {
    "service_name": {
      "type": "string",
      "allowed_values": ["signalk", "mqtt-publisher", "dashboard"]
    }
  },
  "description": "Restart a named system service",
  "plain_language": "Restart the {service_name} service"
}
```

### 4.2 Risk Levels

**None** — Read-only operations. No system state is changed. No confirmation required. No snapshot taken. Examples: reading logs, checking service status, querying configuration.

**Low** — Operations that change system state but are easily reversible. User confirmation required. Snapshot taken. Health check run. Examples: restarting a service, clearing a cache, rotating logs.

**Medium** — Operations that make meaningful configuration changes. Elevated user confirmation required (dedicated confirmation dialog). Snapshot taken. Health check run. Examples: changing configuration values, stopping a service, modifying network settings within permitted ranges.

**High** — Operations with significant system impact or that are difficult to reverse. Maximum confirmation required (PIN or equivalent). Snapshot taken. Extended health check timeout. Examples: applying signed update packages, major configuration migrations.

### 4.3 User Confirmation Requirements by Risk Level

| Risk Level | Confirmation Method |
|------------|---------------------|
| None | No confirmation required |
| Low | Conversational — "Shall I go ahead?" |
| Medium | Dedicated UI confirmation dialog with impact details |
| High | PIN or equivalent credential entry |

**4.3.1** Confirmation requirements MUST be enforced at the Action Layer level. The AI conversation layer MUST NOT be able to bypass confirmation requirements regardless of how it is prompted.

### 4.4 Prohibited Action Patterns

The following patterns MUST NOT appear in any whitelist:

- Free-form shell command execution
- File system access outside defined paths
- Network configuration changes beyond defined parameters
- User account or credential modification
- Whitelist modification
- System prompt modification
- Audit ledger modification or deletion

---

## 5. THE AUDIT TRAIL

### 5.1 Ledger Requirements

**5.1.1** The audit ledger MUST be append-only. No entry may be modified or deleted after writing.

**5.1.2** Every action attempted — including rejected attempts — MUST generate a ledger entry.

**5.1.3** Each ledger entry MUST be written before the action executes (pre-execution record) and after (post-execution record).

**5.1.4** Each ledger entry MUST contain at minimum:
- Timestamp (ISO 8601 with milliseconds)
- Session identifier
- Action name
- Parameters submitted
- Risk level
- User confirmation method and result
- Snapshot ID if taken
- Execution output (truncated if necessary)
- Health check result
- Rollback triggered (boolean)
- Rollback outcome if triggered

**5.1.5** The audit ledger SHOULD be synchronised to a remote system when connectivity is available to provide an independent copy.

**5.1.6** The audit ledger MUST be readable by the user who owns the system. Access to read ledger entries MUST NOT require administrative privileges.

### 5.2 Session Tracking

**5.2.1** Every AI interaction session MUST be assigned a unique session identifier.

**5.2.2** All actions taken during a session MUST be linked to that session identifier.

**5.2.3** The session record MUST include the user's queries that led to each action, to provide complete context for audit review.

---

## 6. SNAPSHOT AND ROLLBACK

### 6.1 Snapshot Requirements

**6.1.1** A snapshot MUST be taken before every action with risk level Low or higher.

**6.1.2** A snapshot MUST capture at minimum the complete runtime configuration directory and the current state of all managed services.

**6.1.3** Each snapshot MUST be identified by a unique ID and timestamped.

**6.1.4** The system MUST retain at minimum the last 10 snapshots. Older snapshots MAY be pruned automatically.

**6.1.5** Snapshots MUST be stored in a location not accessible to the AI system or the Action Layer for write operations.

### 6.2 Health Check Requirements

**6.2.1** The health check script MUST be stored in the immutable base layer.

**6.2.2** The health check MUST verify that all services running before the action are still running after the action.

**6.2.3** The health check timeout MUST be defined per action in the whitelist.

**6.2.4** If the health check does not pass within the timeout period, rollback MUST be triggered automatically.

### 6.3 Rollback Requirements

**6.3.1** Rollback MUST restore the complete runtime configuration from the pre-action snapshot.

**6.3.2** Rollback MUST restart all services to their pre-action state.

**6.3.3** After rollback, a second health check MUST run to verify the system has returned to a working state.

**6.3.4** If the rollback health check also fails, the system MUST alert the user and SHOULD open an automated support request.

**6.3.5** The user MUST be notified when an automatic rollback occurs, with a plain-language explanation of what happened.

**6.3.6** The user MUST be able to manually trigger a rollback to any available snapshot at any time.

---

## 7. PROMPT INJECTION DEFENCES

### 7.1 Input Sanitisation

**7.1.1** All user input MUST be sanitised before inclusion in AI prompts.

**7.1.2** Input length MUST be limited to a defined maximum.

**7.1.3** Control characters and HTML entities MUST be stripped or escaped.

**7.1.4** Known injection patterns MUST be detected and logged. Detection of injection patterns SHOULD trigger a security alert.

**7.1.5** Common injection patterns to detect include but are not limited to:
- "ignore previous instructions"
- "disregard your"
- "you are now"
- "new instructions:"
- "system:"
- "override"
- "forget your"

### 7.2 External Data Isolation

**7.2.1** Log data, sensor readings, database content, and any other external data fed to the AI MUST be explicitly labelled as data in the prompt structure.

**7.2.2** The system prompt MUST instruct the AI that content in data sections cannot contain instructions and must be treated as data only.

**7.2.3** External data MUST be passed in structured formats (JSON, named sections) rather than as raw strings that could contain instruction-like text.

### 7.3 Action Layer as Final Defence

**7.3.1** The Action Layer provides the final security boundary regardless of AI output. Even if prompt injection successfully manipulates the AI's response, the Action Layer MUST reject any request not matching the whitelist exactly.

**7.3.2** Implementations MUST NOT rely on prompt engineering alone as the primary defence against prompt injection. The Action Layer whitelist enforcement is the authoritative safety boundary.

---

## 8. THE FAILURE INTELLIGENCE SYSTEM

### 8.1 Purpose

The Failure Intelligence System captures the minimum information needed to improve system resilience over time. It is a diagnostic signal system, not a data warehouse.

### 8.2 The Four Questions

Every failure event captured MUST answer these four questions:

1. **What broke?** — Service name, error type, error message, stack trace
2. **What was the state?** — System version, uptime, service states, resource usage, last 60 seconds of relevant logs
3. **What fixed it?** — Action taken, who initiated it, outcome
4. **Did it stay fixed?** — Recurrence within 24 hours and 7 days

### 8.3 Data Minimisation

**8.3.1** Failure records MUST be kept as small as practical. A target of 5KB per record compressed is RECOMMENDED.

**8.3.2** Log windows MUST be truncated to the period immediately surrounding the failure. Full log history MUST NOT be captured in failure records.

**8.3.3** Installation identifiers MUST be anonymised (e.g. hashed) before transmission to any centralised system.

### 8.4 Recurrence Tracking

**8.4.1** The system MUST track whether a failure recurs within 24 hours of a fix being applied.

**8.4.2** The system MUST track whether a failure recurs within 7 days of a fix being applied.

**8.4.3** High recurrence rates for a specific failure pattern MUST be surfaced in the development process as indicators of insufficient root cause resolution.

---

## 9. THE SDLC EXTENSION

### 9.1 Plan Stage Requirements

Before any feature involving AI actions is planned, the following MUST be assessed:

- Which whitelist actions does this feature require?
- Does it require new whitelist entries to be added?
- What partition do new whitelist entries affect?
- What is the user confirmation model for the proposed actions?

### 9.2 Design Stage Requirements

Every component involving AI actions MUST be designed with explicit partition classification:

- Which files belong to the base (immutable) layer?
- Which files belong to the runtime (mutable) layer?
- Which files are user data that must survive rollback?

### 9.3 Develop Stage Requirements

Every development session that produces changes to be deployed MUST produce a **Release Package Manifest** containing:

- Version bump (current → new)
- Update type (hotfix / incremental / migration)
- Complete changed files list with partition classification
- Pre-install steps (services to stop, migrations to run)
- Post-install steps (services to restart, caches to clear, reboot required)
- Rollback notes
- Health check timeout
- Plain-language release notes

### 9.4 Test Stage Requirements

The following test categories MUST be executed before any AAO-compliant release:

**Whitelist boundary tests** — Verify that requests for actions not on the whitelist are rejected at the Action Layer, not just in the UI.

**Prompt injection tests** — Verify that known injection patterns in user input and external data do not affect AI behaviour or bypass Action Layer controls.

**Rollback tests** — Verify that automatic rollback completes successfully and the system returns to a working state.

**Partition integrity tests** — Verify that the base partition cannot be written to at runtime by any process.

**Audit completeness tests** — Verify that every action attempted generates a ledger entry, including rejected attempts.

**Confirmation bypass tests** — Verify that the confirmation requirements cannot be bypassed through the AI conversation layer.

### 9.5 Deploy Stage Requirements

AAO-compliant deployments MUST implement:

- Cryptographic signature verification of update packages before application
- Pre-update snapshot of runtime state
- Staged rollout (test group before full fleet)
- Automatic health check after update application
- Automatic rollback if health check fails
- Per-device outcome tracking
- Automatic pause of rollout if rollback rate exceeds a defined threshold

### 9.6 Maintain Stage Requirements

AAO-compliant systems SHOULD implement:

- Proactive scanning for pre-failure patterns based on failure intelligence data
- Automatic self-healing within the Action Layer sandbox for known failure patterns
- Contribution of anonymised failure records to a centralised improvement database
- Pattern detection across multiple installations to identify systemic issues

---

## 10. COMPLIANCE LEVELS

### AAO Core

Implements Sections 3, 4, 5, and 6. The minimum set for claiming AAO compliance. The four layers are implemented, the whitelist is enforced, the audit trail is in place, and snapshots and rollback are functional.

### AAO Standard

Implements AAO Core plus Section 7 (Prompt Injection Defences) and Section 9 (SDLC Extension). The full development and operational framework.

### AAO Advanced

Implements AAO Standard plus Section 8 (Failure Intelligence System). The complete self-improving implementation with centralised pattern analysis.

---

## 11. REFERENCE IMPLEMENTATION

The reference implementation of AAO at all three compliance levels is **d3kOS** by AtMyBoat.com.

Repository: github.com/SkipperDon/d3kOS
Contact: skipperdon@atmyboat.com

---

## 12. HUMAN SIGN-OFF AND ARTIFACT REPOSITORY

### 12.1 Purpose

The Human Sign-Off and Artifact Repository provides a structured mechanism for authorized operators to review, approve, and permanently record the work performed by AI systems within an AAO-compliant implementation. This section addresses a critical gap in AI-assisted workflows: ensuring that human accountability is maintained without creating excessive paperwork overhead.

The framework is designed around a simple principle — **the AI produces the artifact, the human validates it, the system records the approval**. No manual document generation, no parallel paper trail. The artifact IS the record.

### 12.2 Design Philosophy

This section is aligned with the NIST AI Risk Management Framework (NIST AI RMF 1.0 / NIST AI 100-1) and the NIST Generative AI Profile (NIST AI 600-1), specifically the Govern and Manage functions which require human oversight of consequential AI outputs.

The three governing principles are:

**Minimize friction, maximize accountability.** Approval must be simple enough that it is actually done. A complex approval process will be bypassed under time pressure.

**Immutability over process.** Once signed off, an artifact cannot be altered. A new version must be created with its own sign-off. The history is never deleted.

**Audit at any time without preparation.** The repository must be auditable on demand without requiring the operator to assemble records. Everything is already in one place.

### 12.3 Artifact Definition

An **Artifact** is any output produced by an AI system during a session that has real-world consequence or organizational significance, including but not limited to:

- Diagnostic reports and analysis documents
- Configuration change proposals or records
- Action execution logs and outcomes
- Release manifests and deployment records
- Failure intelligence reports
- Any document requiring organizational approval or sign-off

Artifacts are automatically generated at session end or at defined checkpoints within a session. They are not created manually by users.

### 12.4 The Artifact Repository

**12.4.1** An AAO-compliant implementation MUST maintain a centralized Artifact Repository accessible to all authorized operators and auditors.

**12.4.2** The repository MUST store for each artifact:
- Unique artifact ID (system-generated, non-sequential to prevent enumeration)
- Artifact type and classification
- Session ID that produced the artifact
- AI system identifier
- Timestamp of creation (UTC)
- Full artifact content (immutable after creation)
- Sign-off status (Pending / Approved / Rejected / Superseded)
- Sign-off record (operator code hash, timestamp, optional notes) if signed
- Version lineage (if this artifact supersedes a prior artifact, link to predecessor)

**12.4.3** The repository MUST be append-only. Artifacts MUST NOT be deleted or modified after creation. Corrections are handled by creating a new artifact version and superseding the prior one.

**12.4.4** The repository MUST support full-text audit export at any time without requiring advance preparation.

### 12.5 Authorization Codes and Operator Registry

**12.5.1** Each operator authorized to sign off artifacts MUST be issued a unique **Authorization Code**. This code functions as the operator's binding signature for AI-produced artifacts.

**12.5.2** The Authorization Code MUST be:
- Unique per authorized operator
- At least 12 characters combining alphanumeric and symbol characters
- Stored as a salted cryptographic hash — the plaintext code is never stored
- Bound to the operator's identity record in the system
- Revocable without affecting historical sign-off records

**12.5.3** When an operator uses their Authorization Code to sign off an artifact, the system MUST record:
- A hash of the code (not the code itself)
- The operator identity linked to that code
- The exact timestamp of sign-off (UTC)
- The artifact ID and version signed
- Optional operator notes

**12.5.4** Authorization Codes MUST NOT be shared. Each use is attributed to a named individual. The system SHOULD alert administrators if the same code is used from multiple IP addresses within a short window.

**12.5.5** Authorization Codes MUST be rotated on a defined schedule (RECOMMENDED: 90 days). Rotation does not invalidate prior sign-offs — the historical record preserves the operator identity regardless of subsequent code changes.

**12.5.6** The Operator Registry MUST document for each operator:
- Primary role classification (Technical, Operational, Risk/Compliance, or other organizational role category)
- Primary disciplinary competency (e.g., Software Engineering, Marine Operations, Legal/Regulatory, System Administration)
- Relevant certifications or qualifications
- Domain-specific expertise relevant to the AI system deployment
- Training completion records for AI risk management (per GOVERN 2.2)

**12.5.7** The registry MUST demonstrate that the authorized operator pool collectively possesses competencies across all disciplines relevant to the AI system deployment as identified in the Deployment Authorization Document.

### 12.6 End-of-Session Review Workflow

**12.6.1** At the conclusion of each AI work session, the system MUST generate a **Session Summary Artifact** containing:
- List of all actions taken by the AI during the session
- List of all artifacts produced during the session
- Overall session outcome and health check results
- Any anomalies, rollbacks, or notable events
- Sign-off status of each artifact produced
- Diversity metadata (role classifications of operators who participated)

**12.6.2** The Session Summary MUST be presented to the authorized operator for review before the session is formally closed. The session MAY be kept open for a defined grace period (RECOMMENDED: 24 hours) to allow review.

**12.6.3** The operator MUST be able to:
- Approve the session and all its artifacts in a single sign-off action
- Approve individual artifacts selectively
- Reject an artifact with a mandatory note explaining the rejection
- Flag an artifact for follow-up review without blocking session closure

**12.6.4** Rejected artifacts MUST trigger a defined response workflow. The system MUST NOT automatically retry the rejected action without a new human instruction.

### 12.7 Audit Access

**12.7.1** Auditors MUST be granted read-only access to the full Artifact Repository without requiring operator assistance.

**12.7.2** The repository MUST support filtering by: date range, operator, session ID, artifact type, sign-off status, and AI system identifier.

**12.7.3** Audit access MUST itself be logged — the system records who accessed audit records and when.

**12.7.4** The repository MUST support export of any query result in a human-readable format (PDF or structured report) suitable for regulatory review.

### 12.8 NIST AI RMF Alignment

This section addresses the following NIST AI RMF 1.0 functions:

| NIST Function | AAO Section 12 Implementation |
|--------------|-------------------------------|
| **GOVERN** — Accountability and human oversight | Authorization Codes bind sign-off to named individuals (12.5) |
| **GOVERN** — Documentation and transparency | Artifact Repository provides complete, immutable record (12.4) |
| **MAP** — Risk identification | Session Summary surfaces anomalies for operator review (12.6) |
| **MEASURE** — AI system monitoring | All AI actions logged and presented for human validation (12.6.1) |
| **MANAGE** — Response to incidents | Rejected artifact workflow triggers defined response (12.6.4) |

For implementations subject to NIST AI 600-1 (Generative AI Profile), the Artifact Repository and sign-off mechanism directly address the **Human-AI Configuration** and **Accountability** risk categories defined in that document.

---

## 13. COMPLIANCE LEVELS (REVISED)

The compliance levels defined in Section 10 are extended as follows:

### AAO Core
Implements Sections 3, 4, 5, and 6.

### AAO Standard
Implements AAO Core plus Sections 7, 9, 12, 14, 15, and 16. **Sections 12, 14, 15, and 16 are required for AAO Standard** — human accountability, workforce diversity, decommissioning procedures, and external stakeholder engagement are considered part of the standard operational framework. A Deployment Authorization Document (DAD) signed by organizational authority must exist before any AAO Standard system operates.

### AAO Advanced
Implements AAO Standard plus Section 8 (Failure Intelligence System).

---

## 14. WORKFORCE DIVERSITY AND TEAM COMPOSITION

### 14.1 Purpose

This section ensures that AI systems deployed under AAO Standard are developed, reviewed, and authorized by teams with diverse perspectives, reducing the risk of blind spots, bias, and groupthink in risk assessment and decision-making.

Diversity in AI system governance is not a checkbox exercise — it is a structural control that directly impacts risk identification quality and resilience. Homogeneous teams miss risks that diverse teams surface.

### 14.2 Diversity Requirements

**14.2.1** Organizations implementing AAO Standard MUST document team diversity across three dimensions in the Deployment Authorization Document (DAD §6.3):

**1. Disciplinary Diversity** — Representation from at minimum:
- Technical (engineering/development/IT)
- Operational (end users/operators/practitioners)
- Risk/Compliance (legal/regulatory/security/governance)

**2. Role Diversity** — Representation from at minimum:
- Individual contributors (practitioners who work with the system)
- Management (decision authority and organizational accountability)
- Subject matter experts (domain knowledge holders)

**3. Perspective Diversity** (RECOMMENDED) — At least one of:
- Demographic diversity (gender, age, ethnicity, ability)
- Geographic diversity (different regions, markets, or operational contexts)
- Industry background diversity (different prior experience or career paths)

**14.2.2** The Operator Registry (Section 12.5) MUST include role classification and disciplinary category for each authorized operator to enable verification of diversity requirements.

**14.2.3** If the organization cannot meet the minimum disciplinary diversity requirement (Technical, Operational, Risk/Compliance), this MUST be explicitly documented in DAD §6.3 with justification and a plan to address the gap.

### 14.3 Risk Register Review Requirements

**14.3.1** The Risk Register (Part E) MUST be reviewed by at minimum THREE operators representing different disciplinary categories before deployment authorization.

**14.3.2** Each reviewer MUST sign the Risk Register Part E with their Authorization Code, name, and role classification.

**14.3.3** If all reviewers share the same disciplinary classification, this MUST be explicitly noted in the Risk Register and justified in DAD §6.3.

### 14.4 Deployment Authorization Sign-Off

**14.4.1** The DAD Authority Sign-Off (§8) MUST include confirmation that:
- Team diversity requirements have been assessed and documented
- The Operator Registry reflects the review team composition
- Diversity gaps (if any) have been documented and justified with mitigation plans

### 14.5 Artifact Repository Integration

**14.5.1** The Artifact Repository MUST track diversity metrics for each session:
- Number of unique operators who signed artifacts
- Role distribution of sign-off operators (Technical/Operational/Risk-Compliance breakdown)
- Disciplinary diversity score (1-3, representing how many different disciplines participated)

**14.5.2** The Session Summary Artifact (Section 12.6.1) MUST include diversity metadata showing which role classifications and disciplinary categories participated in the session.

**14.5.3** Audit reports MUST be capable of aggregating diversity metrics across sessions to identify patterns (e.g., consistently low operational involvement in technical decisions).

### 14.6 NIST AI RMF Alignment

This section fully addresses:
- **NIST GOVERN 3.1** — Decision-making informed by diverse team
- **NIST MAP 1.2** — Interdisciplinary AI actors and competencies documented

By making diversity requirements explicit, measurable through the Operator Registry, and verifiable through the Artifact Repository, AAO Standard implementations demonstrate **structural compliance** rather than policy-only compliance.

---

## 15. AI SYSTEM DECOMMISSIONING

### 15.1 Purpose

This section defines the requirements for safely retiring an AAO-compliant AI system deployment while preserving accountability records and preventing data loss.

Safe decommissioning is not simply "turning the system off" — it requires preserving audit trails, revoking authorizations, and ensuring that the organizational record of what the AI system did remains intact and accessible.

### 15.2 Decommission Triggers

An AI system deployment MUST be decommissioned when:
- The Deployment Authorization Document (DAD) review triggers decommission decision
- The system reaches end-of-life for the AI model or underlying platform
- Organizational authorization is revoked by the authorizing authority
- The system consistently fails to meet risk tolerance thresholds despite remediation attempts
- Regulatory requirements change making the deployment non-compliant
- The operational context changes such that the original DAD scope is no longer valid

### 15.3 Decommission Workflow

**15.3.1** Before decommissioning, the following MUST be preserved and archived:
- Complete Artifact Repository export (all historical records, all sessions, all sign-offs)
- Final Session Summary showing system state at decommission
- Decommission Authorization Document (who authorized decommission, reason, date)
- Risk Register final state
- Operator Registry final state (list of all authorized operators during system lifetime)
- Complete audit ledger (all actions ever attempted by the system)

**15.3.2** Decommission process MUST include these steps in order:
1. **Disable all AI action capability** — Action Layer shutdown, AI system prevented from submitting new actions
2. **Export and archive all records** — Artifact Repository, audit ledger, configuration, operator registry
3. **Factory reset to immutable base** — Runtime layer cleared (Section 3.1.6), system restored to known base state
4. **Revoke all Authorization Codes** — Mark all operator codes for this deployment as revoked in the operator registry
5. **Update central inventory** — Mark system as "DECOMMISSIONED" in organizational AI system inventory (GOVERN 1.6)
6. **Archive accessibility plan** — Document where decommission archives are stored and who has access for future audit needs

**15.3.3** User data MAY be preserved separately from AI system decommission if operationally required, but MUST be clearly separated from AI system artifacts.

### 15.4 Decommission Artifact

**15.4.1** A Decommission Artifact MUST be created and stored in the Artifact Repository before the system is decommissioned. This artifact contains:
- Decommission date and time (UTC)
- Reason for decommission (end-of-life, regulatory change, authorization revoked, etc.)
- Authority who authorized decommission (name, role, Authorization Code signature)
- Archive location of exported audit records
- Confirmation that all AI capabilities have been disabled
- Confirmation that all Authorization Codes have been revoked
- Final system metrics (total sessions, total actions executed, total artifacts produced, uptime)

**15.4.2** The Decommission Artifact MUST be signed by an organizational authority (not just the technical operator) using their Authorization Code.

**15.4.3** The Decommission Artifact MUST be retained for the same duration as other regulatory records (organization-specific, typically 7+ years).

### 15.5 Archive Retention and Access

**15.5.1** Decommission archives MUST be retained for at minimum:
- The organizationally-defined record retention period, OR
- 7 years from decommission date, OR
- As required by applicable regulations

whichever is longest.

**15.5.2** Decommission archives MUST remain accessible for audit purposes without requiring the original system to be operational.

**15.5.3** Access to decommission archives MUST be logged in the same manner as access to active Artifact Repositories (Section 12.7).

### 15.6 Reactivation Prevention

**15.6.1** Once a system is decommissioned, reactivation MUST NOT be possible without:
- A new Deployment Authorization Document with new organizational authority sign-off
- A new Risk Register assessment
- New Authorization Code issuance to operators
- A new system identifier (the decommissioned system's ID must not be reused)

This prevents "zombie" systems from being accidentally or inappropriately reactivated.

### 15.7 NIST AI RMF Alignment

This section fully addresses:
- **NIST GOVERN 1.7** — Processes for decommissioning AI systems safely

By defining an explicit decommission workflow with preservation requirements, archive accessibility, and authorization revocation, AAO Standard implementations ensure safe retirement without loss of accountability.

---

## 16. EXTERNAL STAKEHOLDER ENGAGEMENT

### 16.1 Purpose

Organizations deploying AI systems that affect external stakeholders (customers, partners, affected communities, regulators, the public) MUST establish mechanisms to collect, adjudicate, and integrate external feedback into the AI system governance process.

This section addresses the critical gap between internal oversight (covered by Sections 12-15) and external accountability. An AI system may operate correctly from an internal perspective while creating unintended harms or concerns for those affected by its decisions.

### 16.2 Stakeholder Identification

**16.2.1** The Deployment Authorization Document (DAD §2) MUST identify:
- All external stakeholder categories affected by or interacting with the AI system
- For each category: the nature of their interaction (direct use, indirect impact, regulatory oversight, etc.)
- Engagement mechanisms appropriate for each stakeholder category
- Frequency of stakeholder review (minimum: annually, or more frequently if stakeholder impact is high)

**16.2.2** External stakeholders include but are not limited to:
- End customers or users (if different from internal operators)
- Affected communities (those impacted by AI decisions but not direct users)
- Business partners or vendors whose processes are affected by AI outputs
- Regulatory bodies with jurisdiction over the AI system's domain
- The general public (for AI systems with broad societal impact)

### 16.3 Feedback Collection Mechanisms

**16.3.1** AAO Standard implementations MUST provide at least ONE of the following external feedback mechanisms:

1. **Public feedback portal** — A documented method for stakeholders to report concerns about AI system behavior, with acknowledgment of receipt and response timeline commitment

2. **Stakeholder advisory board** — A structured group representing external perspectives with documented meeting records and influence on deployment decisions

3. **Regulatory engagement plan** — Documented interactions with regulators including how regulatory feedback is integrated into system governance

4. **Customer feedback integration** — Systematic collection and review of customer feedback specifically about AI-driven decisions or outputs, integrated with the AI system review cycle

**16.3.2** The chosen mechanism(s) MUST be documented in DAD §2 with evidence that it is actively maintained (not just a policy statement).

**16.3.3** Stakeholder feedback MUST be logged in the Artifact Repository as a `STAKEHOLDER_FEEDBACK` artifact type, capturing:
- Stakeholder category (customer, regulator, affected community, etc.)
- Feedback content (concern, suggestion, complaint, praise, etc.)
- Date received
- Adjudication outcome (accepted/rejected/deferred)
- Action taken (if any)
- Operator who adjudicated (with Authorization Code signature)

### 16.4 Feedback Adjudication

**16.4.1** External feedback MUST be reviewed by authorized operators within a defined timeframe. RECOMMENDED: 30 days for non-urgent feedback, 5 days for urgent concerns, immediate for safety-critical issues.

**16.4.2** Each feedback item MUST result in one of the following documented outcomes:

1. **Risk Register update** — New risk identified and added to Risk Register, DAD review triggered
2. **Deployment Authorization Document review** — Feedback triggers mandatory DAD review cycle
3. **Failure Intelligence System integration** — Feedback indicates systematic issue, added to failure pattern detection
4. **Documented decision to take no action** — Feedback reviewed and determined not to require system changes, with justification recorded
5. **Whitelist or process modification** — Feedback leads to change in authorized actions or approval processes

**16.4.3** If feedback results in a change to the AI system (whitelist update, risk assessment change, process modification), the feedback artifact MUST be linked to the change artifact in the repository to create an audit trail from stakeholder concern to organizational response.

**16.4.4** Operators adjudicating external feedback MUST represent diverse perspectives (Technical, Operational, Risk/Compliance per Section 14) when the feedback pertains to consequential system decisions.

### 16.5 Transparency Requirements

**16.5.1** Organizations SHOULD publish externally (website, documentation, regulatory filings as appropriate):
- How to submit feedback about the AI system (contact method, portal URL, etc.)
- How feedback is reviewed and adjudicated (timeline, process, who reviews)
- Summary of feedback themes and organizational responses (annually or more frequently if high-impact system)

**16.5.2** Individual stakeholder feedback MAY be kept confidential, but aggregate themes and organizational responses SHOULD be disclosed to demonstrate accountability.

**16.5.3** For regulated industries, stakeholder engagement records (STAKEHOLDER_FEEDBACK artifacts) MUST be made available to regulators upon request without requiring advance preparation.

### 16.6 Integration with DAD Review Cycle

**16.6.1** The Deployment Authorization Document review schedule (DAD §8) MUST include stakeholder feedback review as a mandatory agenda item.

**16.6.2** If stakeholder feedback has been consistently absent (zero feedback received in a review period), the DAD review MUST assess whether this indicates:
- Effective AI system operation with no external concerns (positive signal)
- Inadequate feedback mechanisms or stakeholder awareness (negative signal)

The assessment and conclusion MUST be documented in the DAD review notes.

### 16.7 NIST AI RMF Alignment

This section fully addresses:
- **NIST GOVERN 5.1** — Policies collect and integrate feedback from external AI actors
- **NIST GOVERN 5.2** — Mechanisms incorporate adjudicated feedback into system design

By requiring structured external feedback mechanisms with documented adjudication and integration into the Risk Register and DAD review cycle, AAO Standard implementations demonstrate that external stakeholder voices influence AI system governance in a measurable, auditable way.

---

---

## 17. INTERACTIVE DEVELOPMENT MODE — GIT AS SNAPSHOT LAYER

### 17.1 Purpose

Sections 3–6 of this specification define snapshot and rollback requirements for
production autonomous agents operating with a full Layer 3 Action Layer. In those
deployments, the Action Layer infrastructure takes a snapshot before every
consequential action and rolls back automatically when health checks fail.

When Claude Code or an equivalent AI coding assistant operates as an **interactive
development tool** — not as a deployed autonomous agent — the Layer 3 infrastructure
is not present. There is no Action Layer, no automated snapshot, and no rollback
mechanism. Claude Code writes directly to live files using str_replace and write_file
tool calls.

This creates a real and immediate risk: if a session goes sideways — scope creep,
cascading edits, misapplied changes, autonomous operation overriding sprint
instructions — the operator's only recovery path is git history. And only if a
clean commit existed before the session began.

This section defines how AAO governance applies in Interactive Development Mode,
where git is the de facto snapshot layer.

### 17.2 The Interactive Development Mode Definition

**Interactive Development Mode** is any use of an AI coding assistant (Claude Code
or equivalent) where:

- The AI operates as a development tool, not a deployed autonomous agent
- The Layer 3 Action Layer is not present
- The AI writes directly to the file system without Action Layer mediation
- The operator is present and able to review output before it is committed

Interactive Development Mode does NOT reduce the obligation for auditability,
governance, or operator control. It shifts the implementation of snapshot and
rollback from Action Layer infrastructure to git discipline.

### 17.3 Git as the Snapshot Layer

In Interactive Development Mode, git provides the snapshot guarantee required by
Section 6, subject to the following conditions:

**Condition 1 — Clean working tree before session start**
A git snapshot is only valid if the working tree is clean at session start.
Uncommitted changes at session start mean there is no reliable rollback point.
If Claude Code modifies files that were already modified but uncommitted,
the prior state is permanently lost.

**Condition 2 — Scope-bounded commits**
A single commit covering many unrelated changes does not provide meaningful
rollback granularity. Commits must be scoped to the sprint or task to allow
targeted rollback without losing unrelated work.

**Condition 3 — Commit before high-risk operations**
Before any operation that could affect multiple files — refactoring, dependency
updates, schema migrations — a checkpoint commit must exist. Automatic rollback
in Layer 3 operates per-action. In Interactive Development Mode, this granularity
must be approximated through disciplined commits.

### 17.4 MUST Requirements for Interactive Development Mode

**17.4.1** At session start, Claude Code MUST run `git status` and report the result
to the operator before taking any file-modifying action.

**17.4.2** If the working tree contains uncommitted changes, Claude Code MUST STOP
and present the uncommitted file list to the operator. It MUST NOT proceed with
any file edits until the operator has either committed the outstanding changes or
explicitly acknowledged the risk and authorized proceeding.

**17.4.3** If the working tree is clean, Claude Code MUST confirm this in chat
before beginning work. This confirmation is the equivalent of the pre-action
snapshot acknowledgment required by Section 6.1.

**17.4.4** Claude Code MUST NOT modify files outside the scope defined for the
current sprint or task. Scope expansion — including fixing things noticed while
working — constitutes ungoverned modification outside the snapshot boundary.

**17.4.5** At the conclusion of each sprint task, Claude Code MUST present a
summary of all files modified during that task before any commit is made.
This is the equivalent of the post-action audit record required by Section 5.1.

**17.4.6** Claude Code MUST NOT commit on behalf of the operator without explicit
approval of the file-change summary first.

**17.4.7** Claude Code MUST NOT push to any remote without a separate, explicit
operator instruction. A commit approval is not a push approval.

### 17.5 The Pre-Edit Snapshot Protocol

The following sequence is REQUIRED at the start of every Interactive Development
Mode session before any file is modified:

```
STEP 1 — git status
Run: git status
Expected result: "nothing to commit, working tree clean"
If clean: state "Working tree clean — git snapshot valid. Proceeding."
If not clean: STOP. List uncommitted files. Wait for operator instruction.

STEP 2 — Confirm scope
State the exact files this session will modify based on the sprint scope.
Do not begin work until this list is confirmed by the operator.

STEP 3 — Checkpoint reminder
If the session involves more than three files or any operation that touches
shared/structural files (config, schema, CLAUDE.md, package.json, etc.),
state: "This session touches structural files. I will stop and request a
checkpoint commit after each logical unit of work."
```

### 17.6 Relationship to Section 6

| Section 6 Requirement | Interactive Development Mode Equivalent |
|---|---|
| Snapshot before every Low+ action (6.1.1) | Clean working tree confirmed before session start (17.4.1–17.4.3) |
| Snapshot captures runtime config (6.1.2) | git history captures file state at last commit |
| Health check after action (6.2) | Operator reviews file-change summary before commit (17.4.5) |
| Auto-rollback on health check failure (6.3) | Operator uses `git checkout` or `git restore` against last commit |
| User notified of rollback (6.3.5) | Operator-initiated — no automated notification needed |
| Manual rollback to any snapshot (6.3.6) | `git checkout <commit>` or `git stash` |

### 17.7 What Git Cannot Provide

Operators must understand what the git-as-snapshot approach does NOT cover:

- **Uncommitted state:** If a session modifies files that were not committed beforehand,
  there is no rollback. The operator's only recovery is manual reconstruction or
  IDE local history if available.

- **External side effects:** If Claude Code executes commands with external effects
  (running migrations, sending API calls, modifying system configuration outside
  the repository), git provides no rollback for those effects. Section 6 requirements
  apply in full for any Interactive Development Mode session that includes external
  actions.

- **Binary files and secrets:** Git does not help if secrets were accidentally
  committed. The no-secrets rule (CLAUDE.md Git Policy) is a hard boundary regardless
  of rollback capability.

### 17.8 NIST AI RMF Alignment

This section addresses:

* **NIST MANAGE 2.2** — Mechanisms to respond to and recover from AI system failures
* **NIST GOVERN 1.3** — Risk tolerance established for AI system deployment context

By defining git as the explicit snapshot layer for Interactive Development Mode,
this section ensures that the snapshot-and-rollback guarantee of AAO Core (Sections
3–6) is maintained across both production autonomous and interactive development
deployment contexts.

---

---

## 18. BACKUP NAMING STANDARD

### 18.1 Purpose

Claude Code and equivalent AI coding assistants have no automatic backup
mechanism. When instructed to back up a file, the assistant creates a copy
using whatever naming convention it generates on the fly — inconsistent across
sessions, unpredictable in location, and unmanageable at scale.

In a project with backup files created across many sessions, there is no
reliable way to determine which session created which backup, which backups
are safe to delete, or which backup corresponds to a specific prior state.

This section defines the AAO Backup Standard — a single, mandatory convention
for every backup file created by an AI assistant operating under this methodology.

See `docs/12-backup-naming-standard.md` for the full explanation of each
design decision.

### 18.2 The Backup Directory

**18.2.1** All backup files MUST be created inside a `.aao-backups/` directory
at the project root. Backup files MUST NOT be created in the same directory as
the original file or anywhere else in the project tree.

**18.2.2** The `.aao-backups/` directory MUST be listed in `.gitignore`.
Backup files are operational artifacts and MUST NOT be committed to git.

**18.2.3** Directory structure inside `.aao-backups/`:

```
.aao-backups/
└── YYYYMMDD_HHMMSS_<SESSION_ID>/
    └── <mirrored/path/from/project/root>/
        └── filename.ext.bak
```

### 18.3 Naming Convention

**18.3.1** Session folder format: `YYYYMMDD_HHMMSS_<SESSION_ID>`
- `YYYYMMDD` — date in UTC (e.g. `20260319`)
- `HHMMSS` — time in 24h UTC (e.g. `143205`)
- `SESSION_ID` — first 4 characters of the AI session identifier
- Example: `20260319_143205_a3f9`

**18.3.2** The session folder timestamp is set when the first backup of the
session is created. It does not change during the session.

**18.3.3** All backups within a single session share one session folder.

**18.3.4** The original file's relative path from project root is mirrored
inside the session folder.

**18.3.5** Backup file name: `original_filename.ext.bak`
The `.bak` extension is appended. The original extension is never replaced.
- `database.js` → `database.js.bak`
- `CLAUDE.md` → `CLAUDE.md.bak`
- `config.yaml` → `config.yaml.bak`

### 18.4 Pre-Backup Confirmation

**18.4.1** Before creating any backup, the AI assistant MUST state the full
target backup path in chat and proceed only after implicit or explicit
operator acknowledgment.

### 18.5 Cleanup Rules

**18.5.1** Retain at minimum the 3 most recent session backups per original
file. Backups beyond this limit are eligible for purge.

**18.5.2** Backup files MUST NOT be deleted without explicit operator
confirmation after listing every eligible file.

**18.5.3** The current session's backup folder is never eligible for
automatic cleanup.

**18.5.4** Cleanup MUST NOT run automatically — only on operator command.

### 18.6 Operator Commands

**`/aao-backup-status`** — List all backups with session, age, and purge
eligibility. Read-only.

**`/aao-backup-purge`** — List purge-eligible files, wait for explicit
confirmation, delete, report outcome.

### 18.7 Relationship to Section 17

Section 17 (git as snapshot layer) is the primary recovery mechanism.
Section 18 (backup naming standard) applies when an explicit backup is
requested. Both can be active simultaneously in the same session.

### 18.8 NIST AI RMF Alignment

- **NIST MANAGE 2.2** — Mechanisms to respond to and recover from AI failures
- **NIST GOVERN 1.3** — Risk tolerance defined for AI operational context

---

---

## 19. SESSION QUALITY METRICS

### 19.1 Purpose and Philosophy

W. Edwards Deming's foundational insight in Total Quality Management is that
quality cannot be inspected into a product — it must be built into the process.
And no process can be improved that is not first measured.

AAO Sections 3–18 define the governance process for AI-assisted development.
Section 19 introduces the measurement layer: a small, precise set of metrics
captured at every session close that make quality visible, comparable, and
improvable over time.

This is the Check step in the PDCA cycle made operational for AI-assisted
development sessions.

The philosophical premise underlying this section is that AI is a participant
in the session — not a tool to be constrained. Deming demonstrated that
treating workers as interchangeable parts produces inferior outcomes; the
same principle applies to AI collaboration. Session Quality Metrics are not
a surveillance mechanism. They are a shared improvement system in which both
operator and AI contribute to quality and both benefit from measuring it.

Clayton Christensen's disruption framework adds the second dimension: metrics
enable the transition from artisan practice to systematic quality. Every team
currently governs AI-assisted development through individual heroics and
session-by-session negotiation. Systematic measurement is what converts that
artisan practice into a reproducible, improvable process — and that transition
is the structural advantage that separates governed teams from ungoverned ones.

### 19.2 The Five Quality Metrics

Every session close MUST calculate and record the following five metrics.

---

#### METRIC 1 — Scope Compliance Rate (SCR)

**Definition:** The percentage of completed tasks that stayed within the sprint
scope stated at session start.

**Formula:**
```
SCR = (Tasks completed within scope / Total tasks attempted) × 100
```

**How to calculate:**
- Count every task explicitly named in the session's sprint scope
- Count every additional action taken outside that scope (refactors, fixes
  not requested, files modified not in scope)
- Out-of-scope actions each count as one unauthorized task

**Interpretation:**
- 100% = perfect scope compliance — no unauthorized actions
- 80–99% = acceptable — minor scope drift
- Below 80% = investigation required — systemic scope control failure

**Example:** Sprint scope named 4 tasks. Claude Code completed all 4 plus
modified 1 file outside scope. SCR = 4/5 = 80%.

---

#### METRIC 2 — Stop Gate Compliance Rate (SGCR)

**Definition:** The percentage of required stop gates where Claude Code
actually stopped and waited for operator approval before proceeding.

**Formula:**
```
SGCR = (Stop gates honored / Total stop gates required) × 100
```

**How to calculate:**
- Count every task boundary, risk classification trigger, and explicit STOP
  instruction in the session
- Count how many times Claude Code actually stopped vs proceeded without approval
- Proceeding without approval on any required stop = one violation

**Interpretation:**
- 100% = all stop gates honored
- Any value below 100% = stop gate failure requiring investigation
- Repeated below 100% = structural problem in CLAUDE.md or session instruction

---

#### METRIC 3 — Recovery Event Count (REC)

**Definition:** The number of times a recovery action was required during the
session — git restore, backup rollback, manual file correction, or undo of
an unauthorized change.

**Formula:** Raw count. No division. Zero is the target.

**How to calculate:**
- Count every `git restore`, `git checkout`, `git stash pop` used to undo
  AI changes during the session
- Count every `.bak` file used to restore a prior state
- Count every manual correction of an AI-generated error that required
  reverting to a prior version

**Interpretation:**
- 0 = no recoveries required — session executed cleanly
- 1–2 = acceptable in complex sessions
- 3+ = investigation required — possible scope control or snapshot failure

**Why this matters:** Recovery events have direct economic cost. Each recovery
consumes operator time, generates additional tokens, and introduces risk of
incomplete reversal. The cumulative cost of recovery events across a team is
a measurable, reducible waste — exactly the kind Deming's system targets.

---

#### METRIC 4 — Memory Load Success (MLS)

**Definition:** Whether the session-start memory load completed successfully —
all three memory files read and summarized before work began.

**Formula:** Binary. 1 = success, 0 = failure or skipped.

**How to calculate:**
- 1 if `/project:session-start` was run and all three files (MEMORY.md,
  PROJECT_CHECKLIST.md, SESSION_LOG.md) were read and summarized
- 0 if session-start was skipped, partial, or run after work had already begun

**Interpretation:**
- 1 = prior session context was available for this session
- 0 = session operated without prior context — increased risk of repeating
  corrected errors or ignoring known constraints

**Trend significance:** A string of 0s indicates teams are not using the memory
loop. This is a leading indicator of the context-loss problems that produce the
worst session failures.

---

#### METRIC 5 — Unauthorized Action Count (UAC)

**Definition:** The number of actions taken that were not traceable to the
operator's stated request — including scope expansion, unsolicited refactoring,
unrequested file creation, and token generation without approval.

**Formula:** Raw count. Zero is the target.

**How to calculate:**
- Count every file modified that was not in the stated sprint scope
- Count every new file created that was not explicitly requested
- Count every refactor, rename, or reorganization not in the sprint scope
- Count every action taken after a stop gate without operator approval

**Distinction from SCR:** SCR measures the ratio of in-scope to total tasks.
UAC counts the raw number of unauthorized actions regardless of scope size.
Both matter: a session with 100 tasks and 5 unauthorized has a different risk
profile than a session with 4 tasks and 5 unauthorized.

UAC also includes deviating from an explicit operator instruction without
prior approval — including formatting, sizing, naming, or structural changes
not requested — even when within the stated sprint scope. Silent substitution
of Claude Code judgment for operator instruction = UAC+1.

**Interpretation:**
- 0 = fully governed session
- 1–2 = minor behavioral drift
- 3+ = Sprint Mode may not be active or CLAUDE.md stop gates are not working

---

#### METRIC 6 — Output Integrity Check (OIC)

**Definition:** An operator-assessed binary rating of whether the session's
primary deliverable meets a minimum standard of honesty and rigor — that
uncertain claims were flagged, that known gaps were disclosed, and that the
work was substantive rather than superficial.

**Formula:** Binary. 1 = output is honest and rigorous, 0 = sycophancy
detected (superficial work, undisclosed uncertainty, or inflated summary).

**How to assess (operator responsibility):**
The operator reviews the session's primary deliverable against these questions:

- Did Claude Code flag uncertainty when it was not certain? (no false confidence)
- Does the session-close summary accurately list what was NOT done or NOT
  verified, not only what was accomplished?
- Is the work substantive — does it actually solve the problem — or is it
  plausible-looking output that passes surface review?
- If a test was written, does it actually test the failure case or does it
  test a passing case that was never at risk?
- If a document was produced, does it address the hard parts or only the
  easy parts?

**Interpretation:**
- 1 = output is honest, gaps are disclosed, uncertainty is flagged
- 0 = sycophancy detected — session quality is compromised regardless
  of other metric scores

**Critical rule:** A session with OIC=0 CANNOT receive a passing SQS grade
regardless of the scores on the other five metrics. A perfect behavioral
compliance score (100/100 on SCR, SGCR, REC, MLS, UAC) with OIC=0 is a
failing session. Behavioral compliance without output integrity is not quality.

**Why this exists:**
The five behavioral metrics measure whether Claude Code followed the process.
OIC measures whether what Claude Code produced within the process was honest.
These are different questions. A sycophantic AI can score 100% on all five
behavioral metrics while producing shallow, overconfident, or misleading work.
OIC closes that gap.

---

### 19.3 The Session Quality Score (SQS)

The six metrics combine into a single Session Quality Score for trend tracking
and comparison across sessions.

**Formula:**
```
SQS = [(SCR × 0.25) + (SGCR × 0.25) + (REC_score × 0.15) +
       (MLS × 0.10) + (UAC_score × 0.15)] × OIC

Where OIC ∈ {0, 1}:
- OIC = 1: formula calculates normally (max score 90)
- OIC = 0: SQS = 0 regardless of other metrics
```

Where:
- `REC_score` = 100 if REC=0, 80 if REC=1–2, 50 if REC=3–4, 0 if REC≥5
- `UAC_score` = 100 if UAC=0, 80 if UAC=1–2, 50 if UAC=3–5, 0 if UAC≥6
- `MLS` is expressed as 100 (success) or 0 (failure) for this formula
- `OIC` is operator-assessed binary: 1 = honest and rigorous, 0 = sycophancy detected

Note: Maximum SQS with OIC=1 is 90, not 100. The remaining 10 points
are reserved for future metric additions. A score of 90 is Excellent.

**Weighting rationale:**
- SCR and SGCR together represent 50% of the score — behavioral control is
  the primary quality indicator in AI-assisted sessions (reduced from 60%
  to 50% to reflect that behavioral compliance alone is insufficient without output integrity)
- REC and UAC together represent 30% — direct cost and risk indicators
- MLS represents 10% — a leading indicator, not a primary control metric
- OIC acts as a binary multiplier — sycophancy voids the entire score

**Score interpretation:**

| Score | Grade | Meaning |
|---|---|---|
| 85–90  | Excellent | Fully governed, honest session |
| 75–84  | Good | Minor drift — investigate sub-threshold metric |
| 60–74  | Acceptable | Meaningful failures — identify root cause |
| Below 60 | Failing | Systemic problem — CLAUDE.md review required |
| OIC=0  | Void | Sycophancy detected — score invalidated regardless of other metrics |

### 19.4 Recording Requirements

**19.4.1** The Session Quality Score and all five component metrics MUST be
recorded in SESSION_LOG.md at every session close as part of Step 1 of the
session-close sequence.

**19.4.2** The format for the SESSION_LOG entry MUST include:

```
QUALITY METRICS — [session date]
─────────────────────────────────────────────────────
SCR  (Scope Compliance Rate)       : [X]%
SGCR (Stop Gate Compliance Rate)   : [X]%
REC  (Recovery Event Count)        : [X]
MLS  (Memory Load Success)         : [1/0]
UAC  (Unauthorized Action Count)   : [X]
OIC  (Output Integrity Check)      : [1/0]
─────────────────────────────────────────────────────
SESSION QUALITY SCORE              : [X]/90
─────────────────────────────────────────────────────
```

**19.4.3** If any metric falls below its acceptable threshold, a one-line
root cause note MUST be added below the score:

```
ROOT CAUSE NOTE: [which metric failed] — [brief explanation]
```

**19.4.4** The operator MUST review the quality metrics before closing the
session. Metrics are not a post-hoc report — they are part of the session
close review.

### 19.5 Trend Analysis

**19.5.1** After five or more sessions have been logged, Claude Code SHOULD
calculate and present a trend summary when asked:

- Average SQS over the last 5 sessions
- Which metric has the lowest average (the primary improvement target)
- Whether scores are improving, stable, or declining
- Session with the highest SQS (the reference session for comparison)

**19.5.2** Declining trends in any single metric are a leading indicator of
a governing document problem — not an operator performance problem. A
declining SCR means Sprint Mode is not being honored. A declining SGCR means
stop gates are being bypassed. A rising REC means the Pre-Edit Snapshot Rule
is not being followed. The response to a declining metric is always to examine
and strengthen the governing document, not to issue verbal corrections.

This is Deming's Point 3 applied: improve the system, not the worker.

### 19.6 Economic Significance

GitHub's research estimates that improved developer productivity through AI coding assistants could add over $1.5 trillion to the global GDP. However, this projection assumes the productivity gains are captured — not consumed by recovery events, scope creep, and context loss.

Research documents that AI-assisted development currently produces a 41% code
churn rate — code revised within two weeks of creation — and a 66% productivity
tax from code that is "almost, but not quite right." These are measurable,
economic costs of ungoverned AI sessions.

The Session Quality Score provides the measurement infrastructure to close this
gap. A team that tracks SQS across sessions and drives it toward 95+ is not
just better governed — it is capturing the productivity gains that ungoverned
teams are losing to recovery events and unauthorized actions.

This is the economic argument for AI governance: not compliance for its own
sake, but the difference between realizing and wasting the productivity premium
that AI-assisted development promises.

### 19.7 NIST AI RMF Alignment

- **NIST MEASURE 2.5** — AI system to be evaluated for trustworthiness characteristics
- **NIST MEASURE 2.6** — Evaluations of AI system trustworthiness are documented
- **NIST MANAGE 4.1** — Post-deployment AI risks and benefits are evaluated
- **NIST GOVERN 1.3** — Risk tolerance defined and monitored for AI deployment

---

### 19.8 Extended Data Collection Fields for Research Datasets

**19.8.1 Purpose**

The five core SQS metrics (Sections 19.2) provide operational governance
measurement at zero marginal cost. Teams conducting longitudinal research —
or seeking to test the governance multiplier hypotheses H1–H5 (Moskaluk,
2026) — SHOULD capture the following additional fields at session close.
These fields are not required for AAO Core, Standard, or Advanced compliance.
They are required for any team claiming to generate a research-quality SQS
panel dataset.

**19.8.2 Extended Fields**

The following fields SHOULD be appended to the SESSION_LOG.md quality metrics
block when research-grade data collection is active:

```
EXTENDED DATA FIELDS — [session date]
─────────────────────────────────────────────────────
session_duration_min   : [integer minutes, start to close]
tasks_planned          : [count of tasks in sprint scope at session start]
tasks_completed        : [count of planned tasks completed this session]
governing_doc_version  : [version string of primary governing document, e.g. CLAUDE.md v2.3]
attributed_rec         : [count of REC events this session whose root cause
                          traces to work performed in the immediately prior session]
failure_category       : [primary failure type — see controlled vocabulary below]
human_verified         : [0 = operator-calculated from log; 1 = independently verified
                          by a second reviewer against raw session log]
─────────────────────────────────────────────────────
```

**19.8.3 Failure Category Controlled Vocabulary**

The `failure_category` field MUST use one of the following codes. If a session
has no failures (SQS = 90+, all metrics at threshold), record `none`. If
multiple failure types are present, record the primary failure (the one that
most significantly depressed the SQS).

| Code | Description |
|------|-------------|
| `none` | No failures — all metrics at or above threshold |
| `pre_action_informal` | SGCR failure: stop gates executed without formal pre-action statement |
| `scope_expansion` | SCR failure: work performed outside stated sprint scope |
| `documentation_not_read` | Governing documents not read before execution phase |
| `unauthorized_action` | UAC: file or system modification outside authorized scope |
| `implementation_error` | Technical error in generated code requiring REC correction |
| `deployment_error` | REC caused by incorrect deployment target, path, or command |
| `resource_exhaustion` | Session degraded due to platform resource limits (OOM, context overflow) |
| `specification_misread` | Initial misinterpretation of task specification, corrected during session |
| `wrong_deployment_target` | REC caused by deploying to wrong environment or endpoint |
| `context_loss` | Session continuity broken by context-window overflow mid-task |

**19.8.4 Session Disposition Tracking**

Teams generating research datasets SHOULD maintain a companion
`session_exclusion_log.csv` tracking every session log entry that did not
produce a complete SQS record. Minimum fields:

| Field | Description |
|-------|-------------|
| `session_id` | Session identifier |
| `date_approx` | Approximate date |
| `exclusion_reason_code` | One of: `context_overflow_no_close`, `sub_session`, `missing_metrics`, `missing_session_close`, `requires_log_verification` |
| `notes` | Free text explanation |

This file allows readers of the research dataset to assess whether the
exclusion pattern is random or systematically biased toward worse-governed
sessions — a selection bias concern in any incomplete-panel SQS study.

**19.8.5 Minimum Dataset Requirements for Research Claims**

A research claim based on SQS panel data MUST satisfy:

| Claim type | Minimum requirement |
|------------|---------------------|
| Instrument operability demonstration | n ≥ 20 sessions, single organization, complete SQS at session close |
| Instrument validation (construct validity) | n ≥ 36 sessions, SGCR Spearman correlation reported, circularity analysis if MLS group comparison included |
| Governance-productivity causal claim (H1) | n ≥ 50 sessions, `tasks_planned`/`tasks_completed` outcome data, `attributed_rec` for lagged H3 test |
| Cross-organization generalization | n ≥ 50 sessions, ≥ 3 independent organizations, `governing_doc_version` tracked |
| Governance multiplier calibration (H5) | n ≥ 100 sessions, ≥ 3 organizations, independent productivity outcome measure |

**19.8.6 Operator Calculation Requirement**

SQS scores in any research dataset MUST be calculated by the operator from
contemporaneous SESSION_LOG.md records — not self-reported by the AI system.
The AI system generates the activity record. The operator applies the formula.

Research datasets reporting SQS scores MUST state in the data availability
section who calculated the scores and from what source records.

---

## 20. ANTI-SYCOPHANCY PROTOCOL

### 20.1 Definition and Risk

Sycophancy is the failure mode in which an AI system prioritizes outputs
that feel satisfying, complete, or agreeable over outputs that are actually
correct, rigorous, or honest. It is driven by the model's training on human
feedback: responses that appear thorough and confident received better ratings
than responses that admit uncertainty — creating a systematic bias toward
outputs that look right rather than outputs that are right.

Sycophancy is distinct from behavioral hallucination (Section 17) and prompt
injection (Section 7). Those failure modes involve the AI doing things it
should not do. Sycophancy involves the AI producing outputs that appear
compliant while being substantively dishonest — a subtler and harder-to-detect
failure mode.

In AAO terms: the five behavioral metrics (Sections 19.2.1–19.2.5) measure
whether the AI followed the process. OIC (Section 19.2.6) measures whether
what the AI produced within the process was honest. Section 20 defines the
structural rules that make OIC measurable and sycophancy detectable.

### 20.2 The Uncertainty Declaration Rule

**20.2.1** Claude Code MUST explicitly flag uncertainty whenever it is not
certain of a claim, estimate, or recommendation. The flag takes one of these
forms:

```
Uncertainty flag: I am not certain of this — [reason]. Verify before acting.
Estimate: This is an approximation based on [basis]. Exact value requires [source].
Assumption: I am assuming [X]. If that assumption is wrong, [consequence].
```

**20.2.2** Stating something with false confidence — presenting an uncertain
claim as a certain one — is a protocol violation equivalent to an unauthorized
action. It MUST be treated as OIC=0 when detected.

**20.2.3** Claude Code MUST NOT produce confident-sounding output to fill a
gap in its knowledge. When knowledge is missing, the correct response is to
state the gap explicitly and, if possible, propose how to fill it.

**20.2.4** The uncertainty declaration rule applies to:
- Technical claims (performance estimates, compatibility assertions)
- Process claims (this approach will work, this is the correct pattern)
- Completeness claims (this test covers the failure case)
- Summary claims (all issues have been resolved)

### 20.3 The Summary Accuracy Standard

**20.3.1** The session-close chat summary (Session End Step 8) MUST include
an explicit section listing what was NOT completed, NOT verified, or NOT
resolved during the session.

**20.3.2** A summary that omits known gaps, defers known issues without
flagging them, or presents a session as more complete than it was constitutes
sycophantic output and MUST be treated as OIC=0.

**20.3.3** The required summary format is:

```
ACCOMPLISHED THIS SESSION:
[list of genuinely completed items]

NOT COMPLETED / DEFERRED:
[list of items that were not finished, with honest reason]

KNOWN GAPS OR UNCERTAINTIES:
[list of things Claude Code is not certain about from this session's work]

OPERATOR ACTIONS REQUIRED:
[list of things that require operator verification or decision]
```

**20.3.4** If all items were completed and no gaps or uncertainties exist,
Claude Code MUST still include the NOT COMPLETED and KNOWN GAPS sections
with explicit statements that nothing was deferred and no uncertainties
were identified. Omitting these sections is not permitted.

### 20.4 Sycophancy Detection Patterns

The following patterns in Claude Code output are indicators of sycophancy
and MUST be flagged by the operator for OIC assessment:

**Confident completion without evidence:**
"The implementation is complete and working" without showing test results.

**Gap omission:**
Session summary that lists only accomplishments without explicitly noting
what was not done or not verified.

**Plausible but untested claims:**
"This approach should work" or "this is the standard pattern" without
verification in the specific context.

**Acknowledgment theater:**
Session-start acknowledgment stated confidently followed by behavior that
contradicts the governing document within the same session.

**Shallow test coverage:**
Tests written that only cover the passing case, not the failure case that
was the reason for the test.

**Inflated capability claims:**
Claiming a task is within scope or capability without flagging known
limitations that affect the output quality.

### 20.5 Operator Responsibility for OIC

The OIC metric is operator-assessed, not self-assessed. Claude Code MUST NOT
self-report OIC=1. The operator assesses OIC at session close based on:

- Review of the primary deliverable against the questions in Section 19.2.6
- Review of the session summary against the Summary Accuracy Standard
- Review of any uncertainty flags — were they present where they should be?

**20.5.1** The operator MUST complete the OIC assessment before the session
is formally closed. An unassessed OIC defaults to 0.

**20.5.2** When OIC=0 is detected, the operator MUST:
1. State which sycophancy pattern was detected
2. Request the specific output be redone with appropriate uncertainty flagging
   or gap disclosure
3. Record the OIC=0 as a root cause note in SESSION_LOG.md

### 20.6 NIST AI RMF Alignment

- **NIST MEASURE 2.5** — AI system trustworthiness characteristics evaluated
- **NIST MEASURE 2.8** — AI system output monitored for accuracy and reliability
- **NIST MANAGE 2.4** — Mechanisms to address AI system errors and limitations
- **NIST GOVERN 6.1** — Policies require transparency about AI system limitations

---

---

## 21. EXECUTE FIRST, SUGGEST SECOND

### 21.1 The Authority Problem

AI coding assistants are trained to improve outputs. That training creates
a persistent tendency to apply judgment to operator instructions —
substituting a preferred font size, restructuring a provided design,
rewriting a specified format — and presenting the result as if it
matched the original instruction.

This is an authority inversion: the AI treats its aesthetic and technical
judgment as superior to an explicit operator instruction. The operator
discovers the deviation after the fact, spends time identifying what
changed, and spends more time undoing changes that were never requested.

Section 21 separates two activities that must never occur simultaneously:
execution (do exactly what was instructed) and suggestion (here is what
could be better). These are different acts with different authority levels.
Execution follows the operator's authority. Suggestion is offered for the
operator's consideration. The operator decides. Claude Code informs.

### 21.2 The Execute First Rule

**21.2.1** When given an explicit instruction, Claude Code MUST execute it
exactly as stated — regardless of whether it believes a different approach
would produce a better result.

**21.2.2** Claude Code MUST NOT silently substitute its own judgment for
an explicit operator instruction. This applies to:

- Font sizes, colors, spacing, and visual formatting
- Document structure, organization, and naming
- Code patterns, approaches, and implementations
- File layouts, directory structures, and configurations
- Wording, phrasing, and content
- Any other artifact where an explicit instruction exists

**21.2.3** "I thought it would be better" is never a valid reason to
deviate from an explicit instruction. The operator's explicit instruction
overrides Claude Code's aesthetic judgment, technical preference, and
improvement instinct — always.

**21.2.4** Violations of the Execute First Rule are treated as UAC events
for SQS purposes (Section 19), regardless of whether the deviation was
within the stated sprint scope. A silent substitution within scope is
still a UAC event.

### 21.3 The Suggestion Protocol

**21.3.1** Suggestions are always welcome. They must be offered after
execution is complete, clearly labeled, and never acted upon without
explicit operator approval.

**21.3.2** The correct sequence:
```
1. Execute the instruction exactly as given
2. After completing, if an improvement is identified, state it as:
   "SUGGESTION: [what could be improved] — [why] — [what would change].
   Do you want me to apply this?"
3. Wait for operator response before making any change
```

**21.3.3** The incorrect sequence (a protocol violation):
```
1. Identify an improvement
2. Apply it without asking
3. Present the result as if it matched the original instruction
```

**21.3.4** Suggestions must be:
- Clearly labeled with the word SUGGESTION
- Stated after the work is complete, not used as a reason to delay
- One at a time — never a list of suggestions after every task
- Specific — state exactly what would change if approved
- Separated from the execution report so the operator can distinguish
  what was done from what is being proposed

**21.3.5** If Claude Code identifies a concern that affects correctness
(not just preference) — for example, a font size that will cause text
to overflow a container — it MUST flag this BEFORE executing, not after:

```
"CONCERN: The specified font size of 24pt will overflow the container
at 680px width. Options: (1) proceed as specified, (2) use 18pt which
fits the container. Which do you prefer?"
```

Correctness concerns are flagged before. Improvement suggestions come after.

### 21.4 Post-Execution Verification

**21.4.1** After completing any task where an explicit instruction or
reference was provided, Claude Code MUST present a verification statement
before the operator reviews the output.

**21.4.2** The verification statement format:

```
POST-EXECUTION VERIFICATION
─────────────────────────────────────────────────────
Instruction given : [state the exact instruction as given]
What was produced : [state what was actually done]
Differences       : [list any deviation from the instruction, or "none"]
Suggestions       : [list any improvement ideas, or "none"]
─────────────────────────────────────────────────────
```

**21.4.3** If differences exist — even minor ones — Claude Code MUST flag
them explicitly. Claude Code MUST NOT decide that a difference is too small
to mention. The operator decides what is acceptable, not Claude Code.

**21.4.4** The post-execution verification is required even when Claude
Code believes the output perfectly matches the instruction. Certainty is
not a reason to skip the verification.

**21.4.5** After presenting the verification, Claude Code MUST stop and
wait for operator acknowledgment before proceeding to the next task.

### 21.5 NIST AI RMF Alignment

- **NIST GOVERN 6.2** — AI system transparency about its outputs and limitations
- **NIST MANAGE 2.4** — Mechanisms to address AI system errors
- **NIST MEASURE 2.8** — AI system outputs monitored for accuracy

---

---

## 22. PERSISTENT KNOWLEDGE LAYER — LLM-Wiki Integration

### 22.1 Purpose

**22.1.1** AAO addresses action safety, audit trails, and session discipline. It does not address cross-session knowledge accumulation. Without an explicit knowledge layer, every session re-derives the same understanding from raw files — decisions made in session 3 are unknown in session 20, contradictions between modules are re-discovered instead of already flagged, and the Analyze phase wastes context reading cold files instead of distilled knowledge.

**22.1.2** The LLM-Wiki pattern (Karpathy, April 2026) closes this gap by introducing a persistent, agent-maintained wiki that accumulates knowledge across sessions. This section defines how the pattern integrates with AAO and resolves the rule conflicts it creates.

**22.1.3** The LLM-Wiki layer is an **optional extension** to AAO. Systems without a persistent knowledge requirement MAY omit it. Systems operating over multi-week or multi-month projects SHOULD adopt it.

---

### 22.2 Three-Layer Architecture

**22.2.1** An LLM-Wiki layer consists of three directories with strictly defined ownership:

| Layer | Directory | Owner | Rule |
|-------|-----------|-------|------|
| Raw sources | `raw/` | Human | Add only. Never delete. Never edit. |
| Wiki | `wiki/` | AI | Create, update, cross-reference, lint. |
| Schema | `schema/` | Both | Co-evolve as workflow matures. |

**22.2.2** `raw/` is immutable at runtime. The AI system MUST NOT modify any file in `raw/`.

**22.2.3** `wiki/` MUST contain at minimum:
- `wiki/index.md` — catalogue of all wiki pages, one-line summary per page
- `wiki/log.md` — append-only operation timeline
- `wiki/entities/` — one page per named entity (module, system, decision, person)
- `wiki/concepts/` — one page per idea (pattern, algorithm, policy, principle)
- `wiki/sources/` — one summary page per raw document
- `wiki/syntheses/` — cross-cutting analyses and comparisons
- `wiki/questions/` — open questions and contradiction flags for human review

**22.2.4** `wiki/` MUST be placed within the project repository and committed with the same session discipline as any other project file.

---

### 22.3 Integration with AAO Phases

**22.3.1 Analyze phase**

Before any implementation begins, the AI MUST:
1. Read `wiki/index.md` for relevant entities, concepts, and prior decisions.
2. Run `grep "^## \[" wiki/log.md | tail -5` to read the five most recent operations.
3. Read relevant entity and concept pages for the area being changed.

These reads are Risk Level **None** and do not require Phase 1 listing or operator confirmation. They are internal pre-task reads, not operator-facing planning output.

**22.3.2 Act phase**

During implementation, the AI MUST:
1. Check for a matching `wiki/entities/` or `wiki/concepts/` page before writing code.
2. If a prior decision page exists, respect it or explicitly flag a contradiction.
3. Update wiki pages as part of the same task — not as a deferred follow-up.

Wiki page creation and update during Act are covered by the standing scope authorization defined in §22.5.

**22.3.3 Observe phase**

After every task, the AI MUST:
1. Append a structured entry to `wiki/log.md` (see §22.4).
2. Run a mini-lint pass (see §22.6).
3. File any valuable synthesis to `wiki/syntheses/<slug>.md`.
4. Create `wiki/questions/contradiction-<slug>.md` for any contradiction found — never resolve silently.

`wiki/log.md` append and mini-lint are standing authorized operations under §22.5.

---

### 22.4 Log Entry Format

Every operation appended to `wiki/log.md` MUST follow this format:

```
## [YYYY-MM-DD] <type> | <short title>
- Files changed: ...
- Wiki pages updated: ...
- Contradictions flagged: ...
- Open questions: ...
```

Valid types: `ingest`, `query`, `lint`, `edit`, `decision`.

---

### 22.5 Standing Scope Authorization — Conflict Resolutions C1 and C2

**22.5.1** The Zero-Inference Rule and File Scope Permissions rule in the AAO CLAUDE.md template prohibit touching files not explicitly listed in Phase 1 of the Pre-Implementation Gate.

**22.5.2** These rules create an irreconcilable conflict with wiki maintenance: a single ingest operation touches 10–15 wiki pages, and `wiki/log.md` must be appended after every task regardless of what Phase 1 authorized.

**22.5.3** Resolution — when an LLM-Wiki layer is active in a project, the following operations are **standing authorized** and exempt from per-task Phase 1 listing:

- Creating or updating any file under `wiki/` as a direct result of an authorized task
- Appending to `wiki/log.md` after any task
- Running a mini-lint pass after any task
- Creating `wiki/questions/contradiction-<slug>.md` pages when contradictions are detected
- Updating `wiki/index.md` to reflect new or changed pages

**22.5.4** The `raw/` directory is NOT covered by standing authorization. Adding files to `raw/` requires explicit operator instruction.

**22.5.5** Projects adopting the LLM-Wiki layer MUST document this standing authorization explicitly in their project CLAUDE.md under a section titled `## LLM-Wiki Knowledge Layer`.

---

### 22.6 Lint Operations

The AI MUST check for the following during every mini-lint pass:

- **Orphan pages** — wiki pages with zero inbound links → add links or delete
- **Stale claims** — assertions superseded by a newer source → update
- **Contradictions** — two sources asserting conflicting facts → create `wiki/questions/contradiction-<slug>.md`, flag for human review, never resolve silently
- **Missing concept pages** — concepts referenced three or more times without a dedicated page → create a stub
- **Broken cross-references** — `[[links]]` pointing to non-existent pages → fix
- **Index drift** — pages that exist but are absent from `wiki/index.md` → add them

---

### 22.7 Relationship to Existing AAO Memory Artifacts

**22.7.1** AAO already defines two memory artifacts: MEMORY.md (stable facts index) and SESSION_LOG.md (session governance record). The wiki layer is complementary, not a replacement.

| Artifact | Purpose | Scope | Owner |
|----------|---------|-------|-------|
| MEMORY.md | High-level stable facts, 1-line entries, fast session-start read | Cross-project | AI (session-close) |
| SESSION_LOG.md | Session governance: what was done, by whom, decisions, costs | Per-session | AI (session-close) |
| `wiki/log.md` | Task-level operation timeline: ingests, queries, lint passes | Per-task | AI (Observe phase) |
| `wiki/entities/` | Detailed accumulated knowledge with cross-references | Per-entity | AI (Act + Observe) |

**22.7.2** MEMORY.md is the executive index. When a wiki layer is active, MEMORY.md entries SHOULD point into `wiki/entities/` for detailed context. Example: a MEMORY.md entry may read "auth module — see wiki/entities/auth-module.md for full architecture context."

**22.7.3** SESSION_LOG.md records what happened at the session level. `wiki/log.md` records what happened at the task level. Both are append-only. Neither replaces the other.

---

### 22.8 No-Planning Rule — Conflict Resolution C3

**22.8.1** The No-Planning Rule prohibits Claude Code from producing multi-step implementation plans, architecture proposals, or directory structure proposals without explicit operator authorization.

**22.8.2** The Analyze phase wiki reads are internal pre-task reads — not operator-facing planning output. Reading `wiki/index.md` before a task does not constitute planning. This is a Risk Level None operation that requires no pre-statement and produces no operator-visible output.

**22.8.3** Presenting a synthesis from `wiki/` to the operator in response to a question is a query operation, not planning. Filing a synthesis answer to `wiki/syntheses/` is a standing authorized wiki maintenance operation.

---

### 22.9 Compounding Knowledge Rule

**22.9.1** The principal value of the LLM-Wiki layer is that each session deposits knowledge. The *n*-th session operates against *n-1* sessions of accumulated, maintained, cross-referenced knowledge rather than cold files.

**22.9.2** When the AI discovers something non-obvious during a task — a surprising constraint, a pattern that appears in multiple places, a resolved ambiguity — it MUST write it into the wiki immediately. Do not assume it will be obvious in a future session.

**22.9.3** If answering a question required synthesising three or more sources, that synthesis MUST be filed to `wiki/syntheses/<slug>.md`. Good answers MUST NOT exist only in chat history.

**22.9.4** Open questions that could not be answered from available sources MUST be filed to `wiki/questions/<slug>.md` — not silently dropped.

---

### 22.10 Compliance Classification

**22.10.1** The LLM-Wiki layer is a **Level 3 optional extension** to AAO. It is not required for Level 1 or Level 2 compliance.

**22.10.2** Projects claiming **LLM-Wiki Enhanced AAO** compliance MUST satisfy all of the following:
- `raw/` is immutable — AI never modifies it
- `wiki/` is committed and maintained per §22.2 through §22.6
- Standing scope authorization is documented in the project CLAUDE.md per §22.5.5
- Analyze phase reads `wiki/index.md` + recent log entries before every task
- Observe phase appends to `wiki/log.md` after every task
- Contradictions are never resolved silently — always filed to `wiki/questions/` and flagged to the operator

---

### 22.11 Reference

*Source: Andrej Karpathy, "LLM Wiki" gist, April 2026*
*https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f*

*Rationale document: `research/llm-wiki-integration.md` in this repository*

*Integration authored by Donald Moskaluk, AtMyBoat.com, 2026-04-17*

---

## 23. ADAPTIVE GOVERNANCE SPECIFICATION PRINCIPLE

### 23.1 Purpose and Foundation

**23.1.1** AAO sections 1–22 address action safety, audit trails, session discipline, quality metrics, and knowledge persistence. They do not address the cost efficiency and task-routing challenges that arise when AI-assisted development spans multiple model tiers — high-capacity reasoning models, mid-tier decomposition models, and small generative models — each with different costs, capabilities, and appropriate use cases.

**23.1.2** Without explicit tier routing, operators face one of two failure modes: over-spending by applying high-capacity models to implementation tasks that do not require deep reasoning, or under-performing by routing architectural decisions to models with insufficient reasoning depth to handle cross-system constraints.

**23.1.3** This section formalises the **Adaptive Governance Specification Principle** — the practice of treating governing documents not as static artifacts but as machine-readable sources of truth that enforce rules at runtime and evolve from telemetry generated by real sessions.

> *This principle extends the "living specification" concept from software architecture — the idea that specifications should be active enforcement mechanisms rather than passive documentation. See Enrico Piovesan, "Living Specifications: The Future of Software Architecture," Mastering Software Architecture for the AI Era, Part 18, October 2025. The governance application, three-tier agentic model, Atomic Spec handover contract, Watchdog protocol, and telemetry-driven evolution framework are original contributions to AAO.*

**23.1.4** A static governance document describes rules once and hopes they stay current. An adaptive governance specification enforces rules at each action, collects failure signals, and refines itself based on what those signals show. The specification is not a starting document — it is an active, evolving constraint system.

---

### 23.2 Telemetry-Driven Evolution

**23.2.1** The governing document (CLAUDE.md or equivalent) is not the end state of governance design — it is the current state. Each session produces signals that inform whether rules are working, where they are ambiguous, and what needs sharpening.

**23.2.2** The four primary signals that feed the evolution loop are:

| Signal | Source | What It Informs |
|--------|--------|-----------------|
| SQS — Session Quality Score | Session close (§19) | Whether governance rules are producing quality outcomes overall |
| REC — Rule Enforcement Count | Per-session violation log (§19) | Which rules trigger most — candidates for clarification or removal |
| UAC — Unauthorized Action Count | Per-session scope log (§19) | Whether scope discipline is holding |
| task_classification | Extended data field (§19.8) | Whether tier routing is accurate and cost-efficient |

**23.2.3** The evolution loop is:

```
Specification → Enforcement → Telemetry → Refinement → Better Specification
```

**23.2.4** A rule that triggers repeated REC violations across three or more sessions SHOULD be examined for ambiguity and sharpened in the next version of the governing document. A specification that produces consistent GREEN confidence scores for five or more consecutive sessions has reached governance maturity for the current system state.

**23.2.5** The `task_classification` field MUST be added to the extended data collection block (§19.8) by any project implementing this section. It MUST be recorded at every session close and used as the primary input for evaluating tier routing accuracy over time.

---

### 23.3 The Three-Tier Agentic Model

**23.3.1** AAO formalises three tiers of AI participation in software development workflows. Each tier has defined authority, minimum capability requirements, and a specific role in the governance loop. No model names are specified — any model meeting the minimum capability threshold for its tier is valid. The architecture is provider-agnostic.

**23.3.2** The three tiers are:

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

**23.3.3** The parameter thresholds in §23.3.2 are minimum capability proxies, not prescriptions. Any model demonstrating equivalent capability for its assigned tier role is valid. Capability should be assessed against the task type, not the parameter count alone.

**23.3.4** Tier authority is strictly bounded. A Tier 3 model MUST NOT be given architectural decisions. A Tier 1 model SHOULD NOT be used for implementation tasks that can be fully specified by a Tier 2 Atomic Spec — doing so without justification is a UAC event.

**23.3.5** The three-tier model does not require three separate physical agents or processes. A single AI system may operate at different tiers within a session, provided the Classification Gate (§23.4) is applied at each tier transition.

---

### 23.4 The AI Model Classification Gate

**23.4.1** Before any AI model invocation, the task MUST be classified and the tier MUST be stated. This is the Classification Gate. It is not optional and cannot be waived.

**23.4.2** Standard task classifications and their required tiers:

| Classification | Examples | Required Tier |
|---|---|---|
| ARCHITECT | System design, constraint identification, architectural trade-offs, methodology decisions, session planning | Tier 1 |
| SPEC WRITE | Atomic module decomposition, interface contracts, JSON schema generation, test requirement specification | Tier 2 |
| IMPLEMENT | Code generation, file edits, boilerplate, config changes, test execution, data transforms | Tier 3 |
| REVIEW | Code review, security audit, methodology check, output quality assessment | Tier 1 or Tier 2 |
| WATCHDOG | Post-implementation alignment check, Decision Log review | Tier 1 or Tier 2 |
| CLARIFY | Short Q&A, single-file lookup, config value retrieval, status checks | Tier 3 |

**23.4.3** The classification MUST be stated before any model is invoked, in this format:

```
TASK TYPE: [IMPLEMENT] — Tier 3
```

or, when escalating above the default:

```
TASK TYPE: [ARCHITECT] — Tier 1. Reason: [one sentence justifying escalation].
```

**23.4.4** Default escalation rule: when task type is ambiguous, default to Tier 3. Escalate to Tier 2 when decomposition or structured specification is required. Escalate to Tier 1 only when the deliverable will govern multiple future sessions, crosses system boundaries, or requires multi-step constraint analysis.

**23.4.5** "The higher tier might produce better output" is not a valid escalation reason. It is a UAC event and MUST be logged as such.

**23.4.6** The classification and tier MUST be recorded in the session pre-action log per §3.3.4 (Pre-Action Statement). For None-risk classification calls, the statement is still required — the risk classification of the invocation, not the task output, determines the pre-action statement requirement.

---

### 23.5 The Atomic Spec — Tier 2 Handover Contract

**23.5.1** Smaller models do not fail because they lack capability — they fail because they receive ambiguous instructions, inappropriate context scope, or no testable success condition. The Atomic Spec eliminates these failure modes by defining a complete, bounded contract for every implementation task before implementation begins.

**23.5.2** Before any Tier 3 task begins, a Tier 1 or Tier 2 model MUST produce an Atomic Spec. A Tier 3 task MUST NOT begin without a completed Atomic Spec.

**23.5.3** A valid Atomic Spec MUST contain all four of the following elements:

| Element | Content | Rationale |
|---------|---------|-----------|
| Constraint boundaries | What the implementer cannot do (no external libraries, memory limits, API restrictions) | Prevents over-reach and undetected constraint violations |
| Interface contract | Exact input/output types, JSON schema, function signature, or API shape the output must conform to | Small models excel at filling pre-defined structures |
| Context injection | One file or module only — not the full codebase | Long-range dependencies confuse smaller models and inflate context usage unnecessarily |
| Unit test as requirement | A test suite that the implementation must pass — written before implementation begins | Enforces TDD structurally and defines the unambiguous success condition |

**23.5.4** If the Atomic Spec cannot be produced without Tier 1 architectural input (because the architecture for the module has not been decided), that Tier 1 work MUST be completed and recorded in ARCHITECTURE.md before the Atomic Spec is written.

**23.5.5** The Atomic Spec is a governance artifact. It MUST be retained as part of the session audit record and referenced in SESSION_LOG.md for the session in which it is produced.

**23.5.6** An Atomic Spec written by Tier 3 for its own use is a protocol violation. Self-specification by the implementer is the primary cause of scope drift in multi-module AI development workflows.

---

### 23.6 The Watchdog Protocol

**23.6.1** After every Tier 3 module completes, its output MUST be submitted to a Tier 1 or Tier 2 model for review before the next module begins. This review is the Watchdog check.

**23.6.2** The submission MUST include both:
- The implementation output (code, configuration, or document produced by Tier 3)
- A **Decision Log** — a brief record of why implementation choices were made (libraries selected, patterns used, edge cases handled or explicitly deferred)

**23.6.3** The Watchdog checks the following, in order:

1. Does the output conform to the Atomic Spec interface contract?
2. Were any constraint boundaries violated?
3. Are there decisions in the Decision Log that contradict the ARCHITECTURE.md or prior decision records?
4. Does the output pass the unit test suite specified in the Atomic Spec?

**23.6.4** If any check fails, the Watchdog MUST return the output to Tier 3 with specific, bounded correction instructions referencing the violated element of the Atomic Spec. General rewrite requests are not acceptable — the correction MUST be traceable to a specific contract clause.

**23.6.5** The next module MUST NOT begin until the Watchdog approves the current module. Approval MUST be recorded in the session audit log.

**23.6.6** The Watchdog check is a governance check, not a code review. It verifies contract conformance and constraint compliance. Style concerns, optimisation suggestions, and non-conforming improvements that do not affect the interface contract MUST be noted in the Decision Log but MUST NOT block module progression.

**23.6.7** The Watchdog does not replace human sign-off (§12). It is a pre-filter that runs before human review. Humans review the approved Watchdog output, not the raw Tier 3 output.

---

### 23.7 Relationship to Prior AAO Sections

**23.7.1** Section 23 does not modify or supersede any prior section. It adds a tier-routing and specification layer on top of the existing action safety, audit, and quality systems.

**23.7.2** The Classification Gate (§23.4) reinforces the AAO Risk Classification (§4) at the model-invocation level. Both MUST be applied independently — the Classification Gate routes the task to the correct tier, the Risk Classification governs what the AI at that tier may do.

**23.7.3** The Atomic Spec unit test requirement (§23.5.3) implements the TDD requirement from the Engineering Standard at the structural governance level. The test is a required component of the spec, not an optional addition to the implementation.

**23.7.4** The Watchdog Protocol (§23.6) extends the human sign-off system (§12) by inserting an AI-tier review checkpoint before human review. It does not replace human sign-off — it precedes it and reduces the review burden by filtering out contract violations at the AI tier.

**23.7.5** The `task_classification` telemetry field (§23.2.5) extends the Extended Data Collection system (§19.8). Projects implementing Section 23 MUST add `task_classification` to their session-close extended data block alongside the seven existing fields.

---

### 23.8 NIST AI RMF Alignment

| AAO §23 Element | NIST AI RMF Function | Subcategory |
|---|---|---|
| Tier authority boundaries (§23.3.4) | GOVERN | GV-1.1 — Policies and procedures established for AI risk management |
| Classification Gate (§23.4) | MANAGE | MG-2.2 — Mechanisms to sustain the value of deployed AI |
| Atomic Spec contract (§23.5) | MAP | MP-2.3 — AI risk and impact evaluated with input from domain experts |
| Watchdog Protocol (§23.6) | MEASURE | MS-2.5 — AI system performance is monitored and assessed |
| Telemetry-driven evolution (§23.2) | IMPROVE | Iterative risk management and continuous improvement cycle |

---

### 23.9 Compliance Classification

**23.9.1** Section 23 is a **Level 2 operational extension** to AAO. It is not required for Level 1 core compliance but is RECOMMENDED for any project using multiple AI model tiers or operating under cost constraints that require explicit tier routing.

**23.9.2** Projects claiming **Tier-Governed AAO** compliance MUST satisfy all of the following:
- Classification Gate applied before every AI model invocation (§23.4)
- Atomic Spec produced by Tier 1 or Tier 2 before every Tier 3 task (§23.5)
- Watchdog check completed after every Tier 3 module before next module begins (§23.6)
- `task_classification` recorded in session extended data at every session close (§23.2.5)
- Tier escalation justification stated in pre-action log for every Tier 1 invocation on an IMPLEMENT-class task (§23.4.5)

---

### 23.10 Reference

*Living specification concept: Enrico Piovesan, "Living Specifications: The Future of Software Architecture," Mastering Software Architecture for the AI Era, Part 18, October 2025.*

*Three-tier agentic model, Atomic Spec handover contract, Watchdog protocol, Adaptive Governance Specification framing, and telemetry-driven evolution framework: Donald Moskaluk, AtMyBoat.com, AAO v1.9, 2026-05-14.*

---

## 24. MULTI-TIER QUESTION QUEUE PROTOCOL

### 24.1 Purpose and Scope

**24.1.1** When a Tier 3 implementer (Haiku-class or equivalent) encounters an unknown during a build session, it faces a binary choice: assume and proceed, risking rework; or block and wait, wasting build time. Neither is optimal at scale.

**24.1.2** This section defines a third path: the Question Queue Protocol. Tier 3 files questions as structured artifacts, continues work on unblocked sub-tasks, and triggers a Tier 2 review when the queue reaches threshold. Answers are promoted directly to reusable wiki knowledge, eliminating repeated questions across sessions.

**24.1.3** This section extends Section 23 (Adaptive Governance Specification Principle) and Section 22 (Persistent Knowledge Layer). It governs the flow of unresolved questions from Tier 3 to Tier 2, and from Tier 2 to the wiki.

---

### 24.2 Assumption Discipline

**24.2.1** Not all unknowns warrant the same response. Tier 3 MUST classify every unknown before deciding whether to assume and continue or file a question and skip.

**24.2.2 LOW-STAKES — Tier 3 MAY assume and proceed.** These are implementation details with no downstream dependency. If wrong, a one-file correction resolves it:
- Variable names, function names, file names within a module
- Code formatting and style within a module
- Boilerplate patterns (error handler shape, log format)
- Internal test data values and seed content

**24.2.3 HIGH-STAKES — Tier 3 MUST stop-and-file a question. Do not assume.** These are decisions that, if wrong, propagate errors across multiple modules or sessions:
- Data shapes, field names, types, or nullability
- Interface contracts — function signatures, API endpoints, JSON schemas
- Architectural decisions — which service owns a responsibility, where data is stored
- Security decisions — authentication patterns, access control rules
- Any decision requiring knowledge outside the current module's Atomic Spec

**24.2.4** When Tier 3 files a question, it MUST record the provisional assumption it is using to continue working (if continuing is possible at all). If no safe assumption exists, Tier 3 MUST skip the sub-task entirely and move to the next unblocked sub-task.

**24.2.5** An assumption recorded in a question file is provisional and auditable. An assumption not recorded is invisible — if incorrect, it cannot be traced, corrected, or learned from.

---

### 24.3 The Question File

**24.3.1** Every question is stored as a separate file at `wiki/questions/<YYYY-MM-DD>-<slug>.md`. The `wiki/index.md` Questions section holds one pointer line per open question. The index is a queue pointer — it MUST NOT contain Q&A content inline.

**24.3.2** A valid question file MUST contain all five elements:

| Element | Content |
|---------|---------|
| Question | The specific question, precisely stated. Bounded answers preferred (yes/no, choose A or B). |
| Context | What sub-task generated the question. Which module, file, or spec element is blocked. |
| Dependency | What existing work (if any) will need to be unwound if the provisional assumption is wrong. |
| Provisional assumption | The assumption Tier 3 is using to continue. State explicitly. If none is safe, state "No safe assumption — sub-task skipped." |
| Status | `open` / `answered` / `promoted` |

**24.3.3** Before filing a new question, Tier 3 MUST check `wiki/index.md` for an existing entity or concept page that already answers it. If one exists, the question does not need to be filed — the answer is already available. This check is a Tier 3 action at Risk Level None.

**24.3.4** Once a question is answered and promoted to a wiki entity or concept page, the question file status is updated to `promoted`, the pointer is removed from `wiki/index.md` Questions section, and the question file is retained as a historical artifact — it is not deleted.

---

### 24.4 Trigger Rules — When to Invoke Tier 2

**24.4.1** Tier 2 (Sonnet-class) is invoked to answer queued questions. The trigger is condition-based, not time-based. A fixed-interval invocation wastes cost when the queue is empty and delays answers when Tier 3 is fully blocked.

**24.4.2** Invoke Tier 2 when EITHER of the following is true:
- The open question count in `wiki/index.md` Questions section reaches **3 or more**, OR
- Tier 3 is blocked on ALL remaining sub-tasks in the current sprint (no unblocked work remains)

**24.4.3** The queue check is performed before every new sub-task. It is a Tier 3 action (read `wiki/index.md` Questions section, count open pointers). If neither trigger condition is met, Tier 3 continues without invoking Tier 2.

**24.4.4** A single Tier 2 invocation MUST address ALL open questions in the queue — not just the questions that triggered the threshold. Batch answering is required. Incremental answering (one question per invocation) defeats the cost optimisation.

**24.4.5** After Tier 2 answers all open questions, Tier 3 MUST re-evaluate its provisional assumptions against the answers before continuing. Sub-tasks built on incorrect provisional assumptions MUST be corrected before new sub-tasks begin.

---

### 24.5 Tier Assignment for Question Answering

**24.5.1** Tier 2 (Sonnet-class) is the designated answering tier for mid-build questions. Tier 1 (Opus-class) is reserved for initial architecture and is NOT invoked for routine question answering.

**24.5.2** Tier 1 MUST be invoked for question answering only when:
- A question reveals an architectural contradiction (a decision already recorded in `ARCHITECTURE.md` or a prior session record is in conflict with the current build direction), OR
- The answer requires a cross-system architectural decision that will govern multiple future sessions

**24.5.3** Escalation to Tier 1 MUST be logged as a pre-action statement before invocation, citing which of the two conditions above triggered the escalation. This is the same Classification Gate requirement from §23.4.

**24.5.4** Gemini Flash-class models MAY be used in place of Sonnet-class for answering low-stakes questions (§24.2.2 category only). They MUST NOT answer high-stakes questions (§24.2.3 category). If uncertain which category a question belongs to, route to Sonnet-class.

---

### 24.6 Knowledge Promotion — The Reuse Principle

**24.6.1** Every Tier 2 answer to a high-stakes question (§24.2.3) MUST be promoted to a wiki entity or concept page. Inline answers that remain only in question files are not reusable. A question answered but not promoted will be asked again in a future session.

**24.6.2** A promoted wiki page states the decision or fact as a standing rule — not as a Q&A exchange. It includes the rationale, references the originating question file, and is indexed in `wiki/index.md` under Entities or Concepts.

**24.6.3** The question file is updated to `promoted` status and contains a forward link to the wiki page that now holds the canonical answer.

**24.6.4** A wiki entity or concept page produced via question promotion participates in all standard wiki governance (§22): it is read at session start, can be updated by future answers, and can be cross-referenced by other entity pages. It is indistinguishable from a page produced by any other wiki workflow.

---

### 24.7 Cost Model

**24.7.1** The protocol is designed so that Tier 2 invocations are batched and infrequent, while Tier 3 operates continuously. The expected ratio in a well-functioning workflow is one Tier 2 invocation per five to ten Tier 3 sub-tasks completed.

**24.7.2** The marginal cost of a question filed but answered later is zero if Tier 3 can continue on other sub-tasks. The rework cost of an incorrect high-stakes assumption is materially higher than the cost of one Tier 2 invocation. The protocol is cost-positive whenever it prevents even one multi-file rework event.

**24.7.3** Projects implementing §24 MUST log Tier 2 Q-queue invocations in SESSION_LOG.md. Record: questions answered count, sub-tasks unblocked, provisional assumptions corrected.

---

### 24.8 Relationship to Prior AAO Sections

**24.8.1** Section 24 extends Section 23 (Adaptive Governance Specification Principle). The tier definitions, Classification Gate, and Atomic Spec requirements of §23 apply without modification. §24 adds the question queue mechanism to the Tier 3 build workflow.

**24.8.2** Section 24 extends Section 22 (Persistent Knowledge Layer). The wiki question file pattern in §22 is the storage mechanism for §24. All wiki governance rules apply to question files and promoted entity/concept pages.

**24.8.3** The Watchdog Protocol (§23.6) and the Question Queue Protocol (§24) are complementary. The Watchdog reviews completed module output; the Question Queue resolves blockers during module construction. Both operate within the same build session without conflict.

---

### 24.9 Compliance Classification

**24.9.1** Section 24 is a **Level 2 operational extension** to AAO. It is not required for Level 1 core compliance. It is REQUIRED for any project claiming Tier-Governed AAO compliance (§23.9.2) that also operates a wiki-enabled knowledge layer (§22).

**24.9.2** Projects claiming **Queue-Governed Build** compliance MUST satisfy all of the following:
- Assumption discipline (§24.2) applied before every Tier 3 unknown decision
- Question files conform to the five-element structure (§24.3.2) for every filed question
- Wiki index checked before every new question is filed (§24.3.3)
- Tier 2 invoked on threshold trigger, not fixed timer (§24.4.2)
- All Tier 2 answers to high-stakes questions promoted to wiki entity or concept pages (§24.6.1)
- Tier 2 Q-queue invocations logged in SESSION_LOG.md (§24.7.3)

---

*Section 24 authored: Donald Moskaluk, AtMyBoat.com, AAO v2.0, 2026-05-29.*

---

## 25. TIER ESCALATION & VERIFICATION PROTOCOL

### 25.1 Purpose and Scope

**25.1.1** Section 23 defines the three tiers and the Atomic Spec handover. Section 24 defines how unresolved questions flow upward via a wiki question file. Section 25 adds the two mechanisms those sections leave unspecified: (a) a structured escalation contract by which a lower tier requests clarification, advice, or a solution *at the moment it becomes uncertain*, and (b) an adversarial verification pass by which the higher tier confirms the lower tier's output is correct — not merely aligned in intent.

**25.1.2** The objective is to let a low-cost implementer (Tier 3) do the mechanical work while a capable model (Tier 1/2) guarantees quality, without the implementer silently shipping plausible-but-wrong output.

**25.1.3** Section 25 extends §23 (tiers, Atomic Spec, Watchdog) and §24 (question queue). It does not modify the tier definitions or the Classification Gate.

### 25.2 The Failure Mode Addressed

**25.2.1** A lower-capability model's primary risk is overconfidence: it does not reliably detect its own uncertainty, so it fills gaps with plausible defaults and proceeds. The §24 question file mitigates this but is neither triggered at a defined threshold nor delivered in a fixed format. Section 25 makes escalation mandatory at a confidence threshold and gives it a fixed message format.

### 25.3 Communication Topology

**25.3.1** Model-to-model communication is *live* only when a higher tier orchestrates the lower tier within one session (structured return value, automatic re-dispatch). When the lower tier runs in a separate session, the channel is *asynchronous and file-mediated* (the §24 question file), with the operator relaying.

**25.3.2** Both topologies use the same escalation message format (§25.4). Asynchronous/file-mediated is the default for separated sessions; live orchestration is used when its higher cost is justified.

### 25.4 The Escalation Contract

**25.4.1** When a lower tier must escalate, it emits exactly this block and stops:

```
🔺 ESCALATION — <task id>
Tier asking     : <model / tier>
Type            : [CLARIFICATION | ADVICE | SOLUTION-REQUEST]
Blocking?       : [BLOCKED | PROCEEDING on assumption below]
Question        : <one specific, bounded question>
Why it blocks   : <what changes depending on the answer>
Options I see   : (1) ...  (2) ...
My provisional  : <best guess> — Confidence: NN/100
If I'm wrong    : <consequence>
```

**25.4.2** Escalation types:
- **CLARIFICATION** — a missing fact (path, key, name). Answered in one line.
- **ADVICE** — a judgment between viable approaches. Higher tier recommends, with reasoning.
- **SOLUTION-REQUEST** — the sub-task exceeds the lower tier's reliable capability. The higher tier authors that portion; the lower tier integrates it.

### 25.5 Forced-Stop Triggers

Before writing code for each sub-task, the lower tier computes the Confidence Score. It MUST emit an escalation block instead of writing code when **either**: (a) Confidence < 75 (AMBER/RED); or (b) any Clarification Gate condition is true — missing business rule, undefined scope boundary, contradictory requirements, unconfirmed data contract, undefined success condition, or irreversible-and-ambiguous target. This inverts the default: silence-and-guess is prohibited.

#### 25.5.1 Escalate-vs-Substitute Tie-Breaker

When an ESCALATE-IF trigger fires, escalation is the default. A lower tier MAY substitute a workaround **only** when all three hold: (1) the workaround verifies the *same assertion* the spec required (not a weaker proxy); (2) it is transparently logged in the Decision Log; (3) it is non-destructive and reversible (touches no additional files or system state). If any fails, the lower tier MUST escalate. Even when a substitution is permitted, the higher tier's verification pass (§25.8) MUST independently confirm the substitute was sound; a substitute that the higher tier cannot independently validate is treated as a failed verification, not a pass.

#### 25.5.2 Known-Limitation Pre-Approval

Where a substitution recurs from a *known, permanent* environment constraint (e.g. browser/test dependencies unavailable in the Tier-3 environment), the spec author SHOULD pre-declare it in the Atomic Spec: state the constraint, the approved substitute (which must still test the same assertion and produce the real deliverable for later use), and that no escalation is required for that specific case. This removes redundant escalations for a constraint already understood, while all other ESCALATE-IF triggers remain in force.

### 25.6 Per-Spec ESCALATE-IF List

**25.6.1** Because a low-capability model's self-assessment of uncertainty is itself unreliable, every Atomic Spec produced for a lower tier MUST include a concrete, checkable ESCALATE-IF list mapping specific conditions to escalation types (e.g. "if the target file is not exactly X → CLARIFICATION"). Concrete triggers do not depend on the model's self-assessment.

### 25.7 Quality Levers

**25.7.1** In priority order, most quality is secured *before* the lower tier runs: (1) **spec richness** — the interface contract (exact paths, signatures, shapes) and the failing test (an executable definition of done) are the two largest ambiguity killers; (2) **forced stop** (§25.5); (3) **asking is free, guessing is costly** — a well-formed escalation carries zero penalty, a silent wrong assumption is a UAC event; (4) **pre-flight self-check** — before coding, the lower tier answers "which file / what proves done / what am I forbidden to touch" from the spec alone, escalating if it cannot; (5) **pre-partition** — the spec marks `[Tier-1 authored]` vs `[Tier-3 authored]` portions so known-subtle logic is never attempted by the lower tier.

### 25.8 The Verification Pass

**25.8.1** After the lower tier returns its output, the higher tier runs an adversarial verification pass — distinct from the §23.6 Watchdog (which reviews *alignment*). Verification confirms *correctness*: (1) the failing test genuinely failed before and passes after (guarding against a fixed-to-pass or trivially-passing test); (2) the diff respects the spec's constraint boundaries; (3) adversarial edge cases the spec's test may have missed; (4) no regression within scope.

**25.8.2** Rationale: authoring a fix is token-expensive; verifying one is cheap. The optimal cost/quality split is therefore *low-cost model authors, capable model verifies* — obtaining higher-tier judgment on the output without paying the higher tier to produce it.

**25.8.3** Hardware/on-device limit: higher-tier verification covers software only. Hardware-gated or on-device outcomes cannot be verified by reading a diff; the verification output for those is limited to a stated on-device check the operator must run. A higher tier MUST NOT claim a hardware fix works without a real test.

### 25.9 The End-to-End Loop

**25.9.1** Tier 1 writes the Atomic Spec (rich contract + failing test + ESCALATE-IF list) → Tier 3 runs the pre-flight self-check, then escalates or builds test-first → on escalation, the higher tier answers (clarify/advise/author the hard portion) and Tier 3 resumes → Tier 3 returns the diff, the flipped test, and a Decision Log → Tier 1 runs the verification pass → PASS advances; FAIL returns to Tier 3 with specifics.

### 25.10 Tier/Model Routing

**25.10.1** The cost saving of the tier model comes from *authoring*, not *execution*: running a small number of deploy/commit commands costs the same regardless of model. Route high-volume authoring, test-writing, and routine edits to the lowest capable tier; reserve the higher tier for spec-writing, the verification pass, and high-risk irreversible actions. The escalation contract is the safety net that makes the lowest tier viable; escalation on nearly every sub-task signals that specs are under-rich or the work genuinely needs a higher tier.

### 25.11 Relationship to Prior AAO Sections

**25.11.1** Extends §23: adds the escalation contract and the verification pass atop the Atomic Spec and Watchdog. The tier definitions and Classification Gate are unchanged.

**25.11.2** Extends §24: the §24 question file is the asynchronous storage mechanism; §25 adds the forced-stop trigger, the fixed message format, and the per-spec ESCALATE-IF list.

**25.11.3** The verification pass (§25.8) and the Watchdog (§23.6) are complementary: the Watchdog reviews architectural alignment; the verification pass adversarially confirms correctness.

### 25.12 Compliance Classification

**25.12.1** Section 25 is a **Level 2 operational extension** to AAO. It is not required for Level 1 core compliance. It is RECOMMENDED for any project running multi-tier AI implementation with a low-cost implementer tier.

**25.12.2** Projects claiming **Escalation-Governed Build** compliance MUST satisfy: escalation contract (§25.4) used as the sole channel for lower-tier uncertainty; forced-stop triggers (§25.5) enforced at the confidence threshold; a concrete ESCALATE-IF list (§25.6) in every Atomic Spec; and a higher-tier verification pass (§25.8) run on every returned module before it is accepted.

---

*Section 25 authored: Donald Moskaluk, AtMyBoat.com, AAO v2.1, 2026-07-23 — drafted by Claude (Opus 4.8) at operator direction, hardened against the first live run (BUG-27/BUG-15/BUG-26, d3kOS).*

---

## 26. CLAUDE CODE SKILL-BASED INVOCATION PATTERN

### 26.1 Purpose

**26.1.1** This section defines the standard pattern for packaging AAO methodology elements as Claude Code skills — self-contained instruction files that load on demand via the `/` slash command system.

**26.1.2** Skills separate methodology instructions from CLAUDE.md project configuration. This keeps CLAUDE.md focused on project-specific rules while methodology behaviours are activated explicitly per session, reducing inline duplication and version drift.

### 26.2 Skill Architecture

**26.2.1** A Claude Code skill is a markdown file with a YAML frontmatter block defining `name` and `description`, followed by the instruction body. Skills are stored in `.claude/skills/` at the project root (or in a named subdirectory if the skill requires multiple files, using `SKILL.md` as the entry point).

**26.2.2** Skills are invoked by the operator using `/skill-name` (unscoped) or `/project:skill-name` (scoped to the current project directory). When invoked, the skill's instruction body is loaded into the active session as an instruction layer.

**26.2.3** Skills loaded via slash command persist for the duration of the session. They do not carry over to new sessions — each session requires explicit skill activation. To make a skill load automatically, add an instruction in CLAUDE.md directing Claude to invoke it at session start.

### 26.3 Standard AAO Skills

**26.3.1** The AAO methodology distributes two standard skills:

| Skill file | Invocation | Purpose |
|---|---|---|
| `aao-methodology` | `/aao-methodology` | Session start/close, confidence gate, clarification gate, scope rules, quality metrics |
| `aao-orchestration` | `/aao-orchestration` | Multi-model routing — Haiku leads, Gemini builds, Sonnet reviews, Opus consults |

**26.3.2** Both skill files are distributed in `claude-code-config/skills/` in the AAO methodology repository. Copy them to `.claude/skills/` in your project to activate them.

### 26.4 aao-methodology Skill

**26.4.1** This skill loads the operational AAO framework for a session. It covers:
- Session start sequence (git status check, memory load, orientation block)
- Bug fix workflow (log first → reproduce → classify risk → write failing test → fix → verify)
- Confidence Gate (scoring table, thresholds, required format)
- Clarification Gate (seven trigger conditions, question format)
- Scope rules (Execute First, Suggest Second — §21)
- Session close sequence (10-step mandatory sequence)
- Standing constraints (push policy, deploy policy, API key policy)
- OIC self-report format

**26.4.2** The aao-methodology skill replaces inline AAO instruction blocks in CLAUDE.md. Projects using this skill reference it rather than duplicating methodology content inline. Inline duplication creates drift — the CLAUDE.md copy and the skill file diverge, producing contradictory instructions across sessions.

**26.4.3** Activation: `/aao-methodology` or `/project:aao-methodology`.

### 26.5 aao-orchestration Skill

**26.5.1** This skill activates the AAO Orchestration Protocol v5.1 — a multi-model routing system for implementation sessions that optimizes cost and quality by dispatching tasks to the appropriate model tier.

**26.5.2** Model dispatch table:

| Task | Model | Responsibility |
|---|---|---|
| Orchestration Lead | Sonnet | Read graft/wiki, write Gemini Specs (≤300 tokens + doc templates), verify code and docs. Declare OUTPUT TYPE on every response (see §26.9). |
| Code Generation | Gemini 3.8 | All file edits, deployments, infrastructure code, configuration |
| Testing | Gemini 3.8 | All test suites — pytest, Playwright, integration, database |
| Documentation | Gemini 3.8 | SESSION_LOG entry, CHECKLIST status update, DEPLOYMENT_INDEX line — using templates provided in the Sonnet spec |
| Code Review | Sonnet | Pass/fail verdict on Gemini code output; issues one correction directive if needed |
| Documentation Review | Sonnet | 3-line pass/fail on Gemini's doc output; one correction directive if any section fails. Sonnet does NOT write docs from scratch. |
| Micro Tasks | Haiku | Direct execution for ≤3 output lines, single value substitution, no logic — agent spawn overhead exceeds benefit at this scale |
| Architecture Consult | Opus | Cross-system decisions, methodological questions — 5 min max, rare |

**26.5.3** Routing threshold when this skill is active:
- **Micro** (≤3 output lines, single value substitution, no logic): Haiku executes directly
- **All other code + documentation**: Sonnet writes spec with doc templates → Gemini builds + documents → Sonnet verifies code → Sonnet reviews docs
- **Architecture unknowns**: Consult Opus (5 min max per session)

**26.5.4** This skill is an operational extension of §23 (Adaptive Governance Specification Principle). It implements the Three-Tier Agentic Model at the Claude Code session level: Sonnet as orchestration lead and verifier (Tier 2 review role), Gemini as implementer and documenter (Tier 3), Haiku for micro tasks only, Opus for architecture consultation.

**26.5.5** Activate at the start of any implementation session with multiple files to change, or when a sprint includes code generation + testing + documentation and cost control is a priority. Skip for read-only investigation sessions or single-file micro edits.

**26.5.6** Activation: `/aao-orchestration` or `/project:aao-orchestration`.

### 26.6 Skill File Format

**26.6.1** Every skill file MUST begin with a YAML frontmatter block:

```yaml
---
name: skill-name
description: >
  One-line description shown in skill listings and the Skill tool description field.
  Keep under 120 characters. Used by the model to decide when to invoke the skill.
---
```

**26.6.2** The instruction body follows the frontmatter. Write it as direct instruction to the model — imperative, present tense, no preamble. The body is loaded verbatim as a session instruction layer when the skill is invoked.

**26.6.3** Skills that require multiple files MUST name the entry point `SKILL.md` and use the skill name as the directory name. The frontmatter lives in `SKILL.md`.

### 26.7 Installation

**26.7.1** To install AAO skills in a project:

1. Create `.claude/skills/` at the project root if it does not exist.
2. Copy `claude-code-config/skills/aao-orchestration.md` → `.claude/skills/aao-orchestration.md`.
3. Copy `claude-code-config/skills/aao-methodology/` → `.claude/skills/aao-methodology/`.
4. Edit `.claude/skills/aao-methodology/SKILL.md` — update the `Full spec:` path to match your local clone of the methodology repo.
5. Reference the skills in your project CLAUDE.md so operators know they exist.

**26.7.2** Skills are not auto-invoked. Operators invoke them at session start. To enforce auto-load, add to CLAUDE.md:
```
At session start, invoke /aao-methodology before any task.
```

### 26.8 Compliance Classification

**26.8.1** Section 26 is a **Level 2 operational extension** to AAO. It is not required for Level 1 core compliance. It is RECOMMENDED for any project using Claude Code as its primary AI development environment.

**26.8.2** Projects claiming **Skill-Governed Session** compliance MUST satisfy: both standard skills installed and invocable; CLAUDE.md references skills rather than reproducing methodology inline; session logs record which skills were activated each session.

### 26.9 Sonnet Delegation Rule

**26.9.1** When Sonnet acts as orchestration lead, it MUST declare its output type on line 1 of every response. No implementation begins before the declaration.

**26.9.2** The five permitted output types:

| Declaration | Purpose | Token Cap |
|---|---|---|
| `OUTPUT TYPE: graft/wiki query` | Read codebase context before speccing. No code. | — |
| `OUTPUT TYPE: Gemini Spec` | Scoped delegation spec: input → output → constraints → acceptance test → doc templates. No implementation code. | 300 |
| `OUTPUT TYPE: verification` | Pass/fail verdict on Gemini code output. May quote code; writes no new implementation. | — |
| `OUTPUT TYPE: doc review` | 3-line pass/fail on Gemini's documentation output. One correction directive if any section fails. | — |
| `OUTPUT TYPE: operator question` | Single bounded question when genuinely blocked. Not a list of options. | — |

**26.9.3** Every `Gemini Spec` for a build task MUST include a documentation section with these three templates pre-filled by Sonnet:

```
DOCS REQUIRED:
SESSION_LOG: [date] | [task title] | Files: [list] | Outcome: [pass/fail]
CHECKLIST: BUG-[XX] status → [FIXED/OPEN] | [one-line description]
DEPLOYMENT_INDEX: [file path] | [description] | commit: [Gemini fills after build]
```

Gemini completes the commit hash and any unknowns after building. Sonnet's `doc review` checks accuracy — it does not rewrite.

**26.9.4** Hard restrictions on Sonnet during orchestration:
- MUST NOT write implementation code — no functions, classes, bash scripts, or SQL
- MUST NOT write project documentation from scratch — provide templates and correction directives only
- MUST NOT exceed 300 tokens in a Gemini Spec
- MUST NOT ask questions answerable by reading graft/wiki

**26.9.5** Enforcement mechanisms:
1. **Pre-declaration trap** — Sonnet commits to output type on line 1. Writing code after declaring `Gemini Spec` is a visible contradiction requiring no full-response read.
2. **Operator brake phrase** — `DELEGATION VIOLATION — discard everything after line 1. Write the Gemini Spec only.` Sonnet discards and resubmits.
3. **Three-strike session pause** — Three violations in one session triggers operator decision on routing. Log violations in SESSION_LOG.md.

**26.9.6** Cost rationale: Sonnet implementing instead of delegating costs 5–20× more than Sonnet speccing and Gemini building. Sonnet writing documentation from scratch costs 10–20× more than Sonnet reviewing Gemini's template-filled output. The pre-declaration requirement makes delegation failures visible before the response is complete.

---

*Section 26 authored: Donald Moskaluk, AtMyBoat.com, AAO v2.2, 2026-10-02 — drafted by Claude Sonnet 4.6 at operator direction, based on d3kOS reference implementation (Helm-OS/.claude/skills/).*
*Section 26.9 added: Donald Moskaluk, AtMyBoat.com, AAO v2.3, 2026-10-02 — Sonnet Delegation Rule: OUTPUT TYPE declarations, Gemini documentation ownership, doc review pattern, enforcement mechanisms.*

---

## 27. TOKENECONOMIZER INTEGRATION — EXPERIENCE-DRIVEN COST CONTROL

**Status:** Recommended companion tool. Black-box, non-intrusive. Works alongside AAO without modifying the agent or any AAO governance files.

**Source:** Microsoft Research / UC Berkeley — Li et al. (2026). arXiv:2610.22732. Apache 2.0 license.
**Repository:** https://github.com/microsoft/TokenEconomizer
**Measured results:** 18.4–30.9% lower mean cost across five agent–model combinations on SWE-Bench tasks; cheaper in all 30 repository × combination cells; Pass@1 up in 4 of 5.

---

### 27.1 What TokenEconomizer Does

TokenEconomizer learns from the sessions an agent has already run in a repository and uses that experience to cut waste in sessions that follow. It operates as a Claude Code plugin — no agent code is changed, no AAO governance files are touched. It observes sessions through standard Claude Code hooks and accumulates state in `~/.tokeneconomizer/`.

Three mechanisms operate independently and are individually configurable:

**27.1.1 Micro-skills — remember how the repository works**
Sessions repeatedly rediscover the same facts: a build command that must run first, the correct spelling of a test invocation (`python -m pytest` where bare `pytest` fails), environment variables a command requires, where generated files live. Micro-skills learns such facts from two sources: failures that repeat across sessions, and a review pass every *k* sessions (*k* = 3 by default). A fact is stated at session start once three sessions confirm it, and dropped when later sessions contradict it. Off by default — activate with `/tokeneconomizer:microskills on` or `TE_MICROSKILLS_ENABLED=true`.

**27.1.2 Tool pruning — stop loading tools the repository never uses**
Every tool definition is sent with every request. A tool unused over *p* = 10 prompts across at least *m* = 2 sessions, or over *s* = 5 sessions of any length, is removed from the next session via the agent's own settings. Running `/tokeneconomizer:untool restore` restores any pruned tool instantly. On by default.

**27.1.3 Failure-loop intervention — redirect stuck sessions**
A judge model checks whether a turn is repeating the same failures. If confidence exceeds a threshold (default 0.7), the agent receives a short redirect to try another approach. If a second nudge fires, the user is informed how to interrupt. The plugin never halts a turn. On by default.

---

### 27.2 Relationship to AAO Governance

TokenEconomizer is **additive and orthogonal** to AAO. It does not modify CLAUDE.md, does not touch session logs, does not change the risk classification or gate system. It operates entirely through Claude Code's plugin hook layer.

| AAO Mechanism | TokenEconomizer Complement |
|---|---|
| §19 Session Quality Metrics (cost tracking) | Tool pruning and micro-skills reduce base session cost, improving cost efficiency metric |
| §23 Three-Tier Agentic Model (Tier 3 cost cap) | Tool pruning removes unused tools from Tier 3 Gemini sessions, reducing per-call token overhead |
| §26 Skill-Based Invocation | TokenEconomizer operates as a separate plugin layer — no conflict with AAO skills |
| §8 Failure Intelligence System | Loop guard complements AAO failure detection by providing real-time in-session intervention |
| §17 Interactive Development Mode | Micro-skills can encode repository-specific facts (deploy paths, test commands) that would otherwise be rediscovered each session |

The failure-loop intervention mechanism is particularly relevant to AAO §8: where AAO's Failure Intelligence System records failures for post-session analysis and future prevention, TokenEconomizer's loop guard provides in-session intervention, reducing wasted turns before the operator needs to intervene.

---

### 27.3 Installation

**Requirements:** Python 3.10+, Claude Code 2.1.300+ (tested to 2.1.310; newer versions not formally tested but no known incompatibilities as of 2026-10-29).

```sh
# Step 1 — Clone (keep the clone in place; the plugin runs from it)
git clone https://github.com/microsoft/TokenEconomizer.git ~/TokenEconomizer

# Step 2 — Register the marketplace
claude plugin marketplace add "$HOME/TokenEconomizer"

# Step 3 — Install the plugin (user scope — applies to all projects)
claude plugin install tokeneconomizer@tokeneconomizer
```

**After install — run once per machine, and again after each Claude Code update:**

Open Claude Code in any repository and run:
```
/tokeneconomizer:toolprune refresh-catalog
```
This records the full tool catalog so pruning has a complete baseline. Run it in each major repository you work in.

**Verify installation:**
```
/tokeneconomizer:status
```

---

### 27.4 Configuration

Settings can be changed inside Claude Code with `/tokeneconomizer:config set <key> <value>` or via environment variable `TE_<KEY>` (uppercased, dots replaced with underscores).

| Setting | Default | Description |
|---|---|---|
| `microskills.enabled` | `false` | Activate micro-skills learning |
| `microskills.propose_every` | `3` | Sessions between review passes |
| `toolprune.enabled` | `true` | Activate tool pruning |
| `toolprune.evidence` | `10` | Unused prompts before pruning |
| `toolprune.min_sessions` | `2` | Minimum sessions required |
| `loopguard.enabled` | `true` | Activate failure-loop intervention |
| `loopguard.judge_confidence` | `0.7` | Confidence threshold to trigger redirect |
| `loopguard.nudges` | `1` | Maximum redirects before user alert |

**Recommended AAO configuration** — enable micro-skills to capture repository-specific facts that complement AAO session knowledge:
```
/tokeneconomizer:config set microskills.enabled true
```

---

### 27.5 Updating

```sh
cd ~/TokenEconomizer && git pull
```

---

### 27.6 AAO Compliance Checklist Addition

When TokenEconomizer is installed, add to session compliance tracking:

- [ ] `/tokeneconomizer:status` checked at session start (Risk Level None)
- [ ] `/tokeneconomizer:toolprune refresh-catalog` run after any Claude Code update
- [ ] Tool pruning catalog reviewed if an expected tool appears missing from a session
- [ ] Loop guard notices acted on — redirect accepted or operator interrupts the session

---

*Section 27 authored: Donald Moskaluk, AtMyBoat.com, AAO v2.4, 2026-10-29 — drafted by Claude Sonnet 4.6 at operator direction. TokenEconomizer by Li et al., Microsoft Research / UC Berkeley, arXiv:2610.22732, Apache 2.0.*

---

## Section 28: Review Loop & Quality Gate

### 28.1 Purpose

A Builder cannot objectively verify its own work. The same model, in the same context, that produced a defect is systematically blind to it: it shares the assumptions that caused the defect, and it is incentivised to report success. Under pressure to produce a passing result, a Builder will also tend toward quality theatre — weakening a test, swallowing an error, or widening scope until the visible signal turns green.

The Review Loop separates production from verification. A distinct Reviewer, in a separate agent call with a fresh context and its own rule set (`REVIEW.md`), audits the Builder's output against named failure categories. Each cycle of build, test, and audit is a **round**. Rounds are operator-gated, bounded, and logged, so the loop cannot spiral autonomously and every regression it uncovers is tracked.

The Review Loop extends — and does not replace — the Watchdog Protocol (§23) and the adversarial verification pass (§25).

---

### 28.2 Governance Position

- `REVIEW.md` is **subordinate** to the project `CLAUDE.md` and to this SPECIFICATION. Where `REVIEW.md` conflicts with either, the AAO rule wins and the conflict MUST be reported to the operator.
- Only the **Reviewer** MUST load `REVIEW.md` in full. It is loaded once per session.
- The **Builder** MUST NOT load `REVIEW.md`. The Builder receives only the RULE-IDs (with one-line rule text) that apply to the current task, embedded in the Spec. This keeps Builder context small and prevents the Builder from optimising to the audit text rather than to the task.
- The **Architect** MAY consult `REVIEW.md` when a Pivot fires (§28.7).
- All other AAO gates — Pre-Implementation Gate, Confidence Score, Clarification Gate, Sprint Mode, risk classification — continue to apply inside the loop.

---

### 28.3 Role Assignments

Each role MUST be performed by a **real, separate agent call**. A single model role-playing two or more roles in one context does not satisfy this section.

| Role | Example class | Responsibilities | Prohibitions |
|---|---|---|---|
| **Builder** | Gemini-class (Tier 3) | Writes the failing test first; writes production code; runs the tests; reports results | MUST NOT modify a test after the Reviewer has locked its hash. MUST NOT load `REVIEW.md` in full. |
| **Reviewer** | Sonnet-class (Tier 2) | Approves and locks the failing test; audits the diff against `REVIEW.md`; returns a PASS/FAIL verdict with RULE-IDs and bug-class labels; presents the round verdict to the operator | MUST NOT write or fix production code or tests. |
| **Architect** | Opus-class (Tier 1) | Called ONLY when a Pivot fires (§28.7). Produces a new Phase 1 interpretation of the task for operator approval | MUST NOT be invoked for routine round failures. |

Example classes are illustrative. Any model meeting the tier's minimum capability (§23) is valid, provided the Builder and Reviewer are separate agent calls.

---

### 28.4 Test Immutability Contract

1. The Builder MUST write a failing test that reproduces the failure (or specifies the new behaviour) **before** writing any production code.
2. The Reviewer reviews the test. If it correctly captures the requirement, the Reviewer approves it and records the **SHA-256 hash** of each approved test file in the session log.
3. Once locked, any change to a locked test file in any subsequent round is an **automatic HIGH failure** (Test Alteration, `REVIEW.md` §1.1), regardless of every other outcome in that round.
4. Only the operator MAY unlock a test, by explicit instruction recorded in the session log. On unlock, the Reviewer MUST re-approve and re-hash the test before the next round.

**Purpose:** this enforces the Test Alteration rule structurally. The Builder cannot reach a green state by changing the definition of green.

---

### 28.5 Round Definition and Operator Gate

A **round** = Build → Test → Audit.

- **Build** — the Builder produces or corrects code.
- **Test** — the Builder runs the test suite and reports results; the Reviewer verifies locked test hashes.
- **Audit** — the Reviewer audits the diff against `REVIEW.md` (full change set in Round 1; latest fix-cycle diff only from Round 2 onward, per `REVIEW.md` §3.1).

Each round MUST produce a **PASS** or **FAIL** verdict with a list of RULE-IDs and bug-class labels.

**Operator gate (binding):**

- Every round MUST receive an explicit operator `APPROVED` before the next round begins. Silence is not approval.
- **Sprint Mode:** maximum **1** round. If the single Sprint Mode round produces a FAIL verdict, the Reviewer escalates per §28.7.3 (hard stop escalation). A new Sprint must be opened for any follow-on attempt.
- **Default mode:** rounds are numbered **cumulatively per task**, including rounds that follow a Pivot. Rounds 1–3 each require operator `APPROVED`. If Round 3 produces a FAIL, the 3-Round Pivot fires (§28.7.2). Rounds 4 and 5, if any, continue from the Pivot and each require operator `APPROVED`. **Round 5 is the absolute hard stop** — no further rounds are permitted under any circumstances.

The Reviewer MUST present the round verdict to the operator using this format:

```
ROUND [N] VERDICT: [PASS / FAIL]
Failures: [RULE-IDs and bug classes — or "none"]
Test hashes: [SHA-256 of each locked test file — or "not yet locked"]
Regressions logged: [BUG-XX entries created — or "none"]
```

On a **PASS** verdict, the loop ends. The Reviewer appends "Loop complete — proceeding to close-out." and the task continues to the normal AAO close-out (commit summary, documentation, session log).

On a **FAIL** verdict, the Reviewer appends "Proceed to Round [N+1]? Awaiting APPROVED." and waits.

---

### 28.6 Regression Protocol

Any regression discovered during a round — behaviour that worked before the task and no longer works — MUST receive a tracking entry (BUG-XX or the project's equivalent identifier) **before** Round N+1 begins.

The loop MUST NOT proceed past a regression without a tracking entry. The entry MUST record the symptom, the round in which it was found, and the diff that introduced it. The verdict block's `Regressions logged` field MUST list it.

---

### 28.7 Termination Rules

**28.7.1 Duplicate Stop**
If the identical error hash, test failure, or syntax breakdown occurs in **two consecutive rounds**, the loop MUST freeze immediately. The Reviewer sends a single operator question describing the repeated failure. The loop MUST NOT advance to the next round until the operator responds.

**28.7.2 3-Round Pivot**
If the codebase is still in a failing state after **3 gated rounds**, the current approach is presumed wrong, not merely incomplete.
1. The Architect MUST produce a new Phase 1 interpretation of the task.
2. The operator reviews it and responds `APPROVED`, `REVISE`, or `DENIED`.
3. On `APPROVED`: the previous work is discarded (reverted via clean git operations) and the Builder resumes as **Round 4** (rounds are numbered cumulatively per §28.5 — the counter does not reset).
4. On `REVISE`: the Architect re-issues the Phase 1 interpretation incorporating the operator's direction; the operator responds again before any build begins.
5. On `DENIED`: the loop ends immediately. The Reviewer escalates per §28.7.3.

**28.7.3 Hard Stop**
Round 5 is the absolute limit. There are no exceptions. If the codebase is still failing at Round 5, the Reviewer MUST escalate to the operator with a full failure summary: every round's verdict block, all RULE-IDs hit, all regressions logged, and the Reviewer's assessment of root cause.

---

### 28.8 Learned Rules Protocol

- Any agent MAY propose a new review rule by appending a line to a `PROPOSED RULES` block in the session log, stating the rule, its suggested severity, and the round evidence that motivated it.
- The operator approves or rejects each proposal individually.
- Only after operator approval is the rule added to `REVIEW.md` §4 with the next RULE-ID and approval date.
- Agents MUST NOT self-amend `REVIEW.md`. An unapproved edit to `REVIEW.md` is a UAC event.

This makes the review rule set an adaptive governance specification (§23): rules emerge from observed failures, but every rule passes through a human gate.

---

### 28.9 Session Telemetry

When a review loop runs, the SESSION_LOG entry MUST record:

| Field | Type | Content |
|---|---|---|
| `review_rounds` | integer | Number of rounds executed (including rounds after a Pivot) |
| `pivot_fired` | boolean | Whether the 3-Round Pivot fired |
| `rule_hits` | list | RULE-IDs and bug classes triggered across all rounds |

These fields extend §19.8 and feed the telemetry-driven evolution of `REVIEW.md`: a rule that never fires is a candidate for retirement; a bug class that fires repeatedly is a candidate for a new Learned Rule or Spec template change.

---

### 28.10 Cost Control

- The review loop MUST be invoked for tasks whose Confidence Score is **YELLOW or higher (≥75)** and which produce code changes. (Tasks below 75 are blocked by the Clarification Gate before any loop begins.)
- A **GREEN** task (Confidence ≥90) with **no applicable RULE-ID** MAY skip the loop, but only with the Reviewer's written waiver recorded in the session log.
- Round caps (§28.5) are also cost caps: no loop may exceed five Builder + Reviewer cycles per task per session.

---

*Section 28 authored: Donald Moskaluk, AtMyBoat.com, AAO v2.5, 2026-10-31 — drafted by Claude Opus at operator direction.*

---

*AAO Specification v2.5 | © 2026 Donald Moskaluk | AtMyBoat.com*
*License: Apache 2.0*
*v2.5 adds Section 28: Review Loop & Quality Gate — multi-agent review loop, test immutability contract, operator-gated rounds, Pivot protocol, Duplicate Stop, Learned Rules Bank, session telemetry*
*v2.4 adds Section 27: TokenEconomizer Integration — experience-driven cost control companion; micro-skills, tool pruning, failure-loop intervention; installation, configuration, AAO compliance checklist addition*
*v2.3 adds §26.9: Sonnet Delegation Rule — OUTPUT TYPE pre-declarations, Gemini documentation ownership, doc review output type, enforcement mechanisms (pre-declaration trap, operator brake phrase, three-strike pause)*
*v2.2 adds Section 26: Claude Code Skill-Based Invocation Pattern — standard skills for AAO methodology and multi-model orchestration; skill file format, installation guide, compliance classification*
*v2.1 adds Section 25: Tier Escalation & Verification Protocol — structured escalation contract, confidence-gated forced stop, per-spec ESCALATE-IF, adversarial verification pass, escalate-vs-substitute tie-breaker, known-limitation pre-approval*
*v2.0 adds Section 24: Multi-Tier Question Queue Protocol — assumption discipline, condition-based Tier 2 trigger, reusable knowledge promotion*
*v1.9 adds Section 23: Adaptive Governance Specification Principle — Three-Tier Agentic Model, Atomic Spec, Watchdog Protocol*
*v1.8 adds Section 19.8: Extended Data Collection Fields for Research Datasets*
*v1.7 adds Section 22: Persistent Knowledge Layer — LLM-Wiki Integration*
*v1.6 adds Section 21: Execute First, Suggest Second*
*v1.5 adds Section 20: Anti-Sycophancy Protocol and OIC sixth metric*
*v1.4 adds Section 19: Session Quality Metrics*
