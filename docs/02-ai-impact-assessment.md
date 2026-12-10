# AI IMPACT ASSESSMENT

**Organization:** Calderwood Group (fictional, for demonstration)  
**System assessed:** TalentFlow, AI recruitment assistant  
**Assessment owner:** Head of People, supported by the Data Protection Lead and technical/service owner  
**Review:** At least annually, and before or after any material change to purpose, model, supplier, data, criteria or deployment context  
**Status:** Demonstration assessment. Ratings remain provisional until supported by operational evidence.

## 1. Purpose, context and decision boundary

TalentFlow analyses applications against advertised role criteria and prioritises them in a human review queue. It does not reject, exclude or mark applicants ineligible. Every application remains accessible to an authorised recruiter and must receive human consideration. The recruiter reviews the complete applicant population, has access to the original application and criteria, and can disregard or override the ranking.

If the deployed configuration filters applicants out of human consideration, this assessment no longer describes the system and use must be suspended pending reassessment.

## 2. People and interests affected

- Applicants, including people with non-linear career histories, career breaks, disabilities, atypical qualifications or different ways of presenting relevant experience.
- Recruiters, whose workload, attention and professional judgement may be shaped by system rankings.
- The organisation, which faces legal, operational, reputational and workforce risks if the tool produces unfair or unreliable outcomes.

## 3. Expected benefits and assumptions

Potential benefits include faster organisation of applications and more consistent attention to published role criteria. These benefits are hypotheses to be measured, not established outcomes. Speed or consistency must not be treated as evidence of fairness or accuracy.

## 4. Risk assessment method

Risks are assessed across **likelihood** and **impact**, each rated Low, Medium or High. The overall rating is a reasoned qualitative judgement, not a statistical estimate:

- **High:** credible potential for serious or widespread harm, or a control failure that could materially affect access to employment.
- **Medium:** meaningful adverse impact is plausible but bounded by effective controls and timely detection.
- **Low:** limited impact is reasonably expected and supported by current evidence.

The assessment records inherent risk before controls and residual risk after controls. A residual rating may not be lowered merely because a control is written into a policy. Evidence of design, implementation and operating effectiveness is required. Where evidence is absent, the rating remains provisional and must not be represented as verified.

## 5. Risks, controls and evidence required

### 5.1 Discrimination and proxy effects
**Risk:** Historical hiring patterns, proxy variables, language patterns or gaps in employment may disadvantage applicants whose experience does not resemble past successful candidates.  
**Inherent risk:** High.  
**Controls:** Use documented, job-related and advertised criteria only; prohibit protected-characteristic features and unjustified proxies; validate performance across relevant applicant groups where lawful data and adequate sample sizes permit; conduct independent bias audits where legally required; investigate material disparities; preserve recruiter authority to disregard rankings.  
**Evidence:** Criteria-to-feature mapping, validation protocol, subgroup methodology, audit reports, investigation records and documented remediation.  
**Residual risk:** Provisional Medium only after controls are evidenced; otherwise High.

### 5.2 Applicants overlooked or effectively excluded
**Risk:** A low ranking may cause recruiters to overlook a qualified applicant, even if the system formally does not reject them.  
**Inherent risk:** High.  
**Controls:** No automated rejection or exclusion; preserve the complete application population; require human consideration of every application; make original application material and criteria available; record reasons for selection decisions; provide an accessible route to request human review.  
**Evidence:** Queue/configuration tests proving no application is suppressed, complete-population review logs, sampling of reviewer decisions and complaint outcomes.  
**Residual risk:** Provisional Medium after successful testing and monitoring.

### 5.3 Automation bias and weak human oversight
**Risk:** Reviewers may defer to rankings, particularly under workload or time pressure.  
**Inherent risk:** High.  
**Controls:** Training on limitations and challenge techniques; access to original applications and criteria; authority to reorder, override, pause or reject the system output; adequate review capacity; second-review sampling; monitoring of review quality and override patterns.  
**Evidence:** Training records, workload/capacity data, review samples, reasons recorded, quality-assurance findings and corrective actions.  
**Residual risk:** Provisional Medium after operating-effectiveness evidence.

