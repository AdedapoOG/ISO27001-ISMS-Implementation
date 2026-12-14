# FinSecure Analytics Ltd — Annex A Control Mapping (Draft, in progress)
> **Simulated, in-progress portfolio project.** FinSecure Analytics Ltd is a fictional UK FinTech (~80 staff, per the published profile) created for an ISO/IEC 27001:2022 learning project. This mapping makes **no claim** of completed implementation, compliance, certification, or real operating evidence. Statuses describe documentation maturity in the simulation only.
**Basis:** Published repo artefacts — company profile, ISMS scope, interested parties register, information security policy (all drafted), risk treatment plan (sample risks), control implementation checklist (template, unchecked). Statement of Applicability not started. This mapping is a working draft, published as in-progress simulated work.
**Scope anchor:** Cloud-based financial data analytics platform for SME clients; customer financial data and PII, source code, analytics results, credentials/access keys; AWS production (UK region), Microsoft 365/Entra ID for identity, Splunk; single London HQ, hybrid working; payment processing explicitly out of scope (analytics only, no cardholder data, PCI DSS not applicable); internal analysts/developers/administrators and external SME client users; staff devices in scope; client/supplier infrastructure out of scope.
## Summary counts
- Controls considered: **93** (all of Annex A)
- Applicable: **91** · Not applicable: **2** (7.12, 8.30 — justifications in table)
- Implemented in simulation: **0**
- Partially drafted: **21**
- Planned: **47**
- Gap: **25**

*Status key — Implemented in simulation: artefact complete within the simulation. Partially drafted: published artefact touches the control but is incomplete. Planned: recognised, next-step artefact identified in the evidence index. Gap: not yet addressed; recorded honestly rather than assumed.*

Evidence IDs (EV-xx) link to the [evidence index](../evidence/evidence-index.md).

