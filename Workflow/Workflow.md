# SOC Incident Analysis Guide

| Step | Action | Purpose |
|---|---|---|
| 1. Identification | Review the alert or incident report. | Determine what triggered the investigation. |
| 2. Evidence Collection | Collect relevant logs, timestamps, IP addresses, and system information. | Establish the available facts surrounding the incident. |
| 3. Analysis | Review collected evidence for suspicious activity, patterns, and inconsistencies. | Determine whether the activity represents a potential security incident. |
| 4. Classification | Determine the incident type, severity, and affected systems. | Establish the scope and priority of the incident. |
| 5. Containment | Recommend or perform authorized actions to limit further impact. | Prevent the incident from spreading or causing additional damage. |
| 6. Escalation | Forward findings and supporting evidence to the appropriate personnel when necessary. | Ensure the incident receives an appropriate response. |
| 7. Remediation and Recovery | Remove the identified threat and restore affected services with proper authorization. | Return affected systems to normal operation. |
| 8. Documentation | Record findings, actions taken, limitations, and recommendations. | Maintain an accurate record of the investigation. |
| 9. Review | Evaluate the incident and identify potential security improvements. | Reduce the likelihood of similar incidents occurring. |

## General Guidelines

- Distinguish confirmed findings from assumptions.
- Preserve original evidence whenever possible.
- Document actions and their associated timestamps.
- Do not exceed established authorization or investigation scope.
- Escalate incidents when additional expertise or authority is required.

The tools I would use for this depends on the OS, assuming Windows, they would be Windows proprietary event logs. If they were Linux, I would use an ELK stack (ElasticSearch, LogStash, and Kibana) 

Ai can be used to assist in sorting through data, determining if escalation should be done, with confirming its beliefs. Any information provided to an AI assistant will be combed over to remove any sensitive information prior to prompting.
