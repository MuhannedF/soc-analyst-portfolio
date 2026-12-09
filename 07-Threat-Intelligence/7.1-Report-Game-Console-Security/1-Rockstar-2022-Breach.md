# Part 1 – The 2022 Rockstar Games Breach (GTA VI Leak)

**A real incident, analysed the way a SOC analyst would: what happened, how, the timeline, the ATT&CK mapping, and what defenders could have caught.**

[← Back to the report overview](README.md)

---

## Summary

| | |
|---|---|
| **Victim** | Rockstar Games (owned by Take-Two Interactive) |
| **Attacker** | Arion Kurtaj, a member of the **Lapsus$** extortion group, aged 17 at the time |
| **When** | Mid-September 2022 |
| **What was taken** | About **90 videos** of the unreleased *Grand Theft Auto VI*, plus other confidential material |
| **How it became public** | Posted on the GTAForums fan site under the name **"teapotuberhacker"** on 18 September 2022 |
| **Motive** | Extortion: he threatened to release the game's **source code** unless Rockstar contacted him |
| **Cost** | Rockstar told the court the attack cost about **$5 million** to recover from, plus thousands of staff hours |
| **Outcome** | Sentenced on 23 November 2026 to **seven years**, and released on licence the same day because of time already served |

---

## What happened, step by step

1. **He was already under investigation.** Kurtaj had been arrested earlier for other Lapsus$ attacks (including BT/EE) and was on bail. Police had moved him to a **Travelodge hotel** for his own protection, and his bail conditions banned him from the internet.
2. **He hacked from a hotel room with basic kit.** According to the Crown Prosecution Service, he broke back into company networks using a **mobile phone**, the **hotel TV's Wi-Fi** and an **Amazon Fire Stick**.
3. **He hit Uber first.** On 15 September 2022 the same attacker breached **Uber**. Uber said a contractor's password was likely bought on the dark web, and the attacker then spammed the contractor with MFA login requests until one was approved (an **MFA fatigue** attack). Prosecutors said that attack cost Uber more than $2.8 million.
4. **He got into Rockstar's internal systems.** He reached Rockstar's internal **Slack** (the company chat app) and posted a message there as "the attacker", demanding contact within 24 hours. The exact way he first got in has not been fully published; reporting at the time described a **compromised login**, which matches how Lapsus$ usually works.
5. **He took the footage and leaked it.** About 90 clips of GTA VI in development were posted publicly on 18 September 2022.
6. **Rockstar confirmed it** on 19 September 2022 as a "network intrusion", and Take-Two sent takedown notices to sites and YouTube channels sharing the clips.
7. **Arrest.** On 22 September 2022, City of London Police arrested a 17-year-old in Oxfordshire on suspicion of hacking. At the time police didn't publicly link the arrest to Rockstar; the later court case confirmed it was Kurtaj.

<p align="center">
  <img src="screenshots/07-helpnetsecurity-sentencing.jpg" alt="Help Net Security article: GTA 6 hacker sentenced to seven years and released the same day" width="70%">
  <br><em>Court reporting from November 2026 confirming how the Rockstar attack was carried out (Help Net Security).</em>
</p>

> **Why this matters to a SOC:** there was no clever malware here. A teenager with a phone and a TV stick got in by **logging in as someone else**. Most big breaches start with identity, not code.

---

## Timeline

| Date | Event |
|---|---|
| Nov 2021 | BT/EE systems accessed; linked to a rise in unauthorised SIM swaps |
| 2022 | Lapsus$ breaches several large tech firms; Kurtaj arrested and bailed |
| 15 Sep 2022 | **Uber** breached (contractor password + MFA fatigue) |
| ~16–18 Sep 2022 | **Rockstar** internal Slack accessed; footage taken |
| 18 Sep 2022 | ~90 GTA VI clips posted on GTAForums as "teapotuberhacker" |
| 19 Sep 2022 | Rockstar publicly confirms a network intrusion |
| 22 Sep 2022 | Kurtaj arrested by City of London Police |
| Aug 2023 | Found unfit to stand trial; a jury decides he carried out the hacks |
| Dec 2023 | Given an **indefinite hospital order** |
| Jan 2026 | The hospital order is lifted and the charges go back to trial |
| 16 Nov 2026 | Pleads guilty to six charges (fraud and Computer Misuse Act offences) |
| 19 Nov 2026 | GTA VI launches |
| 23 Nov 2026 | Sentenced to seven years; released on licence the same day |

---

## Cyber kill chain

```mermaid
flowchart LR
    A["1 Recon<br/>Find staff and contractors<br/>to target"] --> B["2 Weaponise<br/>Buy stolen passwords<br/>(dark web)"]
    B --> C["3 Deliver<br/>Log in remotely<br/>as a real user"]
    C --> D["4 Exploit<br/>Beat MFA<br/>(fatigue / social engineering)"]
    D --> E["5 Install<br/>No malware needed:<br/>uses normal tools"]
    E --> F["6 Command & control<br/>Phone + Fire Stick<br/>over hotel Wi-Fi"]
    F --> G["7 Actions on objectives<br/>Steal footage, post in Slack,<br/>leak and extort"]
    style C fill:#f8d7da
    style D fill:#f8d7da
    style G fill:#f8d7da
```