## Organisational controls (5.1–5.37) — 37 controls
| Control | Title | Applicability | Status | Rationale (FinSecure scope) | Evidence |
|---|---|---|---|---|---|
| 5.1 | Policies for information security | Applicable | Partially drafted | Top-level policy drafted and published in repo; supporting topic-specific policies not yet written. | EV-03 |
| 5.2 | Information security roles and responsibilities | Applicable | Partially drafted | Policy names management/employee responsibilities only; no RACI or named ISMS roles for ~80 staff. | EV-03 |
| 5.3 | Segregation of duties | Applicable | Planned | Analysts/developers/admins and client data require SoD (e.g. developer vs production admin); design not yet documented. | EV-14 |
| 5.4 | Management responsibilities | Applicable | Partially drafted | Policy states management ensures ISMS implementation/resources; no management review records (simulated or otherwise). | EV-03 |
| 5.5 | Contact with authorities | Applicable | Partially drafted | ICO/regulators identified in interested parties; no contact list or notification procedure drafted. | EV-04 |
| 5.6 | Contact with special interest groups | Applicable | Gap | No threat-intel/community contacts identified for a FinTech handling client financial data. | EV-20 |
| 5.7 | Threat intelligence | Applicable | Planned | Splunk monitoring in scope, but no threat-intelligence process or sources defined. | EV-15 |
| 5.8 | Information security in project management | Applicable | Gap | Platform changes/projects have no documented security gate or risk assessment step. | EV-20 |
| 5.9 | Inventory of information and other associated assets | Applicable | Partially drafted | Key assets listed in profile/scope; no asset register with owners/classification. | EV-01 |
| 5.10 | Acceptable use of information and other associated assets | Applicable | Planned | Staff devices and M365 in scope; no acceptable-use rules drafted. | EV-13 |
| 5.11 | Return of assets | Applicable | Planned | Leaver asset return needed for staff devices/credentials; not yet documented. | EV-14 |
| 5.12 | Classification of information | Applicable | Planned | Customer financial data/PII vs internal data distinguished in scope; no classification scheme. | EV-13 |
| 5.13 | Labelling of information | Applicable | Planned | Depends on 5.12 scheme; client reports/exports need handling labels. | EV-13 |
| 5.14 | Information transfer | Applicable | Planned | SME data collection and report delivery are core transfers; rules/channels not documented. | EV-13 |
| 5.15 | Access control | Applicable | Partially drafted | RBAC/least-privilege assumed in scope and checklist item unchecked; no access control policy drafted. | EV-06 |
| 5.16 | Identity management | Applicable | Partially drafted | User account management/authentication is an in-scope process and stated project focus; JML procedure not drafted. | EV-06 |
| 5.17 | Authentication information | Applicable | Partially drafted | Risk R001 (weak passwords) and MFA checklist item exist; credential rules not documented. | EV-05 |
| 5.18 | Access rights | Applicable | Planned | Provisioning/review/removal of rights for staff and SME clients not yet documented. | EV-14 |
| 5.19 | Information security in supplier relationships | Applicable | Partially drafted | AWS/Microsoft 365/Splunk dependencies identified (payment processing out of scope); TPRM Phase 1-2 drafts cover a simulated estate, not yet FinSecure-specific. | EV-09 |
| 5.20 | Addressing information security within supplier agreements | Applicable | Planned | No supplier agreement security clauses drafted; TPRM questionnaire prompts are a starting point. | EV-10 |
| 5.21 | Managing information security in the ICT supply chain | Applicable | Planned | Cloud/SaaS supply chain in scope; sub-processor approach not documented for FinSecure. | EV-10 |
| 5.22 | Monitoring, review and change management of supplier services | Applicable | Planned | Reassessment cadence designed in TPRM draft; no FinSecure supplier review records (simulated or real). | EV-09 |
| 5.23 | Information security for use of cloud services | Applicable | Partially drafted | AWS UK region and shared-responsibility boundary noted in scope; cloud security standard not drafted. | EV-02 |
| 5.24 | Information security incident management planning and preparation | Applicable | Planned | Checklist item unchecked; no incident response plan drafted despite client-data breach risk. | EV-16 |
| 5.25 | Assessment and decision on information security events | Applicable | Planned | Splunk events would need triage criteria; none documented. | EV-16 |
| 5.26 | Response to information security incidents | Applicable | Planned | No response procedure, roles or ICO notification workflow drafted. | EV-16 |
| 5.27 | Learning from information security incidents | Applicable | Gap | No lessons-learned process; no incidents (simulated exercises not yet created). | EV-20 |
| 5.28 | Collection of evidence | Applicable | Gap | Evidence folder is a placeholder; forensic/evidence-handling procedure absent. | EV-20 |
| 5.29 | Information security during disruption | Applicable | Planned | Availability objective stated; disruption arrangements not documented. | EV-17 |
| 5.30 | ICT readiness for business continuity | Applicable | Planned | Cloud platform availability matters to SME clients; BCP/DR readiness not drafted or tested. | EV-17 |
| 5.31 | Legal, statutory, regulatory and contractual requirements | Applicable | Partially drafted | UK GDPR, DPA 2018 and ISO 27001 listed; no legal register or contractual requirements log. | EV-04 |
| 5.32 | Intellectual property rights | Applicable | Gap | Source code and client data IP/licensing not addressed in published artefacts. | EV-20 |
| 5.33 | Protection of records | Applicable | Planned | Client reports/financial records retention and protection rules not drafted. | EV-13 |
| 5.34 | Privacy and protection of PII | Applicable | Partially drafted | PII/GDPR central to scope, policy and interested parties; no privacy procedure, RoPA or DPIA template. | EV-04 |
| 5.35 | Independent review of information security | Applicable | Gap | No internal audit/independent review planned in artefacts; SoA not started. | EV-20 |
| 5.36 | Compliance with policies, rules and standards for information security | Applicable | Planned | Policy states compliance/disciplinary consequence; no compliance checking process. | EV-13 |
| 5.37 | Documented operating procedures | Applicable | Gap | No operating procedures documented for platform, accounts or monitoring. | EV-20 |

## People controls (6.1–6.8) — 8 controls
| Control | Title | Applicability | Status | Rationale (FinSecure scope) | Evidence |
|---|---|---|---|---|---|
| 6.1 | Screening | Applicable | Planned | Staff access client financial data; pre-employment screening approach not documented. | EV-18 |
| 6.2 | Terms and conditions of employment | Applicable | Planned | Security responsibilities in employment terms not drafted (simulated HR artefacts absent). | EV-18 |
| 6.3 | Information security awareness, education and training | Applicable | Partially drafted | Risk plan action mentions awareness training; no training plan/records, simulated or real. | EV-05 |
| 6.4 | Disciplinary process | Applicable | Partially drafted | Policy mentions disciplinary action for violations; process itself not documented. | EV-03 |
| 6.5 | Responsibilities after termination or change of employment | Applicable | Planned | Leaver/mover access and confidentiality duties not documented; links to 5.11/5.18. | EV-14 |
| 6.6 | Confidentiality or non-disclosure agreements | Applicable | Planned | Client financial data requires NDAs for staff/suppliers; no templates in repo. | EV-18 |
| 6.7 | Remote working | Applicable | Planned | Staff devices accessing cloud/M365 in scope; remote-working rules not drafted. | EV-18 |
| 6.8 | Information security event reporting | Applicable | Partially drafted | Policy requires prompt incident reporting; reporting channel/process not defined. | EV-16 |

