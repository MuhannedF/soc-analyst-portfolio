# 3.1 SOP – Incident Response (PICERL)

**A standard operating procedure for handling a confirmed security incident, from the first alert to the final review, written the way a SOC team would follow it.**

| | |
|---|---|
| **Type** | 🟥 SOP / user guide |
| **Written** | 8 December 2026 |
| **Based on** | Empirical Training, Cyber Foundations 4.2 (the incident response process), with the phases lined up against NIST SP 800-61 |
| **Works with** | [2.2 Incident Priority Guide (P1–P4)](../../02-Incident-Triage/2.2-Guide-Incident-Priority-P1-P4/) for rating the incident · [5.1 Analyst Note](../../05-Customer-Relations/5.1-Analyst-Note-Phishing-Incident/) for writing to the customer |

---

## Purpose

When an attack happens, people panic and steps get missed. This SOP gives everyone the **same plan in the same order**, so the SOC can:

- **limit the damage** and stop the attack spreading
- **get the business running again** as quickly as possible
- **learn from it**, so the same attack doesn't work twice
- **keep the customer's trust** by communicating clearly the whole way through

## Scope

Any alert that triage confirms is a **real security incident** (not a false positive), on any system the SOC monitors. P1 and P2 incidents follow every step; P3 and P4 incidents may close faster, but still go through the same stages.

---

## The six stages at a glance

Memory trick: **P**eople **I**n **C**yber **E**very **R**eal **L**esson.

| # | Stage | Goal in one line | Done when… |
|---|---|---|---|
| 1 | **Preparation** | Be ready *before* anything happens | Playbook, team, comms plan, tools and training are all in place |
| 2 | **Identification** | Spot it and confirm it's real | The incident is confirmed, scoped and given a priority |
| 3 | **Containment** | Stop it spreading | No further systems or accounts can be affected |
| 4 | **Eradication** | Remove it and close the hole | Malware and attacker access are gone; the root cause is fixed |
| 5 | **Recovery** | Get back to normal safely | Systems are back online and monitoring shows no sign of the attacker |
| 6 | **Lessons Learned** | Improve for next time | The report is written and improvements are assigned an owner |

**How this lines up with NIST.** NIST SP 800-61 (Rev. 2) groups the same work into four phases: *Preparation* · *Detection & Analysis* (= Identification) · *Containment, Eradication & Recovery* (= stages 3–5) · *Post-Incident Activity* (= Lessons Learned). Rev. 3 (2025) maps incident response onto the NIST Cybersecurity Framework 2.0 functions instead, but the work an analyst does is the same.

---

## Roles

| Role | Responsibility |
|---|---|
| **Tier 1 analyst** | Monitors alerts, triages, sets the first priority, escalates, writes the first analyst note |
| **Tier 2 / Tier 3 analyst** | Deep investigation, containment and eradication, root cause analysis |
| **Incident lead** | Runs the response, makes the calls, chairs the **war room** for P1/P2 incidents |
| **Communications lead** | Keeps the customer, management and (if needed) legal informed: the right information to the right people at the right time |
| **Customer / IT team** | Approves and carries out actions on their own systems (resets, rebuilds, patching) |

---

## Stage 1 – Preparation

*Everything here is done on a quiet day, not during an attack.*

- [ ] **Playbook**: written policies and procedures for common incidents (phishing, malware, compromised account, ransomware)
- [ ] **Team**: named people with clear roles, plus an on-call rota and a war room process for major incidents
- [ ] **Communication plan**: contact list for the customer and internal teams, how and when each priority is reported (see the SLA targets in [2.2](../../02-Incident-Triage/2.2-Guide-Incident-Priority-P1-P4/))
- [ ] **Tools**: SIEM, EDR, ticketing system, a safe analysis machine, and log access are all set up and tested
- [ ] **Training**: regular drills and **tabletop exercises** so everyone knows their part
- [ ] **Backups**: important systems are backed up and the restore has been tested

**Output:** a team and toolset ready to respond.

---

## Stage 2 – Identification

- [ ] **Acknowledge** the alert in the SIEM (set *In Progress*, assign it to yourself) so no one duplicates the work
- [ ] **Investigate**: read the alert details, pivot on the user, device and IP, run reputation checks (VirusTotal, AbuseIPDB, urlscan)
- [ ] **Decide**: is this a **false positive** or a **real threat**? If false positive, close it with a reason and suggest tuning the rule
- [ ] **Scope** it: which users, devices and data are affected? When did it start?
- [ ] **Set the priority** using **Impact + Urgency** ([2.2 guide](../../02-Incident-Triage/2.2-Guide-Incident-Priority-P1-P4/))
- [ ] **Escalate** to Tier 2/3 if needed; for **P1/P2**, phone the customer and open a war room
- [ ] **Start the timeline**: write down every finding and action with a UTC timestamp from this point on
- [ ] **Send the first analyst note** to the customer ([5.1 example](../../05-Customer-Relations/5.1-Analyst-Note-Phishing-Incident/))

