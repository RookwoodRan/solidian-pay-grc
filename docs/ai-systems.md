---
title: AI system inventory
---

# AI system inventory

Every AI system with purpose, risk level, human oversight and mapped controls. Generated from data/ai-systems.yaml.

*7 rows. Source: `exports/ai-system-inventory.csv`.*

| System ID | Name | Purpose | Model Type | Risk Level | Human Oversight | Third Party | Lifecycle Stage | Owner | Controls |
|---|---|---|---|---|---|---|---|---|---|
| AI-001 | Fraud Scoring Model | Real-time transaction fraud detection and scoring | Gradient-boosted ML model | High | HITL; analyst review required above risk threshold | No | Production | Risk | CTL-014; CTL-015; CTL-016; CTL-018; CTL-020; CTL-036; CTL-038 |
| AI-002 | Underwriting Decision Support | Supports credit and merchant underwriting decisions | ML + rules hybrid | High | HOTL; underwriter approves all declines and high-value approvals | No | Production | Credit Risk | CTL-014; CTL-015; CTL-016; CTL-017; CTL-020; CTL-038 |
| AI-003 | KYC & Document Review Assistant | Automates extraction and anomaly flagging in identity/KYC document review | Vision + LLM hybrid | High | HITL; all flagged and a sample of unflagged cases reviewed by compliance analyst | No | Production | Compliance Operations | CTL-014; CTL-015; CTL-016; CTL-022; CTL-024; CTL-038 |
| AI-004 | Customer Support Copilot | Assists support agents with suggested responses and case summarization | Third-party LLM (foundation model API) | Medium | Post-hoc; agent reviews and edits before sending; no auto-send | Yes | Production | Customer Support | CTL-016; CTL-019; CTL-021; CTL-025; CTL-038 |
| AI-005 | Engineering Copilot | Developer coding assistance (autocomplete, code review suggestions) | Third-party LLM (foundation model API) | Low | None required; developer reviews all suggestions before commit (standard code review) | Yes | Production | Engineering | CTL-019 |
| AI-006 | Operations Alert Triage | Classifies and routes operational alerts and support cases to the correct queue | ML classifier | Low | None required; misrouted items are self-correcting via queue re-triage | No | Pilot | Operations | CTL-014; CTL-018 |
| AI-007 | AI Governance Intake Triage Agent | Performs first-pass triage of new AI/ML use-case intake submissions: checks required intake fields for completeness, flags submissions that look high-risk (new third-party model, sensitive data categories, or autonomous/agentic behavior), and opens a ticket for human review. Does not approve, authorize, reject, or close any submission itself. | LLM agent with scoped tool/API access (foundation model + function-calling) | High | HITL; advisory only; every submission results in a ticket for human review, no auto-approval, auto-rejection, or auto-close path exists | Yes | Pilot | AI Governance | CTL-014; CTL-015; CTL-016; CTL-019; CTL-020; CTL-038 |
