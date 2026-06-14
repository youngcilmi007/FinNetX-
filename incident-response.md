# Incident Response Policy

**Framework Alignment:** NIST CSF RS | ISO 27001 A.16

**Last Updated:** 2026-06-13
**Owner:** GRC Team / Security Lead
**Review Cycle:** Annually

---

## 1. Purpose

This policy establishes procedures for detecting, responding to, and recovering from security incidents to minimize impact and restore normal operations as quickly as possible.

---

## 2. Incident Classification

| Severity | Description | Response Time | Examples |
|----------|-------------|--------------|----------|
| **Critical** | Active breach, data exfiltration in progress | Immediate | Ransomware, confirmed breach, APT |
| **High** | Significant security event with potential impact | Within 1 hour | Successful phishing with credential theft, suspicious admin activity |
| **Medium** | Security event requiring investigation | Within 4 hours | Failed intrusion attempts, policy violations |
| **Low** | Minor security event, no immediate risk | Within 24 hours | Spam, port scans, failed login attempts |

---

## 3. Incident Response Phases

### Phase 1: Detection & Identification
- Monitor security alerts from tools and users
- Validate the incident — distinguish true incidents from false positives
- Document initial observations: what happened, when, affected systems

### Phase 2: Containment
**Short-term:** Isolate affected systems immediately to prevent spread
**Long-term:** Apply temporary fixes while maintaining business operations

### Phase 3: Eradication
- Remove the threat completely
- Close attack vectors
- Patch or reconfigure affected systems

### Phase 4: Recovery
- Restore systems to normal operation
- Verify integrity of restored systems
- Monitor for recurrence

### Phase 5: Lessons Learned
- Conduct post-incident review within 5 business days
- Document what happened, what worked, what didn't
- Update procedures based on findings
- Update risk register if new risks identified

---

## 4. Communication Requirements

| Audience | Notification Method | Timeline |
|----------|--------------------|----------|
| Internal security team | Slack/Teams alert | Immediate |
| IT leadership | Email + meeting | Within 1 hour |
| Legal counsel | Direct contact | If breach confirmed |
| Affected individuals | Email/letter | Per legal requirements |
| Regulators (if required) | Formal report | Within 72 hours of breach confirmation |
| Public (if material) | Press release / website | Per legal guidance |

---

## 5. Evidence Preservation

All incident-related evidence must be preserved:
- System logs (before any remediation changes)
- Memory dumps from affected systems
- Network traffic captures
- Screenshots of relevant alerts or anomalies

Evidence must be retained for a minimum of 1 year or as required by applicable regulations.

---

## 6. Post-Incident Review Template

**Incident ID:**
**Date of Incident:**
**Date of Resolution:**
**Summary:**
**Impact:**
**Root Cause:**
**What Went Well:**
**What Could Be Improved:**
**Control Gaps Identified:**
**Action Items:**
**Owner:**
**Due Date:**