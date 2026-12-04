# Botium Toys — Internal Security Audit

Google Cybersecurity Professional Certificate — Manage Security Risks, December 2026.

## Scope and methodology

Fictional, document-based internal audit completed with AI assistance using the course risk assessment and control categories. The scenario applies NIST CSF and selected PCI DSS, GDPR and SOC practices. The supplied risk score is 8/10. No live testing or compliance certification was performed.

## Original control assessment

| Control | Result |
|---|---|
| Least privilege | No |
| Disaster recovery | No |
| Password policies | Yes (weak existing policy) |
| Separation of duties | No |
| Firewall | Yes |
| IDS | No |
| Backups | No |
| Antivirus | Yes |
| Legacy system management | No |
| Encryption | No |
| Password management system | No |
| Locks | Yes |
| CCTV | Yes |
| Fire detection/prevention | Yes |

## Original compliance assessment

| Framework | Practice | Result |
|---|---|---|
| PCI DSS | Authorized cardholder data access | No |
| PCI DSS | Secure cardholder data handling | No |
| PCI DSS | Encryption | No |
| PCI DSS | Secure password management | No |
| GDPR | EU customer data privacy | No |
| GDPR | Scenario's 72-hour customer notification plan | Yes |
| GDPR | Data classification and inventory | No |
| GDPR | Enforced privacy procedures | Yes |
| SOC | User access policies | No |
| SOC | Sensitive data confidentiality | No |
| SOC | Data integrity | Yes |
| SOC | Availability to authorized individuals | Yes |

## Recommendations

- Implement least privilege, role-based access and separation of duties.
- Encrypt sensitive data and strengthen password policies and management.
- Deploy intrusion detection, critical data backups and tested disaster recovery plans.
- Classify assets and schedule legacy system maintenance with documented intervention procedures.
- Maintain existing firewall, antivirus and physical security controls.

## Review and lessons learned

The original assessment matched 24 of 26 exemplar answers (92.31%), a calculated comparison rather than an official course grade. The exemplar marked password policies and availability to authorized individuals No, whereas the original marked them Yes because a weak policy existed and the risk report stated availability was ensured. The original answers are retained for transparency. The key lesson is to assess control effectiveness and authorization, not merely control existence.

---

[Back to Cybersecurity Practice](README.md) · [Back to Portfolio](../README.md)
