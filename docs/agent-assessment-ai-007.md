# Agent Assessment: AI-007, AI Governance Intake Triage Agent

**Asset:** [`AI-007`](../data/ai-systems.yaml) | **Linked risk:** [`R-012`](../data/risks.yaml) | **Status:** Pilot, under active assessment | **Owner:** AI Governance

This is a worked example of the assessment process an AI governance analyst runs before a new AI/ML use case clears intake: scope the system, identify attack paths against named frameworks, rate inherent risk, map mitigating controls, rate residual risk, and document the decision so it is audit-ready. The subject is a real, working agent built for this portfolio; it is treated here exactly as a submission that arrived through intake would be treated, not as a demo of agent engineering.

## 1. Scope

**What it is.** AI-007 is an LLM-based agent with scoped tool access, built to perform first-pass triage on incoming AI/ML use-case intake submissions. It reads a submission, checks it against required intake fields (ownership, purpose, data use, architecture, vendor, human-oversight model, lifecycle state), flags anything that looks high-risk, and opens a ticket. It does not approve, reject, authorize, or close anything; every output is advisory, routed to a human.

**Trust boundaries.**

| Boundary | What crosses it |
|---|---|
| Submitter to agent | Free-text and structured intake-form content, untrusted |
| Agent to AI System Inventory | Read-only query of existing inventory records |
| Agent to issue tracker | Write: create-ticket only, no update/close permission |
| Agent to Slack | Write: post-notification only, no channel-management permission |
| Agent to foundation-model API | Prompt + retrieved inventory context, sent to an external vendor (see `AS-011`) |

**Agency assessment**, against OWASP's three root causes of Excessive Agency:

| Root cause | Assessment | Why |
|---|---|---|
| Excessive functionality | No | The agent has exactly three tools: read-inventory, create-ticket, post-notification. No update, delete, approve, or close function exists for it to misuse. |
| Excessive permissions | No | Inventory access is read-only; ticket and Slack access are both create-only, scoped identities, not the broad service accounts other systems use. |
| Excessive autonomy | No | Every submission produces a ticket requiring human review before any authorization decision. There is no path from agent output to a production change. |

**Data flow.**

![Trust-boundary diagram for AI-007: an employee submits an AI/ML intake form across a trust boundary into the Solidian Pay network, where the AI-007 agent takes a read-only lookup against the AI System Inventory, logs every tool call to the decision log, creates a draft ticket, and posts a Slack notification; the draft ticket is routed to an AI Governance analyst in the human-approval boundary, who returns the final approve, reject, or escalate determination.](assets/ai007-data-flow.png)

## 2. Threat identification

| Framework | ID | Technique / category | How it applies here |
|---|---|---|---|
| MITRE ATLAS | AML.T0051 (and sub-techniques .000 Direct, .001 Indirect) | LLM Prompt Injection | A submitter crafts intake-form text designed to make the agent mis-report a field, suppress a risk flag, or ignore its instructions (direct); or a referenced document/URL in the submission carries injected instructions (indirect). |
| MITRE ATLAS | AML.T0053 | AI Agent Tool Invocation | If tool-call scoping were ever loosened, this is the technique that would let a manipulated agent invoke a tool outside its intended task, the mechanism behind blast-radius growth. |
| MITRE ATLAS | AML.T0010 | AI Supply Chain Compromise | The agent depends on a third-party foundation-model API; a compromised or substituted model/provider is a supply-chain path into this system. |
| OWASP LLM Top 10 (2026) | LLM01:2026 | Prompt Injection | Same mechanism as AML.T0051; OWASP frames the outcome (disclosure, manipulated output) rather than the technique itself. |
| OWASP LLM Top 10 (2026) | LLM02:2026 | Sensitive Information Disclosure | Inventory records the agent reads may contain confidential system details; a disclosure path exists anywhere that content reaches the ticket, the Slack message, or model-provider logs. |
| OWASP LLM Top 10 (2026) | LLM03:2026 | Excessive Agency | The primary category for an agent with tool access; assessed directly in Section 1. |
| OWASP LLM Top 10 (2026) | LLM04:2026 | Supply Chain | Vulnerable/outdated dependencies in the agent's own tool-calling framework, and the third-party model dependency itself. |

