# ISMS Scope Document

> Simulated project: FinSecure Analytics Ltd is a fictional UK FinTech organisation created for this ISO/IEC 27001:2022 portfolio project.

## 1. Purpose
This document defines the scope of the Information Security Management System (ISMS) for FinSecure Analytics Ltd in alignment with ISO/IEC 27001:2022.

---

## 2. Organisation Overview
FinSecure Analytics Ltd is a UK-based financial technology company (approximately 80 staff, simulated) providing financial data analytics services to SMEs. The company collects, processes and analyses client financial data through a cloud-based platform and generates reports for clients via its web platform.

---

## 3. Scope Boundaries

### In Scope:
- The cloud-based financial data analytics platform (web application and internal database systems)
- Data collection from SME clients, financial data processing and analysis, and report generation
- User account management and authentication for internal staff and external SME clients
- Production cloud infrastructure on Amazon Web Services (AWS), UK region
- Microsoft 365 email and collaboration services, with Microsoft Entra ID (Azure) for staff identity
- Security monitoring via SIEM (Splunk)
- Internal staff devices used to access in-scope systems

### Out of Scope:
- Third-party cloud and platform infrastructure not controlled by FinSecure Analytics Ltd
- SME clients' own devices, networks and systems
- Services provided by clients or suppliers outside the analytics platform
- Payment processing: FinSecure Analytics provides analytics only and does not process payments or store, process or transmit cardholder data; PCI DSS is therefore not applicable to this scope

---

## 4. Locations
- Headquarters: single simulated HQ office in London, United Kingdom, with hybrid working; staff devices used to access in-scope systems are in scope
- Production cloud infrastructure: AWS (UK region); identity/productivity: Microsoft 365 / Microsoft Entra ID

---

## 5. Information Assets Covered
- Customer financial data
- Personally identifiable information (PII)
- Internal company data
- Application source code
- Analytics results and client reports
- Business credentials and access keys

---

## 6. Users
- Internal staff: analysts, developers and administrators
- External clients: SME users of the analytics platform

---

## 7. Assumptions
- In-scope systems rely heavily on cloud services
- Access is role-based, with least-privilege principles applied where possible
- UK GDPR and UK data protection law apply to the personal data processed

---

## 8. Dependencies
- Amazon Web Services (AWS) for production hosting (UK region)
- Microsoft 365 and Microsoft Entra ID for productivity and staff identity
- SIEM provider (Splunk)
- SME clients supplying financial data through the platform

---

## 9. Review
This scope will be reviewed annually or upon significant business changes.
