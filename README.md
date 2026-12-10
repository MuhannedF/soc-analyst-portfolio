# SOC Analyst Evidence Portfolio

Hands-on evidence of the skills a Security Operations Centre (SOC) analyst uses, built through structured SOC analyst training and self-study. Each project is organised under the SOC skill it proves.

📑 **Contents page:** [SOC Evidence Portfolio Breakdown](SOC-Evidence-Portfolio-Breakdown.md)

## Projects

| No. | Project | Skill | Highlights |
|---|---|---|---|
| 2.1 | 🟩 [Phishing Email Analysis](02-Incident-Triage/2.1-Project-Phishing-Email-Analysis/) | Incident Triage | Real phishing email taken apart: failed SPF / DKIM / DMARC, sending IP traced to Google, link flagged by 9/93 vendors, Microsoft SCL 8, hidden tracking pixel, IOCs and next steps, plus a [MITRE ATT&CK mapping](02-Incident-Triage/2.1-Project-Phishing-Email-Analysis/MITRE-ATTACK-Mapping.md) (10 techniques, heatmap) |
| 2.2 | 🟥 [Incident Priority Guide (P1–P4)](02-Incident-Triage/2.2-Guide-Incident-Priority-P1-P4/) | Incident Triage | How a SOC rates alerts: Priority = Impact + Urgency, a priority matrix, P1–P4 examples, example SLA targets, and when to raise or lower a rating |
| 3.1 | 🟥 [Incident Response SOP](03-Incident-Response/3.1-SOP-Incident-Response/) | Incident Response | Step-by-step SOP for the six stages (Preparation, Identification, Containment, Eradication, Recovery, Lessons Learned) with checklists, roles, a mapping to NIST SP 800-61, a worked phishing example and an incident record template |
| 5.1 | 🟥 [Analyst Note – Phishing Incident](05-Customer-Relations/5.1-Analyst-Note-Phishing-Incident/) | Customer Relations | The phishing investigation rewritten as a customer-facing ticket note: summary, source and target info, P4 rating with reasoning, recommended actions and IOCs |
| 6.2 | 🟩 [Wireshark Malware Traffic Analysis](06-Networking-Fundamentals/6.2-Project-Wireshark-Malware-Traffic/) | Networking | Investigated a real malware capture (NetSupport RAT) in Wireshark: pivoted off a SIEM alert to find the infected host, MAC, host name, user account and full name, using display filters, with IOCs and ATT&CK mapping |
| 6.1 | 🟩 [Home Lab (VirtualBox)](06-Networking-Fundamentals/6.1-Project-Home-Lab-VirtualBox/) | Networking Fundamentals | Ubuntu sandbox VM with clipboard and drag-and-drop disabled, NAT networking, SHA256-verified installers and a clean snapshot |
| 7.1 | 🟧 [Game & Console Security Report](07-Threat-Intelligence/7.1-Report-Game-Console-Security/) | Threat Intelligence | The 2022 Rockstar GTA VI breach analysed like a SOC incident (timeline, kill chain, ATT&CK, detections), a PS5 jailbreak explained as four broken security boundaries, a threat model and static code review of ps5upload, and a comparison with Xbox Developer Mode |

## Coming next

- **1. SIEM:** SIEM home lab with Wazuh, collecting logs from the sandbox VM
- **1. SIEM:** a Windows Event ID cheat sheet, then a SIEM home lab with Wazuh
- **8. Managed Security Services:** MDR vs EDR vs XDR explainer

Categories are numbered to match the 8 SOC skill areas (SIEM, incident triage, incident response, ITSM, customer relations, networking, threat hunting and intel, managed security services). A category appears here once it has its first piece of evidence.

## About

Aspiring SOC analyst building hands-on evidence in incident triage, incident response, threat intelligence and SIEM, and working toward CompTIA Security+. This portfolio grows with every project.
