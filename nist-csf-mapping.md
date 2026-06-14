# NIST CSF Control Mapping

**Purpose:** Map FinNetX policies and controls to NIST Cybersecurity Framework functions and categories.

---

## NIST CSF Functions

| Function | Description | FinNetX Coverage |
|----------|-------------|------------------|
| **IDENTIFY (ID)** | Understand organizational assets, risks, and governance | Policies, Risk Register |
| **PROTECT (PR)** | Implement safeguards to ensure delivery of services | Access Control, Data Protection |
| **DETECT (DE)** | Identify the occurrence of a cybersecurity event | Monitoring, Logging |
| **RESPOND (RS)** | Take action regarding a detected cybersecurity incident | Incident Response Policy |
| **RECOVER (RC)** | Maintain plans for resilience and restore impaired capabilities | Business Continuity |

---

## Detailed Control Mapping

### IDENTIFY

| Category | Control | FinNetX Implementation |
|----------|---------|------------------------|
| Asset Management (ID.AM) | Hardware inventory | Google Sheets asset tracker |
| Asset Management (ID.AM) | Software inventory | Software inventory sheet |
| Governance (ID.GV) | Security policy | Access Control Policy, Data Protection Policy |
| Risk Assessment (ID.RA) | Threat identification | Risk Register with likelihood/impact matrix |
| Risk Assessment (ID.RA) | Vulnerability assessment | Quarterly scan results |
| Supply Chain (ID.SC) | Third-party risk | Vendor assessment checklist |

### PROTECT

| Category | Control | FinNetX Implementation |
|----------|---------|------------------------|
| Identity Management (PR.AC) | Access control policy | Access Control Policy |
| Identity Management (PR.AC) | MFA enforcement | MFA requirement documented |
| Data Security (PR.DS) | Data classification | Data Protection Policy |
| Data Security (PR.DS) | Encryption at rest/transit | Configuration standards |
| Awareness Training (PR.AT) | Security training | Training log template |
| Information Protection (PR.IP) | Configuration management | Change management process |

### DETECT

| Category | Control | FinNetX Implementation |
|----------|---------|------------------------|
| Anomalies & Events (DE.AE) | Logging and monitoring | Log management policy |
| Security Continuous (DE.CM) | Network monitoring | Network monitoring checklist |
| Detection Processes (DE.DP) | Alert thresholds | Alert response procedure |

### RESPOND

| Category | Control | FinNetX Implementation |
|----------|---------|------------------------|
| Response Planning (RS.RP) | Incident response plan | Incident Response Policy |
| Communications (RS.CO) | Stakeholder communication | Communication matrix |
| Analysis (RS.AN) | Incident analysis | Investigation log |
| Mitigation (RS.MI) | Incident containment | Containment procedures |
| Improvements (RS.IM) | Lessons learned | Post-incident review template |

### RECOVER

| Category | Control | FinNetX Implementation |
|----------|---------|------------------------|
| Recovery Planning (RC.RP) | Business continuity plan | BCP template |
| Improvements (RC.IM) | Recovery improvements | After-action review |
| Communications (RC.CO) | Public relations | External communication plan |

---

## Coverage Summary

**Total NIST CSF Categories:** 23
**FinNetX Fully Covered:** 15
**FinNetX Partially Covered:** 6
**Not Yet Addressed:** 2 (to be added)

---

## Next Steps

1. Complete the Detection controls documentation
2. Finalize the Recovery planning templates
3. Conduct tabletop exercise for Response function