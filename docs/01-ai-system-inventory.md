# AI SYSTEM INVENTORY

**Organization:** Calderwood Group (fictional, for demonstration)  
**System:** TalentFlow, an AI recruitment assistant  
**Document owner:** Head of People  
**Review cycle:** Quarterly, and after any material system, supplier, data or purpose change  
**Status:** Demonstration record. Operational fields marked “to be confirmed” must be completed before real deployment.

## 1. Purpose and permitted function

TalentFlow supports first-round recruitment administration by analysing submitted applications against advertised role criteria and producing a ranked review queue.

**Decision boundary:** TalentFlow may prioritise applications for human review. It must not reject, exclude, mark ineligible, or permanently remove an applicant from consideration. Every application must remain accessible to an authorised recruiter and receive human consideration under the organisation's recruitment process. If the product configuration cannot preserve this boundary, the affected function must not be used.

The system does not make hiring decisions, issue offers, contact applicants, or change selection criteria autonomously.

## 2. Lifecycle and accountability

- **Lifecycle stage:** Recorded as in production since March 2026 for this fictional scenario.
- **Accountable system owner:** Head of People.
- **Operational reviewer:** A named recruiter for each recruitment exercise.
- **Data protection oversight:** Data Protection Lead.
- **Technical/service owner:** To be named before operational use.
- **Supplier and model provider:** To be identified in the procurement record, including contractual support, incident notification, audit cooperation, model-change notice and data-processing responsibilities.
- **Model name, version, deployment configuration and last validation date:** To be recorded in a controlled technical record before each production release. No version identifier is assumed in this demonstration.

The Head of People remains accountable for the employment use case. Supplier involvement does not transfer the organisation's responsibilities.

## 3. Data inventory and handling

**Operational screening inputs:** CVs, cover letters and structured application answers, limited to information necessary to assess the advertised role criteria.

**Screening boundary:** Special-category data is not intentionally requested or used as a ranking feature. The organisation must assess whether such information is nevertheless present in free-text documents and apply appropriate access, minimisation and handling controls.

**Fairness-audit data:** Where lawful and necessary, demographic or other protected-characteristic information used for equality monitoring must be collected or accessed separately from operational screening data. It must not be exposed to the ranking process or recruiters making individual selection decisions, except where a specific lawful process requires otherwise. Access, purpose, lawful basis, retention, aggregation and safeguards must be documented by the Data Protection Lead before collection or use. If an adequate lawful basis and safeguards cannot be established, the data must not be collected for this purpose.

**Retention:** The current demonstration assumption is 12 months after the relevant recruitment exercise. This is not a universal legal retention period. Before operational use, the Data Protection Lead must document the purpose, necessity, lawful basis, applicable limitation periods and jurisdictional requirements, then approve a shorter or longer period where justified. Deletion must cover supplier-held copies and backups according to documented schedules and contractual terms.

## 4. Human role and decision boundary

A named recruiter reviews the complete application population, not only the highest-ranked candidates, before any selection decision or candidate contact. The ranking is advisory. The recruiter can disregard it, reorder the queue, request correction or suspend use. The recruiter must have access to the original application and advertised criteria.

A review that merely confirms the system output without independent consideration is not meaningful oversight. No shortlist or decision may proceed where the required review has not occurred.

## 5. Risk and regulatory context

- **EU AI Act:** Recruitment and candidate-selection systems may fall within the high-risk employment category in Annex III, subject to the Act's scope, definitions, exclusions and applicable dates. The organisation must confirm the system's legal classification and applicable provider/deployer duties for the actual deployment.
- **GDPR:** Article 22 may apply where a decision is based solely on automated processing and produces legal or similarly significant effects. Human involvement must be genuine and capable of changing the outcome; the presence of a nominal human reviewer does not by itself settle the question. Other GDPR duties, including lawful basis, transparency, data minimisation, accuracy, security and retention, remain relevant.
- **NYC Local Law 144:** Apply only where the tool and employment use meet the law's AEDT and territorial criteria. Where covered, required bias-audit, publication and candidate-notice obligations must be completed before use and maintained on the required schedule.
- **NIST AI RMF and ISO/IEC 42001:** Used as governance reference frameworks. This mapping is not a certification or conformity claim.

## 6. Monitoring, change and evidence

Known limitation: rankings may reproduce patterns in historical hiring data or respond poorly to non-linear career paths, career breaks, atypical experience and incomplete application formats.

At minimum, retain:
- approved role criteria and version history;
- system and model version, supplier notices and release/change records;
- validation and performance evidence;
- complete-population review records and reviewer decisions;
- fairness-monitoring methodology, lawful data basis and results, where applicable;
- override, complaint, incident and corrective-action records;
- retention/deletion evidence and supplier assurance records.

The Head of People reviews the system quarterly with the Data Protection Lead and technical/service owner. Material changes require documented impact reassessment and approval before release.