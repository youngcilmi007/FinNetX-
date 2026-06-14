# Data Protection Policy

**Framework Alignment:** NIST CSF PR.DS | ISO 27001 A.8

**Last Updated:** 2026-06-13
**Owner:** GRC Team
**Review Cycle:** Annually

---

## 1. Purpose

This policy establishes requirements for protecting data throughout its lifecycle — at rest, in transit, and in use — to ensure confidentiality, integrity, and availability.

---

## 2. Scope

This policy applies to all data owned, processed, or stored by the organization, including customer data, employee data, financial data, and intellectual property.

---

## 3. Data Classification

| Classification | Description | Examples |
|---------------|-------------|----------|
| **Public** | Information intended for public disclosure | Marketing materials, public documentation |
| **Internal** | Information for internal use only | Internal policies, project plans |
| **Confidential** | Sensitive business information | Financial records, strategic plans, contracts |
| **Restricted** | Highly sensitive data requiring strict controls | PII, health records, payment card data |

---

## 4. Data Handling Requirements

### 4.1 Data at Rest
- Restricted and Confidential data must be encrypted at rest using AES-256 or equivalent
- Encryption keys must be managed separately from encrypted data
- Backup media must be encrypted

### 4.2 Data in Transit
- All data transmitted over networks must use TLS 1.2 or higher
- Endpoints must validate certificates to prevent MITM attacks
- No sensitive data transmitted via unencrypted channels (email, HTTP)

### 4.3 Data in Use
- Sensitive data should not be stored in plaintext in memory longer than necessary
- Screens displaying restricted data must be protected by screen lock
- Printouts of restricted data must be handled as physical sensitive documents

---

## 5. Compliance Controls

| Control ID | Description | Status |
|------------|-------------|--------|
| PR.DS-1 | Data-at-rest protection | Implemented |
| PR.DS-2 | Data-in-transit protection | Implemented |
| PR.DS-3 | Data masking | Planned |
| PR.DS-5 | Data leakage prevention | Implemented |

---

## 6. Incident Response

Suspected data breaches or loss of restricted data must be reported immediately to the GRC Team. All suspected incidents will be investigated and reported to relevant authorities within 72 hours if required by law.