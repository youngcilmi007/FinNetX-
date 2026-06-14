# GRC Issue Tracker — Zapier + Google Sheets Integration

**Purpose:** Explain the automation logic routing GRC issues from various sources into a tracked, assignable Google Sheet.

---

## How the System Works

```
Step 1: Issue Identified
        ↓
Step 2: Trigger fires (form submission, email, webhook)
        ↓
Step 3: Zapier receives the event
        ↓
Step 4: Zapier parses and formats the data
        ↓
Step 5: New row added to Google Sheets "GRC Issue Log"
        ↓
Step 6: Owner is notified (email or Slack)
        ↓
Step 7: Issue is tracked through lifecycle → Resolved → Evidence filed
```

---

## Google Sheets Structure

### Sheet 1: GRC Issue Log

| Column | Purpose | Example |
|--------|---------|---------|
| Issue ID | Unique identifier | GRC-001 |
| Date Logged | Date issue was created | 2026-06-13 |
| Category | GRC domain | Compliance, Risk, Security |
| Title | Short description | Missing MFA on production API |
| Description | Full details | API endpoint has no MFA enforced |
| Severity | Low / Medium / High / Critical | High |
| Status | Open / In Progress / Resolved / Closed | Open |
| Owner | Assigned person | abbas@example.com |
| Due Date | Target resolution date | 2026-06-27 |
| Framework | NIST CSF / ISO 27001 / SOC 2 | NIST CSF PR.AC-2 |
| Evidence | Link to proof of resolution | (link) |
| Notes | Additional context | |

### Sheet 2: Risk Register

| Column | Purpose |
|--------|---------|
| Risk ID | Unique identifier |
| Risk Description | What could go wrong |
| Likelihood | 1-5 scale |
| Impact | 1-5 scale |
| Risk Score | Likelihood × Impact |
| Mitigation | What reduces this risk |
| Owner | Responsible party |
| Status | Active / Mitigated / Accepted / Transferred |

### Sheet 3: Dashboard

- Summary counts by status
- Charts showing severity distribution
- Overdue items highlighted
- Framework coverage summary

---

## Zapier Zap Setup

### Trigger: Google Form Submission

When a new form response is submitted, Zapier captures:
- Form responses mapped to GRC Issue Log columns
- Timestamp automatically added
- Issue ID auto-generated via Zapier formula

### Action: Create Google Sheets Row

Fields mapped:
- **Category** → Dropdown validation (Compliance / Risk / Security / Governance)
- **Severity** → Auto-set based on category rules
- **Status** → Default to "Open"
- **Date Logged** → Trigger timestamp
- **Issue ID** → `GRC-` + Zapier counter

### Action: Email Owner

Send notification to assigned owner with:
- Issue details
- Link to Google Sheet row
- Due date
- Escalation contact

---

## Automation Rules

1. **Auto-assignment** — Issues in category "Data Protection" route to Data Lead
2. **Due date defaults** — Critical = 7 days, High = 14 days, Medium = 30 days, Low = 90 days
3. **Stale issue alerts** — Issues open > 30 days trigger a reminder email
4. **Monthly summary** — Zapier sends a monthly GRC summary to leadership

---

## Benefits

- **No manual data entry** — issues captured once, tracked automatically
- **Single source of truth** — one sheet, always current
- **Audit-ready** — every issue has a timestamp, owner, and resolution evidence
- **Scalable** — add new Zapier steps as the program grows

---

## Zapier Zap ID Configuration

Replace `YOUR_ZAP_ID` in the workflow file with your actual Zapier webhook URL from the Zapier "Webhooks by Zapier" catch hook step.