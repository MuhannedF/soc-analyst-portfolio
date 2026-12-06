# 2.1 Add-on – Mapping the Phishing Email to MITRE ATT&CK

**Taking the findings from my [phishing email analysis](README.md) and mapping each one to the MITRE ATT&CK framework, the common language SOC teams use to describe attacker behaviour.**

| | |
|---|---|
| **Mapped** | 6 December 2026 |
| **Based on** | [2.1 Phishing Email Analysis](README.md) (`sample-10008`, fake "Wildsino" casino email) |
| **Framework** | [MITRE ATT&CK](https://attack.mitre.org/) Enterprise matrix |
| **Tool** | [ATT&CK Navigator](https://mitre-attack.github.io/attack-navigator/) to build the heatmap |
| **Result** | **10 techniques across 5 tactics** (6 confirmed by evidence, 4 likely) |

## Key findings

- **Most of the attacker's effort happened *before* the email was sent.** 4 of the 10 techniques are **Resource Development**: a throwaway Microsoft 365 trial account, a rented bulk-mail platform (Klaviyo), free image hosting and the `woondsplay[.]com` landing page.
- **The attack itself is classic phishing:** **T1566.002 Spearphishing Link**, which relies on the victim clicking (**T1204.001 User Execution: Malicious Link**).
- **The email tried hard to look legitimate and dodge filters:** a fake brand name (**T1684.001 Impersonation**) and hidden padding text to confuse spam filters (**T1027 Obfuscated Files or Information**).
- **The tracking pixel is reconnaissance:** it tells the attacker which email addresses are real and active (**T1589.002 Email Addresses**).
- **The attack was stopped early in the kill chain.** Microsoft sent it to Junk (SCL 8) and nothing was clicked, so it never got past the **Delivery** stage.

---

## Why map to MITRE ATT&CK?

MITRE ATT&CK is a free library of real attacker behaviour.

- A **tactic** is the attacker's goal: the **WHY** (for example, *Initial Access* = get in for the first time).
- A **technique** is the method: the **HOW** (for example, *T1566.002 Spearphishing Link* = send an email with a malicious link).

Mapping an alert to ATT&CK lets a SOC analyst:

1. **Describe the attack in a shared language** that any other analyst, team or tool understands.
2. **See where the attacker is** and what they're likely to try next.
3. **Find detection gaps**: which techniques we can catch, and which we can't.

---

## The mapping

**Confidence:**
- ✅ **Confirmed** means it's directly backed by evidence in my analysis.
- 🟨 **Likely** means it's a reasonable inference that I couldn't prove from the email alone.

> **Note:** in the current version of ATT&CK, the old **Defense Evasion** tactic is split into **Stealth** (TA0005: hiding and blending in) and **Defense Impairment** (TA0112: breaking defences). Everything in this email is about *hiding*, so it sits under **Stealth**. Impersonation also moved from T1656 to **T1684.001**.

| Tactic (WHY) | Technique (HOW) | Evidence from my analysis | Confidence |
|---|---|---|---|
| **Reconnaissance** | [T1589.002](https://attack.mitre.org/techniques/T1589/002/) Gather Victim Identity Information: Email Addresses | A **1×1 tracking pixel** (`woondsplay[.]com/track/index.php`) reports back when the email is opened, confirming the address is real and active | ✅ Confirmed |
| **Resource Development** | [T1585.002](https://attack.mitre.org/techniques/T1585/002/) Establish Accounts: Email Accounts | Sent from a **disposable Microsoft 365 trial** address (`winter.scott@miketaison[.]onmicrosoft[.]com`) and relayed through a **Gmail** account (Message-ID ends `@mail.gmail.com`) | ✅ Confirmed |
| **Resource Development** | [T1583.006](https://attack.mitre.org/techniques/T1583/006/) Acquire Infrastructure: Web Services | **Klaviyo** bulk email platform abused to mass-send (`X-Kmail-…`, `CFBL-Address`); images hosted on free services **Gyazo** and **Imgur** | ✅ Confirmed |
| **Resource Development** | [T1583.001](https://attack.mitre.org/techniques/T1583/001/) Acquire Infrastructure: Domains | The landing domain `woondsplay[.]com` doesn't match the "Wildsino" brand. DKIM was signed by another unrelated domain, `send.workwithshadow[.]com` | 🟨 Likely (I didn't check who registered them) |
| **Resource Development** | [T1608.005](https://attack.mitre.org/techniques/T1608/005/) Stage Capabilities: Link Target | All 6 links lead to `woondsplay[.]com/rd/index.php`, a page **flagged by 9/93 vendors** on VirusTotal as phishing/malicious | 🟨 Likely (page not visited, for safety) |
| **Initial Access** | [T1566.002](https://attack.mitre.org/techniques/T1566/002/) Phishing: Spearphishing Link | The whole email is built around one goal: clicking "Discover your luck" / "Sign up & play" | ✅ Confirmed |
| **Execution** | [T1204.001](https://attack.mitre.org/techniques/T1204/001/) User Execution: Malicious Link | The attack only works **if the user clicks**. Too-good-to-be-true bait ("Guaranteed", "$750 + 200 spins") pushes them to | 🟨 Likely (attempted; no click happened) |
| **Stealth** | [T1684.001](https://attack.mitre.org/techniques/T1684/001/) Social Engineering: Impersonation | Display name **"Wildsino casino rewards"** doesn't match the sender, plus a copied responsible-gambling disclaimer to look like a real, regulated casino | ✅ Confirmed |
| **Stealth** | [T1027](https://attack.mitre.org/techniques/T1027/) Obfuscated Files or Information | Large blocks of **hidden `display:none` text** padding the email to confuse spam filters | ✅ Confirmed (closest-fit technique) |
| **Stealth** | [T1036](https://attack.mitre.org/techniques/T1036/) Masquerading | Sent through **trusted, legitimate services** (Microsoft, Google, Klaviyo) so the email rides on their good reputation | 🟨 Likely |

![ATT&CK Navigator heatmap of the phishing email](screenshots/18-attack-navigator-heatmap.png)

*Green = confirmed by evidence, yellow = likely. The layer file is [attack-navigator-layer.json](attack-navigator-layer.json): open it in the [ATT&CK Navigator](https://mitre-attack.github.io/attack-navigator/) ("Open Existing Layer" → "Upload from local") to explore it.*

---

## Where it sits on the Cyber Kill Chain

The two frameworks work together: the **kill chain** shows *how far* the attack got, and **ATT&CK** shows *exactly what* the attacker did.

| Kill chain stage | What happened here | ATT&CK |
|---|---|---|
| 1. Reconnaissance | Collecting email addresses to target; tracking pixel to confirm them | T1589.002 |
| 2. Weaponization | Building the email, the fake brand and the landing page | T1585.002, T1583.001, T1583.006, T1608.005 |
| 3. **Delivery** ⛔ | Email sent via Gmail and Klaviyo → **landed in Junk (SCL 8)** | T1566.002, T1684.001, T1027, T1036 |
| 4. Exploitation | ~~User clicks the link~~ **Did not happen** | (T1204.001) |
| 5–7. Installation → Actions on objectives | ~~Credential theft / payment fraud / malware~~ **Did not happen** | Not observed |

⛔ **The chain was broken at Delivery.** The spam filter caught it and no one clicked, which is the best outcome for a blue team: stopped as early as possible.

---

## Not mapped (and why)

Being honest about what the evidence does **not** show matters as much as what it does:

- **Credential Access** (e.g. T1056.003 Web Portal Capture): the landing page *might* be a fake sign-up that steals details or card numbers, but I never visited it, so it's unconfirmed.
- **Command and Control, Exfiltration, Impact:** nothing was clicked or installed, so there's no evidence of any later stages.

---

## Detections and defences per technique

How a SOC could catch or block each technique next time:

| Technique | Detection / defence |
|---|---|
| T1566.002 Spearphishing Link | Email gateway URL scanning and rewriting; block `woondsplay[.]com` at the proxy/DNS |
| T1684.001 Impersonation / T1036 Masquerading | Enforce **SPF, DKIM and DMARC** (this email failed all three); flag display names that don't match the sender domain |
| T1585.002 Email Accounts | Treat mail from `*.onmicrosoft.com` trial tenants with extra suspicion; external-sender warning banners |
| T1027 Obfuscation | Spam filtering that scores hidden (`display:none`) content, which is how Microsoft reached **SCL 8** |
| T1589.002 Email Addresses (tracking pixel) | Block remote images by default in the mail client |
| T1204.001 Malicious Link | **User awareness training** ("too good to be true" offers); search proxy logs for anyone who clicked |
| T1608.005 Link Target | Threat intel / reputation lookups (VirusTotal flagged it 9/93) feeding the blocklist |

---

## What I learned

- **Phishing is mostly preparation.** Half the techniques happen before the email is even sent, which is why threat intel on new domains and abused services matters.
- **Tactic = WHY, technique = HOW.** Asking "what was the attacker trying to get?" made each choice much easier.
- **Some findings fit more than one place.** Hidden text could be read as Stealth *or* simply spam padding. I chose the closest fit and marked my confidence.
- **ATT&CK ≠ kill chain.** The kill chain showed the attack was **stopped at Delivery**; ATT&CK showed **exactly what** the attacker set up to get that far.
