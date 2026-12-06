Assuming the role of a junior SOC analyst, my findings should go to the next person above me, a SOC analyst, or potentially a Senior if the issue is severe enough. For the purposes of my findings (I am utilizing Analysis Entry number two for this escalation) I should do everything within my power to solve this issue on my own, only when I have either exhausted all my options, or if there are more pressing things for me to tend to, should I escalate to a SOC analyst. 

I feel as if, unless the affected computer needs the address it is attempting to resolve for work, the issue could wait for as long as need be. A failed ARP is not indicative of an attack, nor is it cause for major concern, something that could be a very simple fix. 

We don't exactly know why the PC failed to draw the address name, which could be useful to know if any other PCs encounter the same issue. 


Week 8 Splunk AI: 
AI usage record:
Tool: ChatGPT (GPT-6.2)
Date: December 5, 2026
Purpose: Generate a simulated analyst handoff using sanitized investigation evidence 

Prompt: Generate a 120-word draft from sanitized note IDs; retain the actual tool/date/prompt/response. Verify two material statements against original simulation evidence, check proposed versus performed actions and authorization 

Generated response: During a simulated Splunk investigation, sign-on activity was reviewed to assess potentially unauthorized access. The investigation overview provided event context and ownership information (SPL-01), while search functionality supported evidence retrieval (SPL-02). Event records contained geographic and authentication information (SPL-03), and observable attributes and scores supported investigation prioritization (SPL-04). Geographic information alone cannot establish malicious activity or confirm unauthorized access. An alternative explanation is legitimate authentication through a VPN or an unfamiliar network. The proposed next step is to compare authentication records against expected user activity and review associated observables. This information should be forwarded to a security operations analyst for further investigation. All observations were obtained during an educational simulation; no live containment, remediation, or production deployment was performed or verified.

Analyst revised handoff: Upon viewing a simulated Splunk investigation, various sign-on logs were reviewed to identify potentially malicious attempts to access the network. The investigation provided context and ownership information for the logs (SPL-01), while Splunk's search feature allowed analysts to quickly find specific pieces of data (SPL-02). Event records also contained geographic and authentication data (SPL-03) and observables provided event scoring to gauge prioritization (SPL-04). Geographic data alone cannot determine if an attempt was malicious as the attempt could have been made within a VPN or on an unknown network. The proposed next step is to compare authentication over known good user activity and review associated observables. This information should be forwarded to a security operations analyst for further investigation. All observations are fictitious and obtained within an educational environment; no containment, remediation, or production was performed or verified.

Analyst Entries: SOC-Case-Analyst-Playbook/Workflow/Analysis-Entries.md at main · L-M-S1/SOC-Case-Analyst-Playbook 

I would hand this off to a Mid or Senior level SOC analyst, I believe they should have decision making authority on next steps.