## Physical controls (7.1–7.14) — 14 controls
| Control | Title | Applicability | Status | Rationale (FinSecure scope) | Evidence |
|---|---|---|---|---|---|
| 7.1 | Physical security perimeters | Applicable | Gap | Single London HQ now defined in scope; perimeter arrangements not yet documented. | EV-19 |
| 7.2 | Physical entry | Applicable | Gap | No entry-control arrangements documented for HQ. | EV-19 |
| 7.3 | Securing offices, rooms and facilities | Applicable | Gap | Office security not addressed; cloud-first scope still leaves HQ/devices exposed. | EV-19 |
| 7.4 | Physical security monitoring | Applicable | Gap | No CCTV/alarm/monitoring position documented. | EV-19 |
| 7.5 | Protecting against physical and environmental threats | Applicable | Gap | Fire/flood/power threats to HQ not assessed; cloud region risks sit with provider. | EV-19 |
| 7.6 | Working in secure areas | Applicable | Gap | No secure-area rules; relevance depends on the London HQ layout, not yet described. | EV-19 |
| 7.7 | Clear desk and clear screen | Applicable | Planned | Client financial data on staff screens/desks; simple policy not yet drafted. | EV-19 |
| 7.8 | Equipment siting and protection | Applicable | Gap | Staff device/equipment protection at HQ not documented. | EV-19 |
| 7.9 | Security of assets off-premises | Applicable | Planned | Staff devices used off-premises are in scope; protection rules not drafted. | EV-19 |
| 7.10 | Storage media | Applicable | Planned | Removable media handling for client data not addressed. | EV-19 |
| 7.11 | Supporting utilities | Applicable | Gap | HQ power/connectivity resilience not documented; platform utilities are provider-side. | EV-19 |
| 7.12 | Cabling security | Not applicable | Gap | No owned cabling infrastructure described in scope; HQ/cloud cabling is landlord/provider controlled. Revisit if HQ network is brought in scope. | EV-19 |
| 7.13 | Equipment maintenance | Applicable | Gap | Staff device maintenance/repair arrangements not documented. | EV-19 |
| 7.14 | Secure disposal or re-use of equipment | Applicable | Planned | Device disposal with client-data risk needs a procedure; none drafted. | EV-19 |

