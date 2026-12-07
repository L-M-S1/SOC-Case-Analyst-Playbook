# Organizational Security — Incident Triage and Handoff

## Purpose and scope

**Purpose.** Give reasonable direction for next steps in the investigation by starting what has been done. The handoff explains what triggered the review, what the evidence supports, what remains uncertain, and who owns the next check.

**Scope.** The handoff covers the initial review of suspected incidents in authorized training exercises, from the trigger through a recommendation to investigate, escalate, or close. It records actions already performed, proposed next steps, and who must approve any change to systems or access.

## Triage workflow

| Step | Input | Action | Evidence recorded | Owner |
|---|---|---|---|---|
| 1. Investigation start | Alert, user report, or exercise | Open a case and note what prompted review, when it happened, and what is in scope. | Case ID, trigger, source, timestamp and time zone, known affected asset or service | Intake, possibly junior analyst |
| 2. Review evidence | Case details and approved evidence sources | Review the original events with authorized read-only access. Save approved references in the file. | Evidence IDs, sources, event times, query or review window, and gaps in coverage | Next analyst up, possibly an investigator |
| 3. Test | Evidence references and available baseline or change records | Compare observations across sources. Check one alternative and identify the evidence still needed. | Evidence supporting each claim, alternative explanation, results from checks | Investigator |
| 4. Assess impact | Supported finding, affected scope, and open questions | Use the decision table to recommend investigation, escalation, or closure. Flag active risk promptly through the approved channel. | Recommended disposition, impact or urgency rationale, and unresolved facts | Investigating analyst |
| 5. Route the handoff and request approval | Finding, disposition, and proposed next action | Send the handoff through the authorized channel. Name the receiving owner and request approval for any action that changes system state or access. | Recipient, proposed action, approval status, and next check owner | Investigating analyst hands off to the incident lead or receiving analyst |
| 6. Record | Approval decision, follow-up findings, or closure review | Log authorized actions that were actually performed, their results, and any outstanding work. Record closure approval where required. | Approver, decision and time, action performed and result, or closure rationale | Assigned responder records actions. Incident lead reviews disposition. |

## Disposition and approval

| Decision | Conditions | Approval limit |
|---|---|---|
| Investigate | Evidence is incomplete or supports more than one explanation, and no urgent escalation condition has been identified. | The assigned analyst may perform authorized read-only checks within scope. Expanded access or evidence collection requires authorization under policy. |
| Escalate | Evidence suggests ongoing unauthorized activity or material impact, or the issue exceeds the analyst’s access or authority. | The analyst can notify the incident lead through the approved channel. The designated approver must authorize containment or changes to access, hosts, or network controls. |
| Close | Evidence supports an expected explanation, or documented closure criteria are met and remaining uncertainty is recorded. | The analyst may recommend closure. The designated incident lead approves closure under this example workflow and records the rationale. |

## Reusable handoff template

| Field | Fill in |
|---|---|
| Case and scope | Case ID, exercise or live environment, timestamp and time zone |
| Trigger and finding | What prompted review and the conclusion the evidence supports |
| Evidence and uncertainty | Evidence IDs, source references, limitations, and a plausible alternative |
| Recommendation and urgency | Proposed next action and why it is needed now |
| Approval | Who can authorize it and whether approval is pending or recorded |
| Actions performed | What was actually done, by whom, when, and with what result |
| Receiving role and next check | Who owns the next check, what they should verify, and when |

## Invented practice example — Backup alert after maintenance

An overnight alert reports a missed backup on a fictional lab file server. In this practice scenario, `PRACTICE-01` is the scheduler status showing a missed run, and `PRACTICE-02` is an approved maintenance entry covering the same time window. The overlap makes a planned restart a plausible explanation. Backup failure remains possible because the last successful backup has yet to be verified.

The analyst recommends an investigation and hands the check to the administrator. The next check is to confirm the last successful backup and review the next scheduled job result. The example describes a review and a recommendation.

## Week 8 Splunk simulation — AI use and verification

On December 5, 2026, I used ChatGPT (GPT-6.2, as recorded in the Week 8 submission) to draft a 120-word handoff from sanitized evidence IDs `SPL-01` through `SPL-04`. The prompt asked for the trigger, evidence, limitations, an alternative explanation, the proposed next check, and the receiving role. The response was a draft for analyst review. The verification method was to compare material draft statements with the original screenshots, narrow any claim that exceeded the evidence, and check whether each response action was proposed, authorized, or performed.

| Source check | Result and treatment |
|---|---|
| SPL-03 — event list | The list shows sign-on and geographic information. I limited the finding to the sign-on activity reviewed in the simulation. Legitimate VPN use remained a possible, unverified explanation. |
| SPL-04 — observables | The screenshot shows observable attributes and scores. I revised the wording to say the scores were available to inform prioritization. Whether anyone used them to set a priority remains unverified. |

**Final analyst judgment.** The sign-on warrants a follow-up check. Whether the activity was expected remains unresolved. The recommended next check is for the analyst to compare the sign-on time and source IP with authorized VPN or authentication records, if available. The work performed was a simulation evidence review.

## Limitations and reflection

Screenshots capture a limited view. Geographic information may reflect a network exit point, and an observable score needs the context of the underlying event.

The Week 8 review showed me how useful Splunk is as a tool, I personally had no idea it was capable of everything I use it for. I will say, it is not without its limitations. 

## Related link

- [NIST SP 800-61 Rev. 3 — Incident Response Recommendations and Considerations for Cybersecurity Risk Management](https://csrc.nist.gov/pubs/sp/800/61/r3/final). The NIST guidance connects incident response with cybersecurity risk management. This playbook applies that guidance to a training workflow for detection, review, and response decisions.

