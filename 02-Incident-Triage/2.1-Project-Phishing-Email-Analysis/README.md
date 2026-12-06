# 2.1 Project – Phishing Email Analysis

**Week 1 project (Empirical Training SOC+): analysing a real phishing email the way a SOC analyst would.**

| | |
|---|---|
| **Analysed** | 5 December 2026 |
| **Email sample** | `sample-10008` from the public [phishing_pot](https://github.com/rf-peixoto/phishing_pot) collection |
| **Environment** | Ubuntu 26.04 virtual machine in VirtualBox (sandbox, see [6.1 Home Lab](../../06-Networking-Fundamentals/6.1-Project-Home-Lab-VirtualBox/)) |
| **Tools** | See [Tools used](#7-tools-used) |
| **Verdict** | 🔴 **Phishing (high confidence)**: fake casino promotion that leads to a known malicious website |
| **MITRE ATT&CK** | 10 techniques across 5 tactics, see the [ATT&CK mapping](MITRE-ATTACK-Mapping.md) |

> **Safety note:** the email was only ever viewed as plain text inside the VM. No links were clicked and nothing was downloaded.
> Malicious addresses in this report are "defanged" (e.g. `woondsplay[.]com`) so they can't be clicked by accident.

## Key findings

- **Failed every authentication check.** SPF fail, DKIM fail, no DMARC record, Microsoft composite auth fail and Sender ID fail.
- **The sender isn't who it claims to be.** The email claims a Microsoft address, but WHOIS shows the sending IP (`209.85.210.52`) belongs to **Google**, and an SPF lookup confirms that IP is **not authorised** (only 11 Microsoft ranges are).
- **The link is known to be malicious.** All 6 links go to `woondsplay[.]com`, flagged by **9 of 93** security vendors on VirusTotal (phishing / malicious).
- **Microsoft's own filter agreed.** It scored the email **SCL 8** (high-confidence spam) and delivered it to **Junk**.
- **20+ red flags** across body and header, including a **1×1 tracking pixel** that reports when the email is opened, hidden filter-evasion text, and a bulk marketing platform (Klaviyo) abused to send it.

---

## Method

A phishing email has two parts, and I analysed each in turn:

- **Body**: what the reader sees (text, images, links). I checked it against a 14-point red-flag checklist.
- **Header**: the hidden technical details (sender, route, authentication). I checked, in order: From and Reply-To → Received (the **true source**, since From/Reply-To can be faked) → IP and domain reputation → links and attachments → DKIM → SPF → DMARC → Message-ID → subject encoding → MIME-Version.

The goal of a phishing email is to look as legitimate as possible, so the reader clicks a link, enters credentials, or opens a malicious file.

---

## 1. Email overview

| Field | Value |
|---|---|
| **Display name** | Wildsino casino rewards |
| **From address** | `winter.scott@miketaison[.]onmicrosoft[.]com` |
| **Reply goes to (Return-Path)** | `winter.scott@miketaison[.]onmicrosoft[.]com` |
| **Subject** | Incredible +$300 Welcome Bonus Offer! |
| **Date sent** | Mon, 13 Apr 2026, 13:56 (UTC-5) |
| **Goal of the email** | Get the reader to click "Discover your luck" / "Sign up & play" and land on `woondsplay[.]com` |

![From and Subject lines](screenshots/02-from-and-subject-lines.png)

---

## 2. Body analysis: red flag checklist

| Red flag | Found? | What I found |
|---|---|---|
| Unfamiliar sender / misspelt domain | 🚩 Yes | A "casino" emailing from a personal-looking address at `miketaison.onmicrosoft.com` |
| Urgent or alarming language | ➖ Mild | No threats, but pushy hype ("Does it get better than that?") |
| Suspicious links | 🚩 Yes | Every link goes to `woondsplay[.]com`, not Wildsino. Links carry tracking codes (`bq=`, `tu=`, `mx=`) |
| Generic greeting | 🚩 Yes | No name used, straight into the offer |
| Spelling and grammar mistakes | ➖ No | Text is well written, which shows phishing doesn't always look sloppy |
| Request for personal / financial info | ➖ Not directly | The "Sign up & play" button leads to a sign-up page, where details and payment would be asked for |
| Display name ≠ email address | 🚩 Yes | "Wildsino casino rewards" vs `winter.scott@miketaison...` |
| Inconsistent or suspicious URLs | 🚩 Yes | Brand is Wildsino, the domain is woondsplay. One link uses plain `http://` (not encrypted) |
| Unexpected request for payment | ➖ No | Not directly, but it's a gambling sign-up, so a deposit is the end goal |
| Too good to be true | 🚩 Yes | "**Guaranteed**", "whopping 100% bonus", "staggering $750 + 200 spins" |
| Odd attachments | ➖ None | No attachments |
| Lack of company branding | 🚩 Yes | Images hosted on free sites (`i.gyazo.com`, `i.imgur.com`), not a company website |
| Unusual sender domain | 🚩 Yes | `onmicrosoft.com` is the free domain given to any Microsoft 365 trial, so it's cheap and disposable |
| No signature / contact details | 🚩 Yes | No real company address or contact details |

**Extra findings in the body:**

- **The offer contradicts itself.** The subject says **$300**, but the body says **$750 + 200 free spins**.
- **Hidden content.** Several blocks use `display:none` (invisible), including a very large block of encoded text. This padding is a common trick to **confuse spam filters**.
- **Copied legal text.** A responsible-gambling disclaimer is included to make the email look like it comes from a real, regulated casino.

![The "Discover your luck" button links to woondsplay](screenshots/03-body-discover-your-luck-link.png)

![Hidden text and images hosted on Gyazo](screenshots/04-body-hidden-text-and-gyazo-images.png)

---

## 3. Header analysis

### Authentication: SPF, DKIM and DMARC all fail

| Check | Result | What it means |
|---|---|---|
| **SPF** | ❌ **Fail** | The domain's SPF record (`v=spf1 include:spf.protection.outlook.com -all`) only allows **Microsoft Outlook** servers to send its mail. This email came from a **Google** server (`209.85.210.52`, `mail-ot1-f52.google.com`), so it isn't authorised. |
| **DKIM** | ❌ **Fail** | The digital signature belongs to a **different domain** (`send.workwithshadow[.]com`) and did not verify. MXToolbox: *"There must be at least one aligned DKIM-Signature."* |
| **DMARC** | ❌ **None** | No DMARC record exists for `onmicrosoft.com`, so there's no policy to reject fakes. |
| **Microsoft composite auth** | ❌ **Fail** | `compauth=fail reason=001` and `AuthAs: Anonymous`: Microsoft recorded the sender as unverified. |

![Authentication results in the raw header](screenshots/01-raw-header-authentication-results.png)

![MXToolbox delivery information](screenshots/05-mxtoolbox-delivery-information.png)

![MXToolbox DMARC result](screenshots/07-mxtoolbox-dmarc.png)

![MXToolbox SPF and DKIM details](screenshots/08-mxtoolbox-spf-and-dkim.png)

### The route the email took (Received headers)

| Hop | From → To | Note |
|---|---|---|
| 1 | `unknown` (10.6.254.211) | A private, internal address, so the **true origin is hidden** |
| 2–3 | → `gmailapi.google.com` | Sent through Google's Gmail API |
| 4–5 | `mail-ot1-f52.google.com` (209.85.210.52) → Microsoft | ❌ Flagged on a **blacklist** by MXToolbox |
| 6–8 | Microsoft Outlook servers → inbox | Final hop also flagged |

A "casino" email for a **Microsoft** address that was really sent via **Google**, from a hidden starting point. Legitimate companies send from their own mail servers.

![Relay hops](screenshots/06-mxtoolbox-relay-hops.png)

### Other header clues

- **Sent using a bulk email platform:** headers such as `X-Kmail-...`, `CFBL-Address: fbl@kmta.shared.klaviyomail.com` and `X-Report-Abuse: abuse@klaviyo.com` show the **Klaviyo** marketing platform was abused to mass-send this email.
- **Message-ID mismatch:** the Message-ID ends in `@mail.gmail.com`, while the sender claims to be a Microsoft (`onmicrosoft.com`) address.
- **Replies go to the scammer:** the Return-Path is the same throwaway address.

### Sending IP reputation (WHOIS)

| Field | Value |
|---|---|
| **IP** | `209.85.210.52` |
| **Owner** | **Google LLC** (NetName `GOOGLE`, range `209.85.128.0/17`) |
| **Location** | Mountain View, California, US |

**Finding:** the email claims to come from a **Microsoft** (`onmicrosoft.com`) address, but the server that delivered it belongs to **Google**. Google's mail servers are legitimate, but they are **not** authorised to send for this Microsoft domain (see the SPF check below), which shows the sender was abusing Gmail's infrastructure.

![WHOIS of the sending IP](screenshots/12-whois-sending-ip.png)

### SPF check of the sending IP

Tested with spf-record.com: *is `209.85.210.52` allowed to send email for `miketaison.onmicrosoft.com`?*

| Check | Result |
|---|---|
| **Overall** | ❌ **SPF check failed**: "The checked IP address 209.85.210.52 is **not authorized**" |
| **SPF record** | `v=spf1 include:spf.protection.outlook.com -all` (valid, 0 syntax errors) |
| **Authorised senders** | **11 Microsoft IP ranges only** (e.g. `40.92.0.0/15`, `40.107.0.0/16`, `52.100.0.0/15`, `104.47.0.0/17` and Microsoft IPv6 ranges). No Google addresses |
| **Policy** | `-all` = **hard fail**: emails from any other server should be **rejected** |
| **Nameservers** | `ns1–ns4.bdm.microsoftonline.com`: a genuine Microsoft-hosted (trial) tenant |

**Finding:** the domain only allows **Microsoft** servers to send its mail, but this email came from a **Google** server, so it **fails SPF**. Combined with the WHOIS result, this confirms the email didn't come from where it claims.

![SPF check failed](screenshots/13-spf-check-failed.png)

![IP not legitimised by the SPF record](screenshots/14-spf-ip-not-legitimised.png)

![Only Microsoft IP ranges are authorised](screenshots/15-spf-authorised-microsoft-ranges.png)

### Message-ID, subject encoding and MIME-Version

| Field | Value | Finding |
|---|---|---|
| **Message-ID** | `<CACC9tQK3n…@mail.gmail.com>` | 🚩 Generated by **Gmail**, not by the Microsoft domain the email claims to be from |
| **Subject** | `Incredible +$300 Welcome Bonus Offer!` | No odd characters or encoding tricks, but "too good to be true" wording |
| **MIME-Version** | `1.0` | ✅ Normal. Nothing unusual about the email's format |

![MIME-Version 1.0](screenshots/16-mime-version.png)

### Microsoft's own verdict (anti-spam headers)

The receiving Microsoft (Outlook) servers added their own analysis to the header:

| Header | Value | What it means |
|---|---|---|
| `X-MS-Exchange-Organization-SCL` | **8** | **Spam Confidence Level** runs from -1 to 9. **5–6 = spam, 7–9 = high-confidence spam.** Microsoft scored this **8** |
| `X-Microsoft-Antispam-Mailbox-Delivery` | `dest:J` · `OFR:SpamFilterAuthJ` | The email was delivered to the **Junk** folder because of the spam filter and failed authentication |
| `X-SID-Result` | **FAIL** | Sender ID check failed |
| `X-MS-Exchange-Organization-AuthAs` | Anonymous | Sender not authenticated |
| `X-Sender-IP` | `209.85.210.52` | Confirms the Google sending IP |

**Finding:** Microsoft's own filters independently judged this as **high-confidence spam** and sent it to Junk. That backs up my analysis.

> **Note:** the long block of `=?utf-8?B?...?=` lines in the header belongs to `X-Microsoft-Antispam-Message-Info`. This is **Microsoft's own encoded data**, which is normal, not something the attacker added.

![Microsoft spam verdict: SCL 8, Sender ID fail, delivered to Junk](screenshots/17-microsoft-spam-verdict-scl8-junk.png)

![Klaviyo headers and From/Subject](screenshots/09-mxtoolbox-klaviyo-and-from-headers.png)

### Tracking pixel

At the very end of the email is an **invisible 1×1-pixel image**:

```
<img src="http://woondsplay[.]com/track/index.php?..." width="1" height="1">
```

Just **opening** the email (with images on) loads this image from the scammer's server, telling them **the address is real and active** and **when** it was read, with no click needed.

![Tracking pixel at the end of the email](screenshots/10-tracking-pixel.png)

---

## 4. Link analysis: VirusTotal

All links point to **`woondsplay[.]com`** (IP `97.107.140.250`).

| Result | Detail |
|---|---|
| **Detections** | 🔴 **9 / 93** security vendors |
| **Phishing** | alphaMountain.ai, Fortinet |
| **Malicious** | Bkav, CRDF, Lionic, Rising, Seclookup, SOCRadar, Webroot |
| **Suspicious** | ESET |
| **Community score** | -1, with 30+ community comments |

Even a minority of detections from established vendors such as Fortinet and Webroot is enough to treat the domain as malicious. The remaining vendors are "undetected", which is **not** the same as safe.

![VirusTotal results for woondsplay](screenshots/11-virustotal-woondsplay.png)

---

## 5. Indicators of compromise (IOCs)

| Type | Indicator |
|---|---|
| Sender address | `winter.scott@miketaison[.]onmicrosoft[.]com` |
| Sending domain | `miketaison[.]onmicrosoft[.]com` |
| DKIM signing domain | `send.workwithshadow[.]com` |
| Malicious domain | `woondsplay[.]com` |
| Malicious URL paths | `woondsplay[.]com/rd/index.php`, `woondsplay[.]com/track/index.php` |
| Website IP | `97.107.140.250` |
| Sending server IP | `209.85.210.52` (Google, abused) |
| Subject line | `Incredible +$300 Welcome Bonus Offer!` |

---

## 6. Conclusion

**Verdict: Phishing, high confidence.**

This email pretends to be a casino promotion ("Wildsino") to lure people onto `woondsplay[.]com`, a site flagged as **phishing / malicious by 9 security vendors**. The main evidence:

1. **Fake identity:** the display name doesn't match the sender address, which is a free, disposable `onmicrosoft.com` domain.
2. **Failed every authentication check:** SPF fail (the Google sending IP isn't authorised for the Microsoft domain), DKIM fail, no DMARC, Microsoft composite auth and Sender ID fail. Microsoft scored it **SCL 8** (high-confidence spam) and delivered it to **Junk**.
3. **Hidden and abused infrastructure:** an unknown origin, sent through the Gmail API and the Klaviyo bulk email platform, with blacklisted hops.
4. **Deceptive content:** a too-good-to-be-true offer that contradicts itself ($300 vs $750), hidden filter-evasion text, borrowed images and copied legal text.
5. **Tracking:** a 1×1 tracking pixel reports back as soon as the email is opened.

### What a SOC analyst would do next

- **Block** the sender address/domain and `woondsplay[.]com` at the email gateway and web proxy.
- **Search** mail logs for other users who received the same subject or sender, and **remove** those emails from inboxes.
- **Check** proxy/DNS logs for anyone who already visited `woondsplay[.]com`. If so, treat it as a possible compromise (reset credentials, check the device).
- **Report** the abuse to Klaviyo (`abuse@klaviyo.com`, from the email's own `X-Report-Abuse` header) and to Google, owner of the sending IP (`network-abuse@google.com`, from the WHOIS record).
- **Raise awareness:** share the example with users as a training reminder about "too good to be true" offers.

### MITRE ATT&CK mapping

Every finding above is mapped to MITRE ATT&CK in a separate page, with a Navigator heatmap and kill chain view: **[MITRE ATT&CK mapping →](MITRE-ATTACK-Mapping.md)**. Main techniques: **T1566.002 Spearphishing Link**, **T1204.001 Malicious Link**, **T1684.001 Impersonation** and **T1585.002 Email Accounts**. The kill chain was broken at **Delivery**.

---

## Limitations

- **One sample.** This is a single email from a public collection, not a live alert inside a company. In a real SOC I'd also search mail and proxy logs for other recipients and clicks.
- **The website itself wasn't visited.** For safety, `woondsplay[.]com` was judged by reputation (VirusTotal) only, not by opening it in a sandbox, so what the landing page actually does (credential capture, malware, a fake casino) is unconfirmed.
- **Reputation changes over time.** The VirusTotal result (9/93) is from a scan dated 23 November 2026. Detection counts often rise as more vendors see a site.
- **Missing DMARC alone isn't proof.** Many legitimate domains still lack DMARC, so it's one piece of evidence, not a verdict on its own.

---

## 7. Tools used

| Tool | Used for |
|---|---|
| [VirtualBox](https://www.virtualbox.org/) + [Ubuntu](https://ubuntu.com/) | Safe sandbox to view the email |
| [phishing_pot](https://github.com/rf-peixoto/phishing_pot) | Source of the real phishing email sample |
| [MXToolbox Email Header Analyzer](https://mxtoolbox.com/EmailHeaders.aspx) | Breaking down the header: SPF, DKIM, DMARC, relay hops, blacklists |
| [SPF Record Checker](https://www.spf-record.com/spf-lookup) | Testing whether the sending IP is authorised for the domain |
| [who.is](https://who.is/) | WHOIS lookup of the sending IP |
| [VirusTotal](https://www.virustotal.com/gui/home/url) | Scanning the link domain against 90+ security vendors |
