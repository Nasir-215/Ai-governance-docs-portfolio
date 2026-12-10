# AI INCIDENT REGISTER

**Organization:** Calderwood Group (fictional, for demonstration)  
**System:** TalentFlow, AI recruitment assistant  
**Register owner:** Head of People  
**Operational reporting:** Report suspected incidents immediately; create or update the register as soon as practicable and no later than one working day  
**Review:** Monthly for patterns and quarterly alongside the impact assessment and fairness monitoring  
**Status:** Demonstration register and process.

## 1. What must be reported

Report any suspected:
- unfair or discriminatory ranking or outcome;
- applicant being filtered out, suppressed or denied human consideration;
- material error, inaccurate output or unexplained performance change;
- loss or circumvention of human oversight;
- unauthorised model, criteria, configuration, supplier or data change;
- privacy, security, access-control or data-retention concern;
- failure to provide required applicant information or human-review route;
- supplier incident that may affect TalentFlow or applicant data.

Report concerns even when the cause or impact is not yet known. The one-working-day register deadline is an administrative outer limit, not a reason to delay immediate escalation or containment.

## 2. Severity classification

Severity is initially assessed using the highest credible impact and urgency. Reassess as evidence develops.

- **Low:** Isolated, readily reversible issue with no known adverse employment outcome, no indication of systemic impact and no suspected personal data breach. Record and correct; monitor for recurrence.
- **Medium:** Credible risk of unfair treatment, repeated errors, a complaint affecting an applicant, control weakness, or a limited incident requiring investigation and possible process pause. Escalate to the Head of People promptly; consider suspending the affected function.
- **High:** Actual or credible widespread/systemic discrimination, applicant exclusion, material impact on employment decisions, loss of meaningful oversight, serious security compromise, suspected significant personal data breach, or inability to contain the issue. Immediately suspend the affected function or system, notify the Head of People and relevant control owners, and escalate to the CEO.

Severity is an operational triage tool, not a legal classification. Legal reporting duties are assessed separately.

## 3. Immediate response and escalation

1. **Protect applicants:** Pause affected reviews or decisions. Prevent further use of suspect outputs. Where appropriate, arrange independent human reconsideration of affected applications.
2. **Contain:** The Head of People or designated incident lead may suspend TalentFlow or the affected feature. The technical/service owner preserves logs, configuration, model/version details and relevant records, and coordinates supplier escalation.
3. **Notify internally:** Notify the Head of People immediately. Involve the Data Protection Lead for privacy or personal-data concerns, the technical/service owner for technical/security concerns, and the CEO for high-severity or unresolved risks.
4. **Assess external duties:** The Data Protection Lead assesses whether a personal data breach has occurred and whether GDPR Articles 33 or 34 notification duties apply. Where Article 33 applies, notification to the supervisory authority is required without undue delay and, where feasible, within 72 hours after awareness. Assess other applicable AI, employment, cybersecurity, contractual and jurisdictional reporting duties separately.
5. **Investigate:** Establish scope, affected applicants, timeline, root cause, supplier involvement, model/version, data and criteria involved, and whether previous decisions require reconsideration.
6. **Correct and verify:** Assign a named owner and due date. Define a testable acceptance criterion, retest, document evidence and obtain approval before closure.
7. **Restart safely:** Restart only after containment, investigation, remediation, appropriate retesting and impact reassessment, and written approval by the Head of People. High-severity cases also require CEO approval. Record the rationale and any residual risk.

An AI fairness incident is not automatically a personal data breach. A personal data breach can occur independently of a fairness incident. Each classification and notification decision must be documented.

## 4. Required register fields

Each entry records:
- incident ID, date/time detected and date/time reported;
- reporter's name and contact route;
- system, supplier, model/version and configuration where known;
- plain-language description and suspected trigger;
- affected process, applicants and potential/actual impact;
- initial and revised severity, with reasons;
- immediate protective action, containment and suspension status;
- internal notifications and supplier escalation;
- privacy/security assessment and external notification decision, including rationale and deadlines;
- investigation findings and root cause, when known;
- corrective and preventive actions, named owners and due dates;
- verification evidence and acceptance criteria;
- decision on affected prior outcomes and applicant communication;
- restart approval, residual risk, closure date and sign-off.

An entry is not closed merely because an action was assigned or a deadline passed. Closure requires evidence that the corrective action worked, confirmation that affected applicants and decisions were addressed, and the required owner's sign-off. Open actions remain visible and are escalated when overdue.

## 5. Worked example (fictional)

**Incident:** INC-2026-004  
**Reported:** 3 June 2026 by recruiter S. Karim  
**Description:** An applicant with a career break was ranked at the bottom of a 40-application review queue despite apparently meeting the advertised criteria.  
**Initial severity:** Medium, pending investigation.  
**Immediate action:** Recruiter paused the affected selection decision, reviewed the original application independently, restored the applicant to active human consideration and recorded the rationale. The incident was referred to the Head of People.  
**Investigation finding:** Historical hiring data appeared to associate employment gaps with lower ranking. The finding required technical validation; it was not assumed from the single case alone.  
**Corrective action:** Technical/service owner and supplier to test the effect of employment gaps and related proxy features; Head of People to review criteria and affected decisions; Data Protection Lead to oversee any fairness-audit data.  
**Due date:** 1 July 2026.  
**Closure condition:** Documented test results show the suspected effect has been removed or acceptably mitigated; affected applications have been reconsidered by a human; the impact assessment and oversight materials are updated; follow-up monitoring is scheduled.  
**Status:** The original example's “closed” status is replaced with **open pending verification**. No closure is claimed without evidence.

Career-break analysis is a targeted test of a potentially relevant disadvantage, not a substitute for demographic fairness analysis. Any use of demographic or protected-characteristic data must follow the separate fairness-audit data governance controls.

## 6. Learning and reporting

The register informs monthly override and review-quality analysis, quarterly drift and fairness monitoring, supplier performance reviews, the annual impact assessment and any legally required bias audit. Trends are analysed for recurring causes, affected groups, process weaknesses and effectiveness of corrective action.

## 7. Framework mapping

This process supports incident management and risk treatment themes in the NIST AI RMF Manage function and ISO/IEC 42001 corrective-action requirements, and relevant EU AI Act logging, monitoring and incident-related duties where applicable. NYC Local Law 144 audit obligations and GDPR personal-data-breach duties are assessed according to their specific legal scope. This mapping is not a legal determination or certification.