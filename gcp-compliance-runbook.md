# GCP Compliance Automation Runbook

**Purpose:** Document the Google Cloud Platform (GCP) automation used in FinNetX for continuous cloud compliance monitoring.

**Target Audience:** GRC practitioners, cloud engineers, compliance auditors

---

## Overview

FinNetX leverages GCP's native security tools to automate compliance monitoring on cloud infrastructure. This eliminates manual audits and provides real-time visibility into cloud security posture.

---

## GCP Services Used

| Service | Purpose |
|---------|---------|
| **Security Command Center (SCC)** | Centralized security and compliance dashboard |
| **Cloud Asset Inventory** | Real-time inventory of all GCP resources |
| **IAM** | Identity and access management auditing |
| **Cloud Logging** | Audit logs for all API activity |
| **Cloud Functions** | Serverless automation triggers |
| **Pub/Sub** | Event-driven compliance notifications |
| **BigQuery** | Compliance data analysis and reporting |

---

## Automated Compliance Checks

### 1. IAM Least Privilege Auditing

**What it does:** Scans all service accounts and IAM bindings weekly to identify overly permissive access.

**How it works:**
```
GCP Asset Inventory → IAM Policy Scan → Over-permissive bindings flagged → Zapier alert → Google Sheets log
```

**Findings tracked:**
- Service accounts with `*` (owner) permissions
- Public-facing resources without proper IAM restrictions
- Cross-project service account usage
- Service accounts with no activity in 90+ days

**Remediation:** Auto-generate a ticket with the exact `gcloud` command to fix each finding.

---

### 2. CIS Benchmark Compliance

**What it does:** Runs automated checks against the CIS Google Cloud Platform Foundation Benchmark.

**Checks covered:**
| CIS Benchmark | Description | Automated? |
|--------------|-------------|-----------|
| 1.1 | Cloud Identity requirements | ✅ |
| 1.2 | MFA on all accounts | ✅ |
| 2.1 | S3/Cloud Storage public access blocked | ✅ |
| 2.2 | VPC firewall rules least privilege | ✅ |
| 3.1 | Logging enabled | ✅ |
| 3.2 | CloudTrail in all regions | ✅ |
| 4.1 | Default VPC deleted | ✅ |
| 5.1 | Encryption at rest enabled | ✅ |

---

### 3. Cloud Asset Inventory Monitoring

**What it does:** Continuously monitors all GCP resources and alerts when new resources are created that don't meet compliance baselines.

**Trigger:**
```
New resource created → Cloud Asset Inventory notification → Compliance check → Alert if non-compliant
```

---

### 4. Automated Vulnerability Scanning

**What it does:** Scans GCP compute instances and containers for known vulnerabilities.

**Tools integrated:**
- **Container Analysis** — vulnerability scanning for container images in Artifact Registry
- **Cloud Armor** — WAF rules auto-deployed for new public-facing services
- **Security Health Analytics** — automated finding of misconfigurations

---

## Automation Flow

```
1. Scheduled Trigger (daily at 9 AM UTC)
       ↓
2. Cloud Function executes compliance scan
       ↓
3. Results compared against baseline config
       ↓
4. New findings → Pub/Sub topic
       ↓
5. Pub/Sub → Zapier webhook
       ↓
6. Zapier → Google Sheets (new row added to compliance log)
       ↓
7. Owner notified via email/Slack
       ↓
8. Finding tracked through remediation lifecycle
```

---

## GCP Setup Commands

### Enable Security Command Center

```bash
gcloud services enable securitycenter.googleapis.com
```

### Export IAM policy to BigQuery for analysis

```bash
gcloud asset export \
  --project=YOUR_PROJECT_ID \
  --output-format=bigquery \
  --bigquery-table=projects/YOUR_PROJECT_ID/datasets/compliance/tables/iam_policy
```

### List all service accounts with overly broad roles

```bash
gcloud projects get-iam-policy YOUR_PROJECT_ID \
  --flatten="bindings[].members" \
  --filter="bindings.role:roles/owner OR bindings.role:roles/editor"
```

---

## Compliance Dashboard

Results are visualized in a Google Sheet dashboard with:

- **Total findings by severity** (Critical / High / Medium / Low)
- **Findings by framework** (NIST CSF, CIS, ISO 27001)
- **Average time to remediate** by category
- **Trend chart** showing compliance posture over time

---

## Integration with FinNetX Issue Tracker

GCP findings automatically feed into the FinNetX GRC issue tracker:

| GCP Finding | → FinNetX Mapping |
|-------------|------------------|
| IAM over-permission | Access Control (AC-2) |
| Unencrypted storage | Data Protection (PR.DS-1) |
| Logging disabled | Detection (DE.CM) |
| Public bucket | Network Security |
| Missing MFA | Identity (ID.AM) |

---

## Benefits

- **Real-time visibility** — compliance status updated automatically, not quarterly
- **Audit-ready evidence** — every finding has a timestamp, resource ID, and remediation command
- **Scalable** — same process works across multiple GCP projects
- **No manual work** — once configured, the pipeline runs itself