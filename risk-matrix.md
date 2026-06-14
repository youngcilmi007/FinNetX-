# Risk Register — FinNetX

**Purpose:** Identify, assess, and track risks to the organization's information systems and compliance posture.

**Framework Alignment:** NIST CSF ID.RA | ISO 27001 Clause 6.1.2

---

## Risk Assessment Methodology

### Likelihood Scale

| Rating | Description | Criteria |
|--------|-------------|----------|
| 1 | Rare | May only occur in exceptional circumstances (< 5% chance) |
| 2 | Unlikely | Could occur at some point (5–25% chance) |
| 3 | Possible | Might occur at some time (25–50% chance) |
| 4 | Likely | Will probably occur (50–75% chance) |
| 5 | Almost Certain | Expected to occur immediately or very soon (> 75% chance) |

### Impact Scale

| Rating | Description | Financial Impact | Reputational Impact |
|--------|-------------|-----------------|---------------------|
| 1 | Negligible | < $1,000 | No media coverage |
| 2 | Minor | $1,000 – $10,000 | Minor local coverage |
| 3 | Moderate | $10,000 – $100,000 | Regional media coverage |
| 4 | Major | $100,000 – $1M | National media coverage |
| 5 | Catastrophic | > $1M | International/existential |

### Risk Score Calculation

**Risk Score = Likelihood × Impact**

| Score Range | Risk Level | Action |
|-------------|-----------|--------|
| 1–4 | Low | Accept and monitor |
| 5–9 | Medium | Mitigate within 90 days |
| 10–14 | High | Mitigate within 30 days |
| 15–25 | Critical | Mitigate immediately / escalate |

---

## Risk Register

| Risk ID | Risk Description | Likelihood | Impact | Score | Level | Mitigation | Owner | Status |
|---------|-----------------|-----------|--------|-------|-------|------------|-------|--------|
| R-001 | Unauthorized access to production data due to weak access controls | 3 | 4 | 12 | High | Implement MFA + least privilege review | GRC Team | In Progress |
| R-002 | Compliance gap identified during audit due to missing policy documentation | 2 | 4 | 8 | Medium | Complete policy library and evidence collection | Compliance Lead | Open |
| R-003 | Third-party vendor data breach exposing customer PII | 2 | 5 | 10 | High | Vendor security assessment and contract clauses | Vendor Manager | Open |
| R-004 | Ransomware attack on internal systems | 2 | 5 | 10 | High | Endpoint protection, backups, incident response plan | Security Team | In Progress |
| R-005 | Insider threat — employee data exfiltration | 1 | 5 | 5 | Medium | Access monitoring, DLP controls, offboarding process | GRC Team | Open |
| R-006 | System outage during critical compliance reporting period | 3 | 3 | 9 | Medium | Business continuity plan, redundancy | Ops Team | Open |
| R-007 | Phishing campaign successfully compromises employee credentials | 4 | 3 | 12 | High | Security awareness training, email filtering, MFA | Security Team | In Progress |
| R-008 | Regulatory fine for missed compliance deadline (SOC 2 Type II) | 3 | 4 | 12 | High | Compliance calendar, automated reminders | Compliance Lead | Open |

---

## Risk Review Schedule

- **Monthly:** Review all HIGH and CRITICAL risks
- **Quarterly:** Full risk register review with all owners
- **Annually:** Reassess likelihood and impact for all risks
- **Ongoing:** New risks added as identified via GRC issue tracker

---

## Risk Treatment Options

1. **Mitigate** — Implement controls to reduce likelihood or impact
2. **Transfer** — Purchase cyber insurance or shift risk via contract
3. **Accept** — Document and accept risk where cost of mitigation > cost of risk
4. **Avoid** — Discontinue the activity causing the risk

All accepted risks must be documented with sign-off from senior leadership.