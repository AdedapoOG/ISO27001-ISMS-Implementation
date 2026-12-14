# ISO/IEC 27001 ISMS Implementation — Simulated FinTech

**By Adedapo Ogunwoolu**

A practical ISO/IEC 27001:2022 ISMS documentation project for a simulated UK FinTech organisation, **FinSecure Analytics Ltd**, which provides financial data analytics services to SMEs through a cloud-based platform.

This is an in-progress simulated portfolio project, not a completed implementation or a live certification engagement. It demonstrates how organisational context, information assets, interested parties, security objectives, policy, risk treatment and control implementation fit together in an ISMS.

## Organisation and assets

FinSecure Analytics collects, processes and analyses client financial data. The project profile covers:

- Customer financial data and personally identifiable information
- Internal company data and application source code
- Production cloud infrastructure on AWS (UK region), a web-based application and internal databases
- Microsoft 365 for email and collaboration, with Microsoft Entra ID for staff identity
- Approximately 80 staff (simulated), single London HQ office with hybrid working; staff devices in scope
- Splunk for security monitoring
- Internal analysts, developers and administrators, plus external SME clients

Security objectives focus on protecting the confidentiality of financial data, maintaining the integrity of analytics results, keeping systems available, and complying with UK GDPR and data protection law.

## Artefacts in this repository

- [Company profile](01-Company-Profile/FinSecure-Analytics.md) — business model, infrastructure, key assets, users, locations and security objectives
- [ISMS scope](docs/01-ISMS-Scope.md) — scope boundaries, information assets, assumptions, dependencies and review cycle
- [Interested parties register](docs/02-Interested-Parties.md) — customers, employees, regulators, cloud and identity providers and business ownership requirements; payment processing deliberately out of scope (no cardholder data, PCI DSS not applicable)
- [Information security policy](docs/03-Information-Security-Policy.md) — confidentiality, integrity and availability principles, responsibilities, compliance and review
- [Risk treatment plan](Risk-Treatment-Plan) — sample risk ratings and treatments covering password policy and log monitoring
- [Control implementation checklist](Control-Implementation-Checklist) — access control, MFA, logging, incident response and backup checks
- [Annex A control mapping](controls/Annex-A-Control-Mapping.md) — draft mapping of all 93 Annex A controls (91 applicable, 2 not applicable, 0 implemented in simulation)
- [Evidence](evidence/README.md) — [evidence index](evidence/evidence-index.md) (EV-01 to EV-20) distinguishing existing artefacts, simulated evidence, planned evidence and gaps

## Artefact status

| Artefact | Status |
|---|---|
| Company profile | Drafted |
| ISMS scope | Drafted |
| Interested parties register | Drafted |
| Information security policy | Drafted |
| Risk treatment plan | Draft — sample risks |
| Control implementation checklist | Template — unchecked |
| Annex A control mapping | Draft — all 93 controls mapped, in progress |
| Statement of Applicability | Not started |
| Evidence index | Draft — EV-01 to EV-20, in progress |

## Skills demonstrated

- ISO/IEC 27001:2022 ISMS structure and documentation
- Organisational context and interested-party analysis
- ISMS scope definition
- Information security policy writing
- Risk identification, rating and treatment planning
- Annex A control thinking, including access control, authentication, logging and monitoring
- GDPR-conscious handling of financial and personal data
- Translating business processes and assets into security requirements

## Identity and access focus

The project gives particular attention to user account management and authentication, authorised access, MFA, privileged users and the control of business credentials and access keys. These themes connect the ISMS work to identity governance, including joiner/mover/leaver processes, access reviews and segregation of duties.

## Author

**Adedapo Ogunwoolu** — cybersecurity professional with accounting and FinTech education and project evidence across GRC, identity and access, and security operations.

GitHub: https://github.com/AdedapoOG
