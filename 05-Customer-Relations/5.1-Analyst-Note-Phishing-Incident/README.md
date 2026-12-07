# 5.1 Analyst Note – Phishing Incident (Customer-Facing)

**The findings from my [phishing email analysis](../../02-Incident-Triage/2.1-Project-Phishing-Email-Analysis/) rewritten as the note a SOC analyst sends to a customer through the ticketing system.**

| | |
|---|---|
| **Type** | 🟥 Template / example analyst note |
| **Written** | 7 December 2026 |
| **Based on** | Empirical Training, Cyber Foundations 4.3 (analyst note structure) |
| **Priority set with** | [2.2 Incident Priority Guide (P1–P4)](../../02-Incident-Triage/2.2-Guide-Incident-Priority-P1-P4/) |

> **Scenario:** the email is a real sample from the public [phishing_pot](https://github.com/rf-peixoto/phishing_pot) collection. The customer, ticket number and SOC team below are **simulated** so the note can be written the way it would be in a real managed SOC. The recipient address in the public sample is anonymised.

---

## Why an analyst note matters

The analyst note is **what the customer actually sees**. A great investigation is wasted if the customer can't understand it. A good note is:

- **Structured**: the same headings every time, so the customer knows where to look
- **Plain English**: readable by a manager, not only by an IT person
- **Evidence-based**: every claim backed by something found in the investigation
- **Actionable**: it tells the customer exactly what to do next

---

## The note

---

**Ticket:** SOC-2026-0413 &nbsp;·&nbsp; **Customer:** Example Ltd (simulated) &nbsp;·&nbsp; **Status:** Escalated to customer – awaiting confirmation
**Priority:** 🔵 **P4 – Informational** &nbsp;·&nbsp; **Category:** Phishing (credential / fraud lure) &nbsp;·&nbsp; **Analyst:** SOC Analyst (Tier 1)

### 1. Summary
A phishing email pretending to be a casino promotion ("Wildsino casino rewards") was received by one of your mailboxes. It tries to get the reader to click links to `woondsplay[.]com`, a website flagged as **phishing / malicious by 9 security vendors**. Your Microsoft 365 spam filter **caught it and delivered it to the Junk folder**, and we have found **no evidence that anyone clicked**. No immediate threat, but we recommend the actions below.

### 2. Time and date
| | |
|---|---|
| **Email received** | Monday 13 April 2026, 18:56 UTC (13:56 UTC-5) |
| **Detected** | On delivery, by Microsoft 365 anti-spam (SCL 8, delivered to Junk) |

### 3. Source information
| | |
|---|---|
| **Sender (claimed)** | "Wildsino casino rewards" `<winter.scott@miketaison[.]onmicrosoft[.]com>` |
| **Sending server** | `209.85.210.52` (`mail-ot1-f52.google.com`), owned by **Google**, abused to send |
| **Sending platform** | Klaviyo bulk email platform (abused) |
| **Malicious website** | `woondsplay[.]com` (IP `97.107.140.250`) |

### 4. Target information
| | |
|---|---|
| **Recipient** | 1 mailbox (address anonymised) |
| **Delivered to** | Junk folder |
| **Attachments** | None |
| **User interaction** | None found: no click, no reply |

### 5. Additional details
- **Subject:** `Incredible +$300 Welcome Bonus Offer!`
- **Authentication:** **failed every check**: SPF fail (Google's server is not allowed to send for this Microsoft domain), DKIM fail, no DMARC record, Microsoft composite authentication fail.
- **Reputation:** `woondsplay[.]com` is flagged by **9/93** vendors on VirusTotal, including Fortinet and Webroot.
- **Tracking:** the email contains a hidden **1×1 tracking pixel**, so simply opening it with images switched on would tell the sender the address is live.
- **MITRE ATT&CK:** T1566.002 Spearphishing Link (full mapping in the [ATT&CK report](../../02-Incident-Triage/2.1-Project-Phishing-Email-Analysis/MITRE-ATTACK-Mapping.md)).

### 6. Incident description
The sender impersonated a casino brand and used a free Microsoft 365 trial address, sent through Gmail and the Klaviyo marketing platform, to look legitimate. The email offered a "guaranteed" bonus of $300 (the body says $750 + 200 free spins) to tempt the reader into clicking "Discover your luck". All six links lead to `woondsplay[.]com`, a site known for phishing, where the reader would likely be asked to sign up and pay or hand over personal details.

Microsoft's filter recognised it as **high-confidence spam (SCL 8)** and placed it in Junk. We found no sign of a click or reply, so the attack appears to have been **stopped before it could do any harm**.

### 7. Priority and reasoning
| | Rating | Reason |
|---|---|---|
| **Impact** | Low | One mailbox, no attachment, no user interaction |
| **Urgency** | Low | Already contained in Junk by the spam filter |
| **Priority** | 🔵 **P4 – Informational** | No active threat; raised so you can block the sender and check for other recipients |

*This would be raised to **P3** if any user is found to have visited the website, and **P2** if anyone entered a password or card details.*

### 8. Recommended actions (for you, the customer)
1. **Block** the sender domain `miketaison[.]onmicrosoft[.]com` and the website `woondsplay[.]com` on your email gateway and web filter.
2. **Search and remove**: check whether any other mailboxes received the subject `Incredible +$300 Welcome Bonus Offer!` and delete them.
3. **Confirm with the recipient** that they did not open the email or click any links. If they did, reply to this ticket straight away and we will raise the priority.
4. **Turn off automatic image loading** in Outlook, so tracking pixels can't confirm live addresses.
5. **Share as a training example**: "guaranteed" prizes from unknown senders are a classic phishing sign.

### 9. Actions taken by the SOC
- Analysed the email header and body, checked sender authentication, WHOIS and SPF, and checked the link reputation on VirusTotal.
- Mapped the attack to MITRE ATT&CK.
- Recorded the indicators below for blocking and future detection.
- Abuse reports prepared for Klaviyo (`abuse@klaviyo.com`) and Google (`network-abuse@google.com`).

### 10. Indicators of compromise (IOCs)
| Type | Value |
|---|---|
| Sender address | `winter.scott@miketaison[.]onmicrosoft[.]com` |
| Sending domain | `miketaison[.]onmicrosoft[.]com` |
| DKIM domain | `send.workwithshadow[.]com` |
| Malicious domain | `woondsplay[.]com` |
| Malicious URLs | `woondsplay[.]com/rd/index.php`, `woondsplay[.]com/track/index.php` |
| Website IP | `97.107.140.250` |
| Sending IP | `209.85.210.52` (Google, abused) |

**Next update:** on your confirmation of actions 2 and 3, or straight away if a click is found.

---

## What I learned writing this

- **The investigation and the note are different jobs.** The [2.1 write-up](../../02-Incident-Triage/2.1-Project-Phishing-Email-Analysis/) is for analysts; this note is for the customer, so the jargon is cut down and the actions come first.
- **Lead with the answer.** The summary tells the customer in four sentences: what happened, whether they're at risk, and that there's something to do.
- **Always explain the priority.** Writing down *why* it's P4 (and what would make it P3 or P2) means the customer knows when to come back to us.
- **Defang everything.** Every malicious address uses `[.]` so nobody clicks it from the ticket by accident.
