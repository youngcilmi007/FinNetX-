# AI-Driven GRC Automation

**Purpose:** Document how AI is used in FinNetX to automate and scale GRC operations.

**AI Technologies:** Vertex AI, Gemini, Cloud Natural Language API

---

## Overview

GRC programs often fail because they're manually intensive — someone has to read every issue, classify it, map it to a framework, and write the report. AI changes that. FinNetX uses AI to automate the cognitive work of GRC, so the team focuses on decisions, not data entry.

---

## AI Use Cases in FinNetX

---

### 1. Auto-Classification of GRC Issues

**What it does:** When a new GRC issue is logged, AI reads the description and instantly classifies it by:
- Category (Access Control, Data Protection, Incident, Vendor Risk, etc.)
- Severity (Critical / High / Medium / Low)
- Framework alignment (NIST CSF control, ISO 27001 clause, SOC 2 TSC)
- Recommended owner (based on category)

**How it works:**

```
Issue logged in Google Sheets
       ↓
Zapier triggers Cloud Function
       ↓
Cloud Function calls Vertex AI (Gemini)
       ↓
AI reads issue description and returns classification
       ↓
Google Sheet updated with AI classification
       ↓
Issue routed to correct owner via Zapier
```

**Prompt sent to AI:**
```
You are a GRC analyst. Classify this compliance issue:

Title: {issue_title}
Description: {issue_description}

Return a JSON object with:
- category: one of [Access Control, Data Protection, Incident Response, Vendor Risk, Governance, Physical Security, Network Security]
- severity: one of [Critical, High, Medium, Low]
- nist_csf_control: the most relevant NIST CSF control ID (e.g. PR.AC-2)
- iso27001_clause: the most relevant ISO 27001:2022 clause (e.g. A.9.1)
- recommended_owner: the role that should own this (e.g. Security Lead, Compliance Officer, IT Admin)
- reasoning: one sentence explaining the classification
```

**Example output:**
```json
{
  "category": "Data Protection",
  "severity": "High",
  "nist_csf_control": "PR.DS-1",
  "iso27001_clause": "A.8.3",
  "recommended_owner": "Security Lead",
  "reasoning": "Unencrypted S3 bucket containing customer PII poses immediate data breach risk"
}
```

---

### 2. Anomaly Detection in Risk Register

**What it does:** AI monitors the risk register over time and flags when a risk score changes significantly, a new risk pattern emerges, or risk thresholds are breached.

**How it works:**

```
Risk register updated (monthly or after new risk added)
       ↓
Scheduled Cloud Function runs AI analysis
       ↓
AI compares current state against historical baseline
       ↓
Checks for:
  - Risk scores that increased by 2+ points
  - New risks in a previously stable category
  - Risks approaching "Critical" threshold
  - Correlations between risks (e.g., cloud outage + vendor breach)
       ↓
Alert sent if anomaly detected → Google Sheets notification → owner notified
```

---

### 3. Policy Drafting Assistant

**What it does:** AI generates first-draft compliance policies based on NIST CSF or ISO 27001 requirements. The GRC practitioner reviews and refines — AI does the heavy lifting on structure and content.

**How to use:**

```
Select a framework and control (e.g., NIST CSF PR.AC-2)
       ↓
Feed control description + organization context to AI
       ↓
AI generates a complete policy document:
  - Purpose statement
  - Scope definition
  - Policy statements (with specific requirements)
  - Compliance controls table
  - Evidence requirements
       ↓
GRC practitioner reviews, customizes, and publishes
```

**Prompt template:**
```
Draft a {framework} compliance policy for control {control_id}: {control_description}

Context:
- Organization type: {your industry/org type}
- Current maturity level: {1-5 scale}
- Existing policies: {list any related policies already in place}

Include:
1. Purpose
2. Scope
3. Policy statements (specific, actionable requirements)
4. Compliance controls table with implementation status
5. Evidence requirements for audit
6. Review and update schedule
```

---

### 4. Audit Report Generation

**What it does:** AI compiles all GRC evidence, risk data, and issue logs into a structured audit-ready report for NIST CSF or ISO 27001 assessments.

**How it works:**

```
Trigger: Scheduled (monthly/quarterly) or on-demand
       ↓
AI pulls data from:
  - GRC issue tracker (all resolved issues in period)
  - Risk register (current risk scores and changes)
  - Audit evidence checklist (completion status)
  - Policy documents (version history and updates)
       ↓
AI generates:
  - Executive summary (2 paragraphs)
  - Compliance status by framework domain
  - Key risks and mitigations
  - Findings and remediation summary
  - Evidence coverage assessment
  - Recommendations for next period
       ↓
GRC practitioner reviews and finalizes
       ↓
Report exported as PDF/Markdown for auditors
```

---

### 5. Compliance Mapping Automation

**What it does:** AI maps new risks, issues, or controls to framework requirements automatically — reducing manual mapping errors and ensuring full coverage.

**How it works:**

```
New risk or issue logged
       ↓
AI analyzes description and keywords
       ↓
AI returns:
  - Primary framework (NIST CSF / ISO 27001 / SOC 2)
  - Specific control IDs with confidence score
  - Gaps: which controls don't have evidence yet
       ↓
Google Sheets updated with framework mappings
       ↓
Evidence gaps flagged for follow-up
```

---

## Tools & Setup

| Component | Tool | Cost |
|-----------|------|------|
| AI Model | Vertex AI Gemini | Pay-per-use (~$0.001/1K tokens) |
| Trigger | Cloud Functions | Free tier available |
| Orchestration | Zapier | Free tier available |
| Data storage | Google Sheets | Free |

---

## Security Considerations

When using AI in GRC:

- **Never send PII to AI APIs** without a Data Processing Agreement with the vendor
- **Review AI outputs** — AI assists, humans decide
- **Document AI decisions** — auditors want to know what was automated and how
- **Prompt injection risk** — sanitize any user-submitted text before sending to AI

---

## Benefits

- **Faster classification** — issues classified in seconds instead of hours
- **Consistent mapping** — AI applies the same logic every time
- **Reduced analyst fatigue** — repetitive cognitive work automated
- **Better coverage** — AI catches framework mappings humans might miss
- **Audit trail** — every AI decision is logged with timestamp and reasoning