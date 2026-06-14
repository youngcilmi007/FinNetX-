# Access Control Policy

**Framework Alignment:** NIST CSF PR.AC | ISO 27001 A.9

**Last Updated:** 2026-06-13
**Owner:** GRC Team
**Review Cycle:** Annually

---

## 1. Purpose

This policy establishes requirements for controlling access to information systems, applications, and data to ensure that only authorized individuals can access sensitive resources.

---

## 2. Scope

This policy applies to all employees, contractors, and third parties who access organizational systems and data.

---

## 3. Policy Statement

### 3.1 Least Privilege

Access shall be granted at the minimum level necessary to perform job functions. Users shall not be granted administrative or elevated access unless explicitly required by their role.

### 3.2 Role-Based Access Control (RBAC)

Access decisions shall be based on job role and function. Access requests must be documented and approved by the data or system owner before provisioning.

### 3.3 Access Review

User access rights shall be reviewed at minimum quarterly to ensure:
- Access is still required for current role
- No excessive permissions have accumulated
- Terminated employees have been deprovisioned

### 3.4 Authentication

- Multi-factor authentication (MFA) is required for all system access
- Passwords must meet minimum complexity requirements (12+ characters, mixed case, numbers, symbols)
- Shared accounts are prohibited

### 3.5 Access Termination

Upon employee departure or role change:
- All system access must be revoked within 24 hours
- Active sessions must be terminated
- Access logs must reflect the revocation

---

## 4. Compliance Controls

| Control ID | Description | Status |
|------------|-------------|--------|
| AC-1 | Access control policy and procedures | Implemented |
| AC-2 | Account management | Implemented |
| AC-3 | Access enforcement | Implemented |
| AC-6 | Least privilege | Implemented |

---

## 5. Evidence Requirements

- Access request forms (approved)
- Access review logs (quarterly)
- Termination checklists
- MFA enrollment records