**Output:** a confirmed, prioritised incident with a ticket and a timeline.

---

## Stage 3 – Containment

**Short term: act fast**
- [ ] **Isolate** affected devices from the network (for example, EDR network isolation) so the attack can't spread or move **laterally**
- [ ] **Disable or lock** compromised accounts and end their active sessions
- [ ] **Block** malicious IPs, domains and file hashes at the firewall, proxy, email gateway and EDR

**Preserve evidence**
- [ ] **Back up / image** affected systems *before* cleaning them, so the investigation and any legal case aren't lost

**Long term: hold the line**
- [ ] Put stronger controls in place while the clean-up is planned (firewall rules, network segmentation, extra monitoring on the affected area)
- [ ] Control network traffic so only the connections the business needs can reach the affected area

**Output:** the incident can no longer spread. Customer updated.

---

## Stage 4 – Eradication

- [ ] **Find the root cause**: how did the attacker get in? (phishing, unpatched vulnerability, weak password…)
- [ ] **Remove** every trace: malware, malicious files, persistence (scheduled tasks, new accounts, startup items), attacker tools
- [ ] **Fix the hole**: patch the vulnerability, reset credentials, change the misconfiguration
- [ ] **Harden**: update policies, patch other systems with the same weakness
- [ ] **Double-check**: run full scans; if in doubt, **wipe and rebuild** the machine from a clean image

**Output:** the threat and its way in are both gone.

---

## Stage 5 – Recovery

- [ ] **Restore** cleaned or rebuilt systems to the network, carefully and one at a time
- [ ] **Restore data** from clean backups if anything was lost or damaged
- [ ] **Confirm** with the customer that the systems and users are working normally
- [ ] **Monitor closely** for an agreed period (for example 7–30 days) for any sign of the attacker returning (**persistence**), on both the device and the user's account

**Output:** business back to normal, with extra monitoring in place.

---

## Stage 6 – Lessons Learned

Hold a review meeting **within about two weeks** of closing a P1 or P2 incident, while it's fresh.

- [ ] **Timeline**: walk through what happened, from first sign to recovery
- [ ] **Root cause**: confirm exactly why the attack worked
- [ ] **How did we do?** Were we fast enough? Did the actions work? What went well, and where did we fall short?
- [ ] **Improve**: agree changes to the playbook, detection rules, tools or training, each with an **owner and a deadline**
- [ ] **Write the final incident report** and send it to the customer, then close the ticket

**Output:** a final report and a list of improvements, which feed back into **Stage 1**.

---

## Worked example (simulated)

My [2.1 phishing email](../../02-Incident-Triage/2.1-Project-Phishing-Email-Analysis/) was caught in Junk and nobody clicked, so in real life it stayed a **P4**. To practise this SOP, here is the same email **if things had gone worse**: a user opened it from Junk, clicked the link and **typed their password** into the fake page.

| Stage | What the SOC would do |
|---|---|
| **Identification** | Proxy logs show the user visited the phishing domain; a sign-in from an unfamiliar IP follows 20 minutes later. Confirmed real. Impact medium (one account, with access to email), urgency high (attacker may be logged in) → **P2**. Phone the customer and open the ticket and timeline. |
| **Containment** | Disable the account and end all its sessions. Block the phishing domain, sending address and IP. Check for other users who received or clicked the same email. Save the email and logs as evidence. |
| **Eradication** | Root cause: credential phishing. Reset the password, turn on MFA, and remove anything the attacker added (mail forwarding rules, new devices, OAuth app consents). |
| **Recovery** | Re-enable the account with the new password and MFA. Watch its sign-ins and mailbox rules closely for 30 days. |
| **Lessons Learned** | Why could a user open a link from Junk? Was MFA missing? Actions: enforce MFA for all users, block links in Junk mail, run phishing awareness training. |

---

## Incident record template

Copy this into the ticket and fill it in as you go.

```
Ticket ID:
Priority (P1–P4) and reason:
Incident lead:
Detected (UTC):            Contained (UTC):            Closed (UTC):

Summary (2–3 lines):
Affected users / devices / data:
Root cause:

Timeline (UTC – action – who):
-
-

Containment actions:
Eradication actions:
Recovery actions:
IOCs (defanged):
Lessons learned / improvements (owner – deadline):
```

---

## What I learned writing this

- Incident response is a **cycle**, not a straight line: Lessons Learned feeds back into Preparation.
- **Containment** traps the attack; **Eradication** removes it *and* closes the way in. Skip the second part and the attacker just comes back.
- **Back up and preserve evidence before you clean.** Wiping a machine first destroys the proof of what happened.
- Communication runs through every stage, not just the end: the customer should never be left wondering what's going on.