## 3. Inherent risk

**Rating: High (score 16, likelihood 4 x impact 4; see `R-012`).** Driven by the combination of agentic tool use and a fully untrusted input channel (anyone can submit an intake form). Even with a narrow tool scope, prompt injection against an agent that has *any* write capability (ticket creation) carries real impact if a submitter can use it to suppress or distort a risk flag.

## 4. Controls

Existing portfolio controls this maps to: `CTL-014` (AI Inventory & Risk Classification), `CTL-015` (AI Risk Assessment), `CTL-016` (Human Oversight), `CTL-019` (Third-Party & Vendor AI Oversight, since the model provider is external), `CTL-020` (Data Quality & Governance for AI), `CTL-038` (AI System Impact Assessment). Framework mappings for each of those are in `data/controls.yaml`.

This assessment also maps directly to **NIST SP 800-53**, which this repository has not previously crosswalked. The mapping is scoped to this agent rather than added as a repository-wide crosswalk column, since it has only been verified for this one system:

| Control | NIST SP 800-53 | What it covers here |
|---|---|---|
| Least privilege on tool access | AC-6 | Read-only inventory, create-only ticket/Slack, no update/approve/close |
| Non-human identity, scoped credentials | IA-5 | The agent authenticates as its own scoped service identity, not a shared or broad-privilege account |
| Decision logging | AU-2 | Every tool call (allowed, blocked, escalated) is logged |
| Boundary protection on the model-provider call | SC-7 | The prompt sent to the external model is scoped to exclude anything beyond the current submission and the specific inventory fields needed |

**Prevention and mitigation strategies drawn from OWASP's own guidance** (LLM03:2026): minimize tools, minimize tool permissions, avoid open-ended tools, require human approval before any high-impact action, rate-limit tool invocation. All five are implemented here: three fixed tools, each scoped to one verb, human approval gating every ticket, and invocation thresholds that would halt the agent for review if a submission volume spike occurred.

## 5. Residual risk

**Rating: Low-Medium (score 6, likelihood 2 x impact 3; see `R-012`).** Prompt injection against the intake channel cannot be fully eliminated, since the input is inherently untrusted text, but the blast radius is capped: the worst a successful injection can do is produce a misleading ticket, which a human reviewer still evaluates before anything changes in the real inventory or control environment.

## 6. Escalation and decision authority

What's within this assessment's authority: scoping the agent's tools to read/create-only, defining the required intake fields, and flagging the risk level above. **What requires escalation to the AI Governance risk owner, not a unilateral analyst decision:** any request to expand the agent's permissions beyond read/create (for example, letting it auto-close low-risk tickets), any change of the underlying model provider, and any case where a submitter's flagged risk level is contested. Those are risk-acceptance and control-operation decisions, not analyst-level calls.

## 7. Compensating controls and reassessment triggers

- Periodic prompt-injection canary testing against the live agent (scheduled, not one-time).
- Reassessment required if: tool scope changes, the model provider changes, or 180 days elapse since the last assessment, consistent with the currency window already enforced in `policy/rego/ai_deployment_gate.rego` for fairness assessments.
- Decision-log sampling reviewed on the same cadence as `CTL-015`'s quarterly review.

## 8. Documentation and audit trail

Owner: AI Governance. Inherent score: 16 (High). Residual score: 6 (Low-Medium). Framework mapping: `CTL-014/015/016/019/020/038`, ISO/IEC 42001 Annex A references inherited from those controls, NIST AI RMF, and the NIST SP 800-53 mapping in Section 4. Linked records: `data/ai-systems.yaml#AI-007`, `data/risks.yaml#R-012`. This assessment is reviewed on the same 180-day cadence as the repository's other high-risk AI systems.
