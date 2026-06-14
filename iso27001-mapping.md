# ISO 27001 Control Mapping

**Purpose:** Map FinNetX policies and controls to ISO 27001:2022 Annex A domains.

---

## ISO 27001:2022 Annex A Domains

| Domain | Coverage in FinNetX |
|--------|-------------------|
| A.5 Organizational Controls | ✅ Access Control Policy |
| A.6 People Controls | ✅ Policies include personnel requirements |
| A.7 Physical Controls | ⚠️ Not covered (out of scope for this project) |
| A.8 Technological Controls | ✅ Data Protection Policy, Incident Response |
| A.9 Access Controls | ✅ Access Control Policy |
| A.10 Cryptographic Controls | ✅ Data Protection Policy |
| A.11 Physical and Environmental | ⚠️ Not covered (out of scope) |
| A.12 Operations Security | ✅ Audit Evidence Checklist |
| A.13 Communications Security | ✅ Data Protection Policy |
| A.14 System Acquisition | ✅ Change Management (documented in GRC logic) |
| A.15 Supplier Relationships | ✅ Risk Register includes vendor risk (R-003) |
| A.16 Incident Management | ✅ Incident Response Policy |
| A.17 Business Continuity | ⚠️ BCP template in progress |
| A.18 Compliance | ✅ Compliance controls documentation |

---

## Detailed Control Coverage

| Control | FinNetX Implementation | Status |
|---------|----------------------|--------|
| A.5.1 Policies for information security | All policy documents | ✅ |
| A.6.1 Screening | Background check policy reference | ✅ |
| A.8.1 User endpoint devices | MDM policy reference | ✅ |
| A.9.1 Access control policy | Access Control Policy | ✅ |
| A.9.4 Access rights provisioning | Role-based access documented | ✅ |
| A.9.5 Security for assets | Asset classification in Risk Register | ✅ |
| A.10.1 Cryptographic controls | Encryption requirements in Data Protection | ✅ |
| A.12.1 Protection from malware | Endpoint protection in evidence checklist | ✅ |
| A.12.4 Logging and monitoring | Logging policy documented | ✅ |
| A.16.1 Incident management | Incident Response Policy | ✅ |
| A.18.1 Compliance with laws | Framework mapping documents | ✅ |

---

## Statement of Applicability

For a SOC 2 / ISO 27001 audit, the following controls are **applicable** to FinNetX:
- All controls marked ✅ above

The following controls are **not applicable** to this project:
- A.7 (Physical security) — out of scope for a portfolio project
- A.11 (Physical and environmental) — same as above

---

## Compliance Evidence Summary

| Framework Requirement | Evidence Location |
|----------------------|-------------------|
| Access control evidence | `policies/access-control.md` |
| Data protection evidence | `policies/data-protection.md` |
| Risk assessment records | `risk-register/risk-matrix.md` |
| Incident response procedures | `policies/incident-response.md` |
| Control mapping | `compliance-controls/nist-csf-mapping.md` |
| Audit evidence checklist | `audit-evidence/evidence-checklist.md` |