### 5.4 Transparency and applicant rights
**Risk:** Applicants may not understand how AI assists screening or how to seek human review.  
**Inherent risk:** Medium.  
**Controls:** Clear, accessible notice before or at the relevant point of application; explain the system's role, the limits of its authority and the route to contact a human; provide any additional notices required by applicable law.  
**Evidence:** Approved notice versions, delivery records, accessibility checks and requests/complaints log.  
**Residual risk:** Provisional Low to Medium, subject to evidence and jurisdictional review.

### 5.5 Data protection, security and retention
**Risk:** Excessive collection, sensitive information in free text, inappropriate access, supplier reuse, or retention beyond necessity.  
**Inherent risk:** High.  
**Controls:** Data minimisation, access control, security review, supplier due diligence and contractual limits, documented lawful basis and privacy information, deletion schedule, backup handling, and separate governance for any fairness-audit data. A DPIA must be considered and completed where required by GDPR or applicable local law.  
**Evidence:** Data-flow map, records of processing, lawful-basis assessment, DPIA screening/assessment, access logs, supplier terms, deletion tests and audit-data access register.  
**Residual risk:** Provisional Medium pending evidence.

## 6. Fairness-audit data governance

Operational screening data and fairness-audit data must be kept conceptually and technically separate. Demographic or protected-characteristic data must not be used as ranking inputs. Before any collection or use, the Data Protection Lead must document the purpose, necessity, lawful basis, applicable special-category condition where relevant, transparency, access restrictions, retention, aggregation and safeguards against re-identification. Small sample sizes and missing data must be disclosed as limitations. If lawful processing and adequate safeguards cannot be established, do not collect or use the data; document the resulting limits on fairness assurance and identify alternative testing methods.

A fairness audit is not proof that all forms of discrimination are absent. Findings require interpretation, investigation and documented action.

## 7. Retention and deletion

Twelve months is a provisional operational assumption, not a legal safe harbour. The Data Protection Lead must justify the period against the purpose, necessity, lawful basis, applicable limitation periods and jurisdiction-specific duties. The schedule must identify when the period starts, exceptions and holds, supplier copies, backups, deletion verification and the process for responding to access or erasure requests.

## 8. Legal and framework applicability

- **EU AI Act:** Employment-related systems used for recruitment or selection may be high-risk under Annex III, subject to scope and applicable dates. The organisation must verify the actual classification and applicable obligations, including relevant deployer duties, human oversight, logging, monitoring and cooperation with the provider. Article 27 fundamental-rights impact assessments apply to specified deployer categories and circumstances; they are not a universal requirement for every private employer. This broader assessment does not replace an Article 27 assessment where one is legally required.
- **GDPR Article 22:** Assess whether any decision is solely automated and produces legal or similarly significant effects. Meaningful human review must involve competent, authorised consideration with the ability to change the outcome. Other GDPR requirements apply regardless.
- **NYC Local Law 144:** Confirm whether the tool qualifies as an AEDT and whether the relevant employment use is covered. If so, complete the required independent bias audit, make the required information publicly available and provide candidate/employee notice within the applicable timeframe before use.
- **NIST AI RMF / ISO/IEC 42001:** Used as reference frameworks for risk governance and management. No certification or conformity is claimed.

## 9. Residual risk decision and approval

**Overall residual risk:** Provisional **Medium**, not Low, until the evidence listed above demonstrates that controls operate effectively. If complete-population human consideration, lawful data handling, or effective incident response cannot be demonstrated, the relevant use must not proceed or must be suspended.

The Head of People accepts operational risk only after reviewing evidence and documented advice from the Data Protection Lead and technical/service owner. High residual risks require documented treatment, escalation to the CEO and a decision not to deploy or to suspend the affected use. Acceptance does not override legal obligations.

## 10. Review triggers and records

Reassess after a model or supplier change, criteria change, new data source, new jurisdiction, material performance shift, fairness concern, complaint pattern, security event or incident. Retain assessment versions, evidence references, approvals, open actions and review dates in the controlled governance record.