## Technological controls (8.1–8.34) — 34 controls
| Control | Title | Applicability | Status | Rationale (FinSecure scope) | Evidence |
|---|---|---|---|---|---|
| 8.1 | User endpoint devices | Applicable | Planned | Internal staff devices in scope; endpoint standard (encryption, patching, EDR) not documented. | EV-15 |
| 8.2 | Privileged access rights | Applicable | Partially drafted | Privileged users named as project focus; allocation/review process not drafted. | EV-14 |
| 8.3 | Information access restriction | Applicable | Partially drafted | RBAC/least-privilege assumed in scope; restriction rules per data set not defined. | EV-06 |
| 8.4 | Access to source code | Applicable | Planned | Source code is a key asset; repository access/branch protection not documented. | EV-15 |
| 8.5 | Secure authentication | Applicable | Partially drafted | MFA checklist item (unchecked) and password risk R001; authentication standard not drafted. | EV-06 |
| 8.6 | Capacity management | Applicable | Gap | Platform capacity/availability monitoring not addressed. | EV-20 |
| 8.7 | Protection against malware | Applicable | Planned | M365/endpoints need anti-malware position; none documented. | EV-15 |
| 8.8 | Management of technical vulnerabilities | Applicable | Planned | Web platform/cloud vulnerability management not documented; author's separate vuln lab is supporting portfolio evidence only. | EV-12 |
| 8.9 | Configuration management | Applicable | Planned | Cloud/M365 secure configuration expected by interested parties; baselines not drafted. | EV-15 |
| 8.10 | Information deletion | Applicable | Planned | Client/PII deletion and retention expiry not documented. | EV-13 |
| 8.11 | Data masking | Applicable | Planned | Analytics/reporting on financial data may need masking in test/support contexts; not addressed. | EV-13 |
| 8.12 | Data leakage prevention | Applicable | Gap | No DLP position for client data leaving platform/M365. | EV-20 |
| 8.13 | Information backup | Applicable | Partially drafted | Backup checklist item exists unchecked; backup scope/testing not documented. | EV-17 |
| 8.14 | Redundancy of information processing facilities | Applicable | Planned | Availability objective stated; cloud redundancy design not documented. | EV-17 |
| 8.15 | Logging | Applicable | Partially drafted | Splunk in scope, risk R002 and checklist item; log sources/retention/protection not defined. | EV-05 |
| 8.16 | Monitoring activities | Applicable | Partially drafted | SIEM monitoring stated; monitoring use cases/alerting not documented for FinSecure. | EV-05 |
| 8.17 | Clock synchronization | Applicable | Gap | Log correlation across cloud/M365/Splunk needs time-sync position; absent. | EV-20 |
| 8.18 | Use of privileged utility programs | Applicable | Gap | Admin utilities on platform/endpoints not addressed. | EV-20 |
| 8.19 | Installation of software on operational systems | Applicable | Planned | Software installation/change on production platform not documented. | EV-15 |
| 8.20 | Networks security | Applicable | Planned | Cloud network security design not documented beyond provider boundary. | EV-15 |
| 8.21 | Security of network services | Applicable | Planned | Network services (DNS, VPN, etc.) not inventoried or secured on paper. | EV-15 |
| 8.22 | Segregation of networks | Applicable | Planned | Production vs corporate/client network segregation not documented. | EV-15 |
| 8.23 | Web filtering | Applicable | Gap | Staff web access filtering position absent. | EV-20 |
| 8.24 | Use of cryptography | Applicable | Planned | Client financial data in transit/at rest and access keys in scope; cryptography/key-management standard not drafted. | EV-15 |
| 8.25 | Secure development life cycle | Applicable | Planned | In-house platform development implied; SDLC security gates not documented. | EV-15 |
| 8.26 | Application security requirements | Applicable | Planned | Web application security requirements not defined. | EV-15 |
| 8.27 | Secure system architecture and engineering principles | Applicable | Gap | Architecture principles for cloud platform not documented. | EV-20 |
| 8.28 | Secure coding | Applicable | Planned | Developer secure-coding standards/training not drafted. | EV-15 |
| 8.29 | Security testing in development and acceptance | Applicable | Planned | No security testing approach for platform releases documented. | EV-15 |
| 8.30 | Outsourced development | Not applicable | Gap | Scope/profile describe internal developers; no outsourced development. Revisit if contractors build platform components. | EV-01 |
| 8.31 | Separation of development, test and production environments | Applicable | Planned | Client data must not leak into dev/test; environment separation not documented. | EV-15 |
| 8.32 | Change management | Applicable | Planned | Platform/cloud change process not documented. | EV-15 |
| 8.33 | Test information | Applicable | Planned | Use of client/PII data in testing not addressed; links to masking 8.11. | EV-13 |
| 8.34 | Protection of information systems during audit testing | Applicable | Gap | No audit-testing protection rules; no audits planned in artefacts yet. | EV-20 |

## Honest gaps and next steps
- **No control is 'Implemented in simulation' yet** — the four drafted artefacts (profile, scope, interested parties, policy) partially support controls but do not complete any single Annex A control end-to-end. That is the accurate position, not a failure to hide.
- Biggest clusters: physical controls (London HQ defined, arrangements undocumented), incident management (5.24–5.28, 6.8), secure development (8.25–8.33), and identity lifecycle detail (5.15–5.18, 8.2, 8.5) — the last being the project's stated focus and the natural next drafting priority.
- Supplier controls (5.19–5.23) can draw on the separate simulated [TPRM project](https://github.com/AdedapoOG/Third-Party-Risk-Management-), but that is not FinSecure evidence until adapted and labelled as such.
- This mapping should feed a Statement of Applicability only after review; applicability decisions (especially 7.12 and 8.30) need owner confirmation in a real engagement — here, author review.

*Simulated project. All organisations, suppliers and findings are fictional.*
