# 2.2 Guide – How a SOC Sets Incident Priority (P1–P4)

**A one-page guide to deciding how urgent a security alert is, the way a SOC analyst does it during triage.**

| | |
|---|---|
| **Type** | 🟥 User guide |
| **Written** | 7 December 2026 |
| **Based on** | Empirical Training, Cyber Foundations 4.3 (incident handling and triage) |
| **Used in** | [5.1 Analyst Note – Phishing Incident](../../05-Customer-Relations/5.1-Analyst-Note-Phishing-Incident/), where the email is rated using this guide |

---

## Why priority matters

A SOC can receive hundreds of alerts a day. Priority decides **which one gets worked first**, **who works it**, and **how quickly the customer hears about it**. Rate it too low and a real attack sits in the queue; rate it too high and the team wastes time while real incidents wait.

Alerts arrive **unclassified** (sometimes marked P5). The analyst sets the priority **during triage**, once they understand what the alert is.

---

## The formula

> ### Priority = Impact + Urgency

| | Question to ask | Low | Medium | High |
|---|---|---|---|---|
| **Impact** | *How much damage could this do?* | One user or device, no sensitive data | A team, a server, or some sensitive data | The whole business, critical systems or lots of sensitive data |
| **Urgency** | *How fast is it getting worse?* | Already contained or blocked; can wait | Active, but not spreading yet | Happening right now and spreading, or the attacker is in control |

### The priority matrix

| Impact ↓ / Urgency → | **Low urgency** | **Medium urgency** | **High urgency** |
|---|---|---|---|
| **High impact** | 🟡 P3 | 🟠 P2 | 🔴 **P1** |
| **Medium impact** | 🔵 P4 | 🟡 P3 | 🟠 P2 |
| **Low impact** | 🔵 P4 | 🔵 P4 | 🟡 P3 |

---

## The four levels

| Priority | Meaning | Typical examples | What the SOC does |
|---|---|---|---|
| 🔴 **P1** | **Critical**: "the whole office is burning down" | Ransomware spreading across the network · domain admin account taken over · data being stolen right now | Escalate straight to Level 2/3, **phone the customer**, start incident response immediately |
| 🟠 **P2** | **High** | One admin or executive account compromised · malware confirmed on a server · a user entered their password on a phishing page | Escalate to a senior analyst, analyst note **plus a phone call** to the customer |
| 🟡 **P3** | **Medium** | A user clicked a phishing link but nothing else is known yet · malware blocked on one laptop · repeated failed logins on one account | Full triage and an analyst note to the customer; follow up |
| 🔵 **P4** | **Informational / low** | Phishing email caught by the spam filter, nobody clicked · policy violation (e.g. unapproved software) · misconfiguration | Analyst note so the customer is aware; often closed after advice |

**Example response targets** (real targets are agreed in each customer's contract, called an SLA):

| Priority | Acknowledge within | Customer updated within |
|---|---|---|
| P1 | 15 minutes | 30 minutes, plus a phone call |
| P2 | 30 minutes | 1 hour, plus a phone call |
| P3 | 4 hours | Same working day |
| P4 | Next working day | Next working day |

---

## How to set priority: step by step

1. **Acknowledge** the alert: set it to *In Progress* in the SIEM and put your name on the ticket, so nobody else duplicates the work.
2. **Triage**: is it a real threat, or benign / a false positive? Check the alert's details, pivot on the user and device, run reputation checks (AbuseIPDB, VirusTotal, urlscan) and look at past incidents.
3. **Rate the impact**: who and what is affected, and how sensitive is it?
4. **Rate the urgency**: is it blocked, active or spreading?
5. **Read the priority off the matrix**, then sanity-check it: *would the customer want a phone call for this right now?* If yes, it's probably P1 or P2.
6. **Record why** in the analyst note, so the customer and the next analyst understand the decision.

---

## Raise or lower it when the facts change

Priority isn't fixed. Re-rate it as you learn more:

| Situation | Change |
|---|---|
| Phishing caught in Junk (**P4**) → you find a user **clicked** the link | ⬆️ **P3** |
| User clicked (**P3**) → they **entered their password** on the fake page | ⬆️ **P2** |
| One account compromised (**P2**) → attacker is now on **many machines** | ⬆️ **P1** |
| Malware alert (**P3**) → turns out to be a **known false positive** (e.g. an approved admin tool) | ⬇️ Close as benign, and tune the rule |

---

## Worked example: my phishing email

From [2.1 Phishing Email Analysis](../2.1-Project-Phishing-Email-Analysis/):

| | Rating | Why |
|---|---|---|
| **Impact** | Low | One mailbox; no attachment; no sign anyone clicked or entered details |
| **Urgency** | Low | Microsoft's filter scored it SCL 8 and delivered it to **Junk**; the attack was stopped at the Delivery stage |
| **Priority** | 🔵 **P4 – Informational** | Worth telling the customer (block the domain, check for other recipients), but no active threat |

If a proxy log later showed someone had visited `woondsplay[.]com`, it would go **up to P3**, and to **P2** if they had entered details.

---

## Key takeaways

- **Priority = Impact + Urgency.** Ask *how bad* and *how fast*.
- **P1 critical · P2 high · P3 medium · P4 informational.**
- Priority is **re-rated** as new facts come in, and the reason is always written down.