Steps 2–4 for Rockstar are based on the confirmed Uber breach days earlier and on how Lapsus$ is documented to operate; the exact Rockstar entry point hasn't been published.

---

## MITRE ATT&CK mapping

✅ = confirmed by the company, court or prosecutors · 🟨 = reported or likely (Lapsus$'s known methods)

| Tactic | Technique | ID | Evidence |
|---|---|---|---|
| Reconnaissance | **Gather Victim Identity Information: Credentials** (incl. buying stolen passwords) | T1589.001 | 🟨 Uber: contractor password likely bought on the dark web |
| Initial Access | **Valid Accounts** | T1078 | 🟨 Reported as a compromised login |
| Credential Access | **Multi-Factor Authentication Request Generation** (MFA fatigue) | T1621 | ✅ for Uber; 🟨 for Rockstar |
| Collection | **Data from Information Repositories: Messaging Applications** (Slack) | T1213.005 | ✅ Footage taken from internal systems; attacker active in Slack |
| Impact | **Internal Defacement** (posting as "the attacker" in company Slack) | T1491.001 | ✅ Widely reported Slack message |
| Exfiltration / Impact | Data leaked publicly to pressure the victim | T1657 *(extortion)* | ✅ Threat to release source code |

---

## What could a SOC have caught?

| Signal | Tool that would see it | Why it's suspicious |
|---|---|---|
| A flood of MFA push requests to one user | Identity provider logs → **SIEM** | Nobody needs 20 login prompts in 10 minutes |
| Login from a **new device / new location** (a hotel IP) | Identity provider, **SIEM** rule | Doesn't match the user's normal pattern |
| One account suddenly downloading **lots of files or videos** | **DLP**, cloud app logs | Bulk download is classic data theft |
| A brand-new device registered for MFA | Identity provider audit log | Attackers often add their own device to keep access |
| A message like "I am the attacker" in Slack | Staff reports → **ITSM ticket** | Human reports are a detection source too |

**If this came into my SOC:** an active intruder inside the company chat, with confidential data leaving, is a 🔴 **P1** (high impact, high urgency) on my [P1–P4 guide](../../02-Incident-Triage/2.2-Guide-Incident-Priority-P1-P4/). I would follow my [Incident Response SOP](../../03-Incident-Response/3.1-SOP-Incident-Response/): disable the compromised account and end its sessions (**containment**), reset credentials and remove any MFA devices the attacker added (**eradication**), then monitor closely (**recovery**).

---

## Lessons for defenders

1. **Identity is the new perimeter.** A valid username, password and one tapped "Approve" defeated a world-famous company.
2. **Use phishing-resistant MFA.** Push notifications can be spammed. **Number matching** or **FIDO2 security keys** stop MFA fatigue. The US Cyber Safety Review Board's report on Lapsus$ made the same point.
3. **Contractors are part of your attack surface.** Uber's entry point was a contractor's personal device.
4. **Watch for bulk data access**, not just malware. DLP and SIEM rules on unusual downloads catch "quiet" thefts.
5. **Have a plan before it happens.** Rockstar had to respond publicly within a day while the leak spread worldwide.

---

## Sources

- Help Net Security, *GTA 6 hacker sentenced to seven years and released the same day* (24 Nov 2026), reporting City of London Police and the CPS: <https://www.helpnetsecurity.com/2026/11/24/gta-vi-hacker-sentenced-seven-years-released-on-licence/>
- The Record, *Rockstar confirms cyberattack, leak of confidential data including GTA 6 footage* (Sep 2022): <https://therecord.media/rockstar-confirms-cyberattack-leak-of-confidential-data-including-gta-6-footage>
- Dark Reading, *Rockstar Games Confirms 'Grand Theft Auto 6' Breach* (Sep 2022): <https://www.darkreading.com/attacks-breaches/rockstar-games-confirms-grand-theft-auto-6-breach>
- Uber, *Security update* (Sep 2022): <https://www.uber.com/newsroom/security-update/>
- Dark Reading, *Uber: Lapsus$ Targeted External Contractor With MFA Bombing Attack*: <https://www.darkreading.com/cyberattacks-data-breaches/uber-breach-external-contractor-mfa-bombing-attack>
- TechCrunch, *London police arrest teenager suspected of Uber, Rockstar hacks* (26 Sep 2022): <https://techcrunch.com/2022/09/26/london-police-arrest-uber-rockstar>
- PC Gamer, *Teenager found liable for GTA 6 hack did it in a Travelodge…* (Aug 2023): <https://www.pcgamer.com/teenager-found-liable-for-gta-6-hack-did-it-in-a-travelodge-where-police-put-him-after-he-was-arrested-for-another-hack>
- The Register, *Lapsus$ teens sentenced* (Dec 2023): <https://www.theregister.com/2023/12/21/lapsus_teens_sentenced/>
- US Cyber Safety Review Board, *Review of the Attacks Associated with Lapsus$ and Related Threat Groups* (Aug 2023): <https://www.cisa.gov/sites/default/files/2023-08/CSRB_Lapsus$_508c.pdf>
- MITRE ATT&CK: <https://attack.mitre.org/>
