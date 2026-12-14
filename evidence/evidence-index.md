# FinSecure Analytics Ltd — Evidence Index (Draft, in progress)
> **Simulated, in-progress portfolio project.** FinSecure Analytics Ltd is fictional. This index distinguishes existing portfolio artefacts from simulated evidence, planned evidence and gaps. **No item below is real operating evidence**, and no records have been invented to fill gaps.
**Companion document:** [Annex A control mapping](../controls/Annex-A-Control-Mapping.md) (all 93 Annex A controls). Evidence IDs below are referenced from that mapping. This index is a working draft, published as in-progress simulated work.
## Summary
- Evidence items indexed: **20**
- Existing portfolio artefact: **10**
- Gap: **1**
- Simulated evidence: **2**
- Planned: **7**

*Type key — Existing portfolio artefact: real document in the repo or author's other repos (supporting-only where stated). Simulated evidence: fictional-scenario artefact from a related simulated project. Planned: identified next artefact, not yet created. Gap: placeholder or unaddressed area, flagged plainly.*

| ID | Artefact | Type | Linked controls | Location | Honest notes |
|---|---|---|---|---|---|
| EV-01 | Company profile — FinSecure Analytics | Existing portfolio artefact | 5.9, 8.30 | Repo: 01-Company-Profile/FinSecure-Analytics.md | Drafted. Business model, infrastructure, assets, users, locations, objectives. ~80 staff and single London HQ (hybrid) now stated in the profile (fixed 13 Dec 2026). |
| EV-02 | ISMS scope document | Existing portfolio artefact | 5.9, 5.23, 5.31 | Repo: docs/01-ISMS-Scope.md | Drafted. Boundaries, assets, assumptions, dependencies, annual review. AWS production (UK region) + Microsoft 365/Entra ID, Splunk retained; payment processing explicitly out of scope, no cardholder data, PCI DSS not applicable (fixed 13 Dec 2026). |
| EV-03 | Information security policy | Existing portfolio artefact | 5.1, 5.2, 5.4, 6.4 | Repo: docs/03-Information-Security-Policy.md | Drafted top-level policy only; no topic-specific policies, RACI or management-review records. |
| EV-04 | Interested parties register | Existing portfolio artefact | 5.5, 5.31, 5.34 | Repo: docs/02-Interested-Parties.md | Drafted. Lists ICO/regulators and cloud providers, aligned to AWS + Microsoft 365/Entra ID; Google and payment processors removed (fixed 13 Dec 2026). |
| EV-05 | Risk treatment plan (sample risks R001–R002) | Existing portfolio artefact | 5.17, 6.3, 8.5, 8.15, 8.16 | Repo: Risk-Treatment-Plan | Draft with two sample risks only (passwords, log monitoring). Not a risk register; no owners/dates/residual risk. |
| EV-06 | Control implementation checklist | Existing portfolio artefact | 5.15, 5.16, 8.3, 8.5, 8.13 | Repo: Control-Implementation-Checklist | Template, all items unchecked. Evidence of intent, not implementation. |
| EV-07 | Annex A control mapping (draft) | Existing portfolio artefact | All | Repo: controls/Annex-A-Control-Mapping.md | Draft mapping of all 93 controls: 91 applicable, 2 not applicable, 0 implemented in simulation. Documentation maturity only. |
| EV-08 | Evidence index (this document) | Existing portfolio artefact | All | Repo: evidence/evidence-index.md | Index only; no screenshots/diagrams or operating evidence behind it yet. |
| EV-09 | TPRM Phase 1 draft (policy, inventory, tiering) | Simulated evidence | 5.19, 5.22 | GitHub: Third-Party-Risk-Management-/01-policy-inventory-and-tiering.md | Separate simulated supplier estate, decisions settled 13 Dec 2026. Adaptable to FinSecure; not FinSecure evidence as-is. |
| EV-10 | TPRM Phase 2 questionnaire draft | Simulated evidence | 5.20, 5.21 | GitHub: Third-Party-Risk-Management-/02-supplier-questionnaire.md | Tier-proportionate questionnaire with evidence expectations. Four worked simulated assessments published in that repo; not FinSecure evidence as-is. |
| EV-11 | SOC automation / phishing / detection labs | Existing portfolio artefact | 8.15, 8.16 (supporting only) | GitHub: SOC-Automation, Zenith_Phishing_Lab | Author's separate home-lab evidence. Supports skills claims; must not be presented as FinSecure monitoring evidence. |
| EV-12 | Vulnerability assessment lab | Existing portfolio artefact | 8.8 (supporting only) | GitHub: Vulnerability-Assessment-Lab | Separate Metasploitable lab. Supporting portfolio evidence only, not FinSecure vuln management. |
| EV-13 | Data handling pack: classification, labelling, transfer, retention/deletion, records, masking/test data, acceptable use, compliance checking | Planned | 5.10, 5.12, 5.13, 5.14, 5.33, 5.36, 8.10, 8.11, 8.33 | Planned: docs/ (not created) | Next drafting bundle. No simulated records invented. |
| EV-14 | Identity lifecycle pack: access control policy, JML, access reviews, privileged access, SoD, return of assets, leaver duties | Planned | 5.3, 5.11, 5.15, 5.16, 5.18, 6.5, 8.2 | Planned: docs/ (not created) | Stated project focus; highest-value next artefact. Entra ID lab brief exists separately as planned hands-on evidence. |
| EV-15 | Technical standards pack: endpoint, malware, config, network, crypto, SDLC/secure coding/testing, change, environment separation | Planned | 5.7, 8.1, 8.4, 8.7, 8.9, 8.19, 8.20, 8.21, 8.22, 8.24, 8.25, 8.26, 8.28, 8.29, 8.31, 8.32 | Planned: docs/ (not created) | Large bundle; split into cloud/platform and development standards when drafting. |
| EV-16 | Incident management pack: IR plan, triage, response, reporting channel, ICO notification | Planned | 5.24, 5.25, 5.26, 6.8 | Planned: docs/ (not created) | Critical for client-data FinTech; tabletop exercise could later provide labelled simulated evidence. |
| EV-17 | Continuity pack: disruption, ICT readiness, backup standard + restore test design, redundancy | Planned | 5.29, 5.30, 8.13, 8.14 | Planned: docs/ (not created) | No backup/restore evidence exists, simulated or real. |
| EV-18 | People pack: screening, employment terms, NDAs, remote working | Planned | 6.1, 6.2, 6.6, 6.7 | Planned: docs/ (not created) | Simulated HR artefacts; label clearly, invent no employee records. |
| EV-19 | Physical security pack: HQ perimeter/entry/monitoring, environmental, clear desk/screen, off-premises, media, disposal | Planned | 7.1–7.14 | Planned: docs/ (not created) | Single London HQ (hybrid working) now defined in scope; premises arrangements still to document. 7.12 not applicable: landlord/provider-controlled cabling. |
| EV-20 | Unaddressed gaps register (this index) | Gap | 5.6, 5.8, 5.27, 5.28, 5.32, 5.35, 5.37, 8.6, 8.12, 8.17, 8.18, 8.23, 8.27, 8.34 | This document | Controls with no artefact and no planned bundle yet. Recorded plainly; each needs a plan or an applicability re-check. |

## Inconsistencies found against published scope/policy — resolved 13 Dec 2026
- **Cloud provider:** standardised on AWS production (UK region) + Microsoft 365/Entra ID, Splunk retained; Google removed everywhere.
- **Payment processing:** explicitly out of scope (analytics only, no cardholder data, PCI DSS not applicable), recorded as a deliberate decision with a revisit trigger.
- **Staff count:** ~80 staff added to the profile and scope.
- **HQ:** single simulated London HQ, hybrid working, staff devices in scope — physical controls (7.x) now have premises to assess, though arrangements remain undocumented (still gaps).
- **Checklist vs policy:** checklist implies MFA/logging/backup/incident process as to-do items, while policy objectives read as current state — keep the in-progress labelling prominent to avoid overstating.

## Rules for adding evidence
1. Label every new artefact simulated/in-progress with a date and author.
2. Never backdate or invent operating records (training completions, access reviews, restore tests) — design the process, then create clearly-labelled simulated examples if needed.
3. Supporting lab evidence (EV-11, EV-12) stays supporting; it does not become FinSecure evidence by linking.
4. Update this index and the Annex A mapping together so IDs never dangle.

*Simulated project. All organisations, suppliers and findings are fictional.*
