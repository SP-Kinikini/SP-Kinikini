# GRC Engineering & Cloud Security Architecture Portfolio

> *All repositories use sanitized, synthetic data and RFC 5737 documentation network ranges. Every repo runs automated CI validation via GitHub Actions.*

### Core Stack & Focus
- **Compliance & Frameworks:** SOC 2 Type I & II, PCI DSS v4.0.1, NIST CSF 2.0 / SP 800-53, ISO 27001, GDPR, CCPA, PIPEDA
- **Cloud & Infrastructure:** AWS (IAM, S3, CloudTrail, VPC, Security Groups), Azure, Terraform (HCL)
- **Automation & Policy-as-Code:** Python (`boto3`, `requests`, `PyYAML`), Checkov, GitHub Actions, REST APIs, JSON/YAML Schema Design
- **GRC & SecOps Tooling:** Drata, Jira Sprint Workflows, Confluence, Tenable, Qualys

---

### Featured Repositories

| Repository | Problem Solved | Key Technologies |
| :--- | :--- | :--- |
| **[multi-framework-control-crosswalk](https://github.com/SP-Kinikini/multi-framework-control-crosswalk)** | Machine-readable YAML control crosswalk mapping SOC 2, PCI DSS v4.0.1, NIST 800-53, and ISO 27001 with an automated gap-checklist CLI. | `YAML`, `Python`, `GitHub Actions` |
| **[aws-soc2-drift-detector](https://github.com/SP-Kinikini/aws-soc2-drift-detector)** | Detects cloud configuration drift (public S3, open ingress, stale IAM keys, CloudTrail) in `--mock` or `--live` mode and outputs structured remediation payloads. | `Python`, `boto3`, `JSON`, `SOC 2 / PCI` |
| **[auto-remediation-guardrails](https://github.com/SP-Kinikini/auto-remediation-guardrails)** | Dual-layer defense combining shift-left Checkov IaC static gates with an event-driven Python/`boto3` self-healing engine and JSON audit trails. | `Checkov`, `YAML`, `Python`, `boto3` |
| **[assurance-questionnaire-automator](https://github.com/SP-Kinikini/assurance-questionnaire-automator)** | Automates 300+ item outbound enterprise security questionnaires against a verified YAML control library with human-in-the-loop confidence scoring. | `Python`, `YAML`, `CSV`, `Risk Triage` |
| **[ccm-posture-sla-tracker](https://github.com/SP-Kinikini/ccm-posture-sla-tracker)** | Cross-departmental Continuous Control Monitoring & SLA burn-rate dashboard with stale-telemetry detection and time-bound exceptions. | `Python`, `YAML`, `Markdown`, `CCM` |
| **[continuous-tprm-api-monitor](https://github.com/SP-Kinikini/continuous-tprm-api-monitor)** | Paginated REST API third-party vendor posture monitor (`Bearer` auth, status codes, `429` backoff) normalizing JSON feeds for CCM ingestion. | `Python`, `REST API`, `requests`, `JSON` |
| **[enterprise-risk-register-engine](https://github.com/SP-Kinikini/enterprise-risk-register-engine)** | Version-controlled Risk-as-Code engine & standalone interactive HTML dashboard modeling dynamic residual risk, blast radius, and FAIR-inspired ALE. | `Python`, `YAML`, `HTML/JS`, `Risk-as-Code` |
| **[audit-evidence-sprint-orchestrator](https://github.com/SP-Kinikini/audit-evidence-sprint-orchestrator)** | Declarative audit evidence collector (UTC timestamps + SHA-256 hashes) that converts failed checks into sprint-ready Engineering Jira tickets. | `Python`, `YAML`, `JSON`, `SHA-256` |
| **[vendor-questionnaire-reviewer](https://github.com/SP-Kinikini/vendor-questionnaire-reviewer)** | Automated inbound TPRM evaluator that scores vendor replies, flags evasive language, enforces Tier-1 evidence gates, and outputs review queues. | `Python`, `CSV`, `JSON`, `TPRM` |
