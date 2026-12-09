# Part 3 – Security Review of ps5upload (Static Analysis)

**A security review of the open-source tool used to send the GTA VI mod menu to the console, done by reading its documentation and source code, without running it.**

[← Back to the report overview](README.md)

---

## Method

| | |
|---|---|
| **Target** | [phantomptr/ps5upload](https://github.com/phantomptr/ps5upload), GPL-3.0, ~1,700 GitHub stars |
| **Version reviewed** | Latest release **v13.1.20** (8 Dec 2026), `main` branch at commit `83c4b09` |
| **Method** | **Static analysis**: reading `README.md`, `SECURITY.md`, `DISCLAIMER.md`, `API.md`, `MCP.md` and the engine's access-control code (`engine/.../host_guard.rs`) |
| **Not done** | **Dynamic analysis**: nothing was downloaded or run. The tool only does something useful when connected to a jailbroken PS5, and its releases are unsigned (see below) |

**Static vs dynamic:** *static* analysis means reading the code or docs without running anything, so there's no risk. *Dynamic* analysis means running it and watching what it does, which needs a sandbox. For an unsigned tool from the console-hacking scene, static analysis was the right choice.

---

## What ps5upload is

A PC, phone or browser app that sends games, apps, homebrew and **payloads** to a jailbroken PS5 and manages the console remotely. It is built from three parts:

```mermaid
flowchart LR
    U["You<br/>(desktop app, phone or browser)"] --> E["Engine on your computer<br/>HTTP API + web UI + MCP server<br/>port 19113"]
    E -- "AVA1 protocol<br/>Noise-encrypted<br/>port 9120" --> H["Helper running on the PS5<br/>(+ on-console web page, port 9180)"]
    E -- "first contact:<br/>sends the helper" --> L["Jailbreak's ELF loader<br/>on the PS5, port 9021"]
    H -- "fetches packages<br/>port 19113" --> E
```

---

## Threat model

### Assets (what's worth protecting)
| Asset | Why it matters |
|---|---|
| **Data on the console** | Games, saves, screenshots, settings: the helper can read, write and **delete** them |
| **The PlayStation account** | The app can handle Remote Play sign-in and pairing |
| **The computer running the engine** | Its file picker can browse the computer's disk |
| **The home network** | The tool opens listening ports on it |

### Attackers (who might abuse it)
| Attacker | Example |
|---|---|
| **Another device on the same network** | A housemate's laptop, a guest on the Wi-Fi, or an infected smart TV or camera |
| **A malicious website** in your own browser | A page that tries to send requests to `http://<your-PC>:19113` (DNS rebinding / cross-site requests) |
| **A malicious payload or cheat file** | A mod menu or payload shared on Discord that does more than it claims |
| **A supply-chain attacker** | Someone who tampers with an unsigned download, or slips a bug into AI-written code that nobody reviewed line by line |

### Attack surface (the doors)
| Port / feature | What listens | Protection found |
|---|---|---|
| **9021** – ELF loader on the PS5 | Part of the **jailbreak**, not ps5upload | **None**: runs any ELF sent to it. ps5upload's SECURITY.md lists the loader as **out of scope** |
| **9120** – helper on the PS5 | ps5upload's payload | Encrypted with the **Noise XX** handshake, but **trust on first use**: by default any device that connects is let in and remembered |
| **9180** – on-console web page | ps5upload's payload | PS5's own browser; other devices only if a setting is turned on |
| **19113** – engine on the computer | ps5upload engine, bound to **all interfaces** (`0.0.0.0`) | **No password by design**; a guard only answers the local computer and addresses listed in `PS5UPLOAD_ALLOW_IP` |
| **MCP server** (`/mcp`) | Lets AI agents control the console: 120+ tools | Same guard as the engine; optional **read-only** mode |
| **Unsigned app releases** | Windows, macOS, Linux, Android, iPhone | **Not code-signed**; README explains how to bypass SmartScreen and Gatekeeper |

---

## Findings

Rated with the same **Impact + Urgency** idea as my [P1–P4 guide](../../02-Incident-Triage/2.2-Guide-Incident-Priority-P1-P4/), here as Impact × Likelihood.

| # | Finding | Risk | Evidence |
|---|---|---|---|
| F1 | **The jailbreak's loader (port 9021) runs any code from anyone on the network** | 🔴 High | ps5upload's own setup step: keep an ELF loader running on port 9021; SECURITY.md marks it out of scope |
| F2 | **Helper trusts the first device that connects (TOFU) by default** | 🟠 Medium–High | SECURITY.md: by default *anyone on the network can read, write and delete on the console* through the helper; approval codes are opt-in |
| F3 | **Engine API and web UI have no password** | 🟡 Medium | README: "No password." Mitigated by the loopback guard, but **one setting** (`PS5UPLOAD_ALLOW_IP`) opens it to other devices, and then anyone allowed can control the console |
| F4 | **Unsigned releases; users told to bypass OS warnings** | 🟡 Medium | README "First-launch warnings": SmartScreen → *Run anyway*; macOS → remove the quarantine flag. I found **no signature files** in the release; GitHub shows a SHA-256 digest per file, but nothing proves who built it |
| F5 | **AI-written code without line-by-line review** | 🟡 Medium | README "How this project is built" and DISCLAIMER §16: "vibe-coded", tested on hardware but not fully reviewed by a human |
| F6 | **Third-party payloads and cheat repositories pulled in** | 🟡 Medium | README credits many external payloads and cheat collections; their safety is outside the project's control |
| F7 | **AI agents can delete files on the console** | 🔵 Low–Medium | README: an agent "can do whatever you can", including deleting files; read-only mode exists but is opt-in |

### Evidence

**F1–F3: the project's own security policy** spells out the trust model: helper on port 9120 trusts the first device by default, and the engine on `0.0.0.0:19113` has no sign-in of its own.

<p align="center"><img src="screenshots/01-ps5upload-security-md.png" alt="ps5upload SECURITY.md scope section describing trust on first connect and the engine guard" width="85%"></p>

**F4: unsigned releases.** The README tells users how to get past SmartScreen ("Run anyway") and remove macOS's quarantine flag.

<p align="center"><img src="screenshots/03-ps5upload-first-launch-warnings.png" alt="ps5upload README section on first-launch warnings and bypassing SmartScreen and Gatekeeper" width="85%"></p>

**F5: AI-written code without full human review.** The commit history backs this up: **91 of the latest 100 commits** (checked 9 Dec 2026) list an AI coding assistant as co-author.

<p align="center"><img src="screenshots/04-ps5upload-vibe-coded.png" alt="ps5upload README section 'How this project is built' describing vibe-coded development" width="85%"></p>

**Good practice: the DNS-rebinding defence** in the engine's access-control code, which explains why a page can't just re-point its own domain at your computer.

<p align="center"><img src="screenshots/02-ps5upload-host-guard-rs.png" alt="host_guard.rs source code with comments explaining the DNS rebinding defence" width="85%"></p>

### Good security practice I found (credit where it's due)
| Practice | Where |
|---|---|
| **Private vulnerability reporting** with a clear scope | `SECURITY.md` |
| **Encryption and authentication** on the console link (Noise XX) | `SECURITY.md`, README |
| **DNS-rebinding defence**: the engine checks the `Host` name a browser used, so a malicious web page can't simply point its own domain at your computer | `host_guard.rs` (module comment and `host_allowed()`) |
| **Doesn't trust `X-Forwarded-For` by default**, so a client can't pretend to be someone else | `host_guard.rs` |
| **Secret scanning and dependency checks** in the repo | `.gitleaks.toml`, `deny.toml` |
| **Honest warnings** about bans, bricking, warranty and the review gap | README, `DISCLAIMER.md` |

> **Correction to my starting brief:** the brief said the web UI and API were "unauthenticated". That's true (there's no password), but the code shows it is **locked to the local computer by default**. The real risk appears when a user opens it up to the network. Checking the actual code, not just the headline, changed the rating from high to medium.

