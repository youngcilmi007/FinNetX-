# FinNetX: Practical GRC Compliance Framework

> A hands-on project demonstrating how to build, implement, and manage a real-world compliance program — from policy creation to issue tracking — without expensive enterprise tools.

![Compliance](https://img.shields.io/badge/Focus-Compliance-brightgreen)
![Framework](https://img.shields.io/badge/Framework-NIST%20CSF%20%7C%20ISO%2027001-blue)
![Automation](https://img.shields.io/badge/Automation-GCP%20%7C%20AI-orange)

---

## 🎯 What This Project Is

FinNetX proves that compliance doesn't have to be a $50K enterprise software purchase. It shows a practical, end-to-end compliance workflow using free and accessible tools — built with real GRC methodology, not hypothetical examples. Built on Google Cloud Platform with AI-driven automation for continuous compliance monitoring.

**This project covers:**

- **Policy Development** — writing compliance policies that actually mean something
- **Risk Identification** — spotting and documenting risks before they become problems
- **Compliance Mapping** — connecting controls to frameworks like NIST CSF and ISO 27001
- **Issue Tracking** — logging, prioritizing, and resolving compliance gaps
- **Evidence Collection** — documenting proof of compliance for audits
- **AI-Powered Automation** — using AI to auto-classify issues, flag anomalies, and generate reports
- **GCP Cloud Automation** — automated compliance checks on cloud infrastructure
- **Continuous Monitoring** — keeping your compliance posture live and current

---

## 👥 Who It's For

- GRC students and early-career professionals building their first portfolio project
- Small companies that can't afford Drata, Vanta, or ServiceNow GRC
- Anyone who wants to see GRC *in action*, not just in a textbook
- Hiring managers evaluating GRC practical skills

---

## 🧱 How It Works

```
GRC Issue Found → AI Auto-Classification → Zapier Automation → GCP Monitoring → Google Sheets Tracker
                                                                                      ↓
                                                                              Assigned → Resolved → Evidence Logged
```

Every compliance gap, risk, or policy gap is:
1. **Identified** — by AI anomaly detection or manual input
2. **Auto-classified** — AI categorizes severity and maps to framework controls
3. **Routed** — automatically routed to the right owner via Zapier
4. **Monitored on GCP** — cloud infrastructure compliance checks run automatically
5. **Tracked** — in Google Sheets with status, due dates, and evidence links
6. **Closed** — with full documentation when resolved

No expensive GRC software. No consultant. Just a structured, AI-powered process.

---

## 📁 Project Structure

```
FinNetX/
├── policies/              # Real compliance policies (NIST CSF & ISO 27001 aligned)
│   ├── access-control.md
│   ├── data-protection.md
│   └── incident-response.md
├── risk-register/         # Risk identification and assessment templates
│   └── risk-matrix.md
├── compliance-controls/   # Control mappings and implementation evidence
│   ├── nist-csf-mapping.md
│   └── iso27001-mapping.md
├── gcp-automation/        # GCP cloud compliance automation
│   └── gcp-compliance-runbook.md
├── ai-automation/         # AI-driven GRC automation
│   └── ai-grc-automation.md
├── issue-tracker/         # GRC issue log (Zapier + Google Sheets integration)
│   └── grc-logic.md
├── audit-evidence/        # Audit-ready evidence templates
│   └── evidence-checklist.md
└── README.md
```

---

## 🛠️ Tools & Technologies Used

| Category | Tool | Purpose |
|----------|------|---------|
| **Cloud** | **Google Cloud Platform (GCP)** | Cloud infrastructure, automated compliance monitoring |
| **AI** | **Vertex AI / Gemini** | Auto-classify GRC issues, anomaly detection, report generation |
| **Automation** | **Zapier** | Issue routing, notifications, workflow automation |
| **Tracking** | **Google Sheets** | Live compliance issue tracking and risk register |
| **Policy** | **Markdown / Docs** | Policy documents and evidence templates |
| **Version Control** | **GitHub** | Source control, collaboration, and portfolio showcase |

---

## ☁️ GCP Cloud Compliance Automation

This section covers how FinNetX uses GCP to automate compliance monitoring:

- **Automated vulnerability scanning** on GCP infrastructure
- **IAM policy auditing** — least privilege checks on service accounts
- **Cloud Asset Inventory** — continuous visibility into all cloud resources
- **Security Command Center** — automated alerts for misconfigurations
- **CIS Benchmark compliance checks** — automated against GCP CIS benchmarks

See: [`gcp-automation/gcp-compliance-runbook.md`](gcp-automation/gcp-compliance-runbook.md)

---

## 🤖 AI-Driven GRC Automation

This section covers how AI enhances the GRC workflow:

- **Auto-classification** — AI reads new GRC issues and classifies by category, severity, and framework alignment instantly
- **Anomaly detection** — AI monitors patterns in the risk register and flags unusual risk score changes
- **Policy drafting** — AI generates first-draft compliance policies based on NIST CSF / ISO 27001 requirements
- **Audit report generation** — AI compiles evidence and generates audit-ready summaries
- **Compliance mapping** — AI maps new risks to framework controls automatically

See: [`ai-automation/ai-grc-automation.md`](ai-automation/ai-grc-automation.md)

---

## 📋 Frameworks Covered

- **NIST Cybersecurity Framework (CSF)** — Identify, Protect, Detect, Respond, Recover
- **ISO 27001** — Information Security Management Systems (ISMS)
- **SOC 2** — Trust Services Criteria (TSC)
- **CIS Benchmarks** — Center for Internet Security GCP Benchmarks

---

## 🚀 Quick Start

1. **Clone the repo** to see the full policy and template library
2. **Open the Google Sheet template** to see the live tracking system
3. **Set up a Zapier zap** to route new issues to your tracker (logic doc included)
4. **Explore the GCP automation runbook** to see cloud compliance in action
5. **Check the AI automation guide** to understand the AI classification workflow
6. **Adapt the policies** to your own organization's needs

---

## 💡 Why This Project Matters

Most GRC courses teach theory. FinNetX shows practice.

It demonstrates that you understand:
- How compliance frameworks translate into real controls
- How to document evidence that auditors actually want to see
- How to build a repeatable, automatable compliance workflow
- How to use AI to scale GRC without scaling headcount
- How to automate compliance monitoring on cloud infrastructure
- How to communicate risk and compliance status to non-technical stakeholders

This is the work that shows up in a job interview.

---

## 🔗 Connect

- GitHub Profile: [github.com/youngcilmi007](https://github.com/youngcilmi007)
- Project Issues & Collaboration: Open an issue here

---

## 📄 License

MIT License — free to use, adapt, and learn from.