---

## Recommended mitigations

### For someone who uses it
1. **Put the console on its own network**, such as a guest Wi-Fi or VLAN, away from laptops and phones. This is the network segmentation from my networking notes.
2. **Turn on "Ask before a new device can connect"** so the helper needs the code shown on the TV.
3. **Don't set `PS5UPLOAD_ALLOW_IP`** wider than the devices you actually use, and **never** expose ports 9021, 9120 or 19113 to the internet (no port forwarding).
4. **Use MCP read-only mode** if you connect an AI agent.
5. **Only run payloads from sources you trust**, and **keep the console offline** for online games, which also avoids bans.

### For the project
1. **Code-sign releases** (or at least publish signed checksums) so users can verify who built them.
2. **Make device approval the default** for the helper, rather than trust on first use.
3. Add an **optional access token** for the engine API when it's opened to the network.
4. Get an **independent security review** of the network-facing code (payload handlers and engine routes).

---

## What I learned

- How to build a simple **threat model**: assets → attackers → attack surface → findings → mitigations.
- **Read the code, not just the summary.** The headline "no password" was true, but the code showed a guard that changes the risk.
- **Trust on first use** is convenient but risky. The first device to connect wins.
- The **weakest link here isn't ps5upload at all**: it's the jailbreak's loader on port 9021, which anyone on the network can talk to.
- **Unsigned software plus "click Run anyway"** trains users to ignore security warnings. Attackers love that habit.

---

## Sources

- ps5upload repository and documentation (read 9 Dec 2026): <https://github.com/phantomptr/ps5upload>
  - `SECURITY.md`: <https://github.com/phantomptr/ps5upload/blob/main/SECURITY.md>
  - `DISCLAIMER.md`: <https://github.com/phantomptr/ps5upload/blob/main/DISCLAIMER.md>
  - `host_guard.rs`: <https://github.com/phantomptr/ps5upload/blob/main/engine/crates/ps5upload-engine/src/host_guard.rs>
  - Release v13.1.20: <https://github.com/phantomptr/ps5upload/releases/tag/v13.1.20>
- OWASP, *Threat Modeling Cheat Sheet*: <https://cheatsheetseries.owasp.org/cheatsheets/Threat_Modeling_Cheat_Sheet.html>
