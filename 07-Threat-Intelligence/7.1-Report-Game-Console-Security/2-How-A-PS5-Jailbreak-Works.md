# Part 2 – How a PS5 Jailbreak Works (the Concept, Not the Recipe)

**What a console jailbreak actually breaks, explained as a chain of security boundaries, and why it looks just like an attack on a company PC.**

[← Back to the report overview](README.md)

> ⚠️ **Scope:** this page explains *what* each stage does and *why*, so defenders understand it. It does **not** say how to jailbreak a console, name where to get exploit files, or help with cheating online. No exploit or payload was downloaded or run for this report.

---

## Why look at this at all?

In late 2026 a short YouTube video showed people how to run a **mod menu inside GTA VI** on a jailbroken PS5: a cheat menu for things like changing your wanted level, spawning vehicles and teleporting. Behind that "fun" menu sits a chain of **four security boundaries being broken, one after another**. That chain is the same shape as a real attack on a business:

| Console jailbreak | Attack on a company PC |
|---|---|
| A web page exploits the console's **browser** | A phishing link exploits the user's **browser** |
| A second bug gives **kernel** control | The attacker **escalates privileges** to admin |
| A small "loader" waits on the network for more code | The attacker installs a **backdoor** for remote access |
| A debugger **injects code into the running game** | Malware **injects into a trusted process** to hide |

Learning the chain on a console makes the business version easy to recognise.

---

## How a PS5 is meant to protect itself

A games console is one of the most locked-down computers people own. Sony wants to stop **piracy**, protect **online play** from cheating, and keep **paid content** safe. So it is built in layers, like a castle:

```mermaid
flowchart TB
    subgraph L4["🔒 Hypervisor: guards the kernel's own code"]
        subgraph L3["🔒 Kernel: the core of the system, controls memory and hardware"]
            subgraph L2["🔒 Each app or game in its own process, separated from the others"]
                subgraph L1["🔒 Sandbox: the web browser, with the fewest rights of all"]
                    W["Web page"]
                end
            end
        end
    end
```

| Layer | What it does |
|---|---|
| **Signed code only** | The console only runs programs Sony has digitally signed. Anything else is refused. |
| **Sandbox** | The web browser runs with very few rights, so a bad web page can't touch the rest of the system. |
| **Process separation** | Each game or app has its own memory. One program can't read or change another. |
| **Kernel** | The core of the operating system. It decides what every program is allowed to do. |
| **Hypervisor** | New on the PS5: a guard *below* the kernel that protects the kernel's own code, even from someone who has broken into the kernel. |

---

## The chain, stage by stage

```mermaid
flowchart LR
    A["① Web page<br/>in the console browser"] -- "Boundary 1:<br/>escape web content" --> B["② Code running<br/>inside the browser"]
    B -- "Boundary 2:<br/>sandbox → kernel" --> C["③ Kernel read/write<br/>(the 'jailbreak')"]
    C -- "Boundary 3:<br/>network → run any code" --> D["④ Loader waiting<br/>on the network"]
    D -- "Boundary 4:<br/>one process → another" --> E["⑤ Code injected<br/>into the running game"]
    style C fill:#f8d7da
    style E fill:#f8d7da
```

### ① → ② The browser (crossing boundary 1)
- **What happens:** the console's built-in web browser is pointed at a special web page. The page abuses a bug in **WebKit** (the browser engine) to run its own instructions inside the browser.
- **Why this step:** the browser is the one part of the console designed to load content from strangers on the internet, so it's the easiest door to knock on. Recent public chains, such as the one reported in October 2026 for firmware 7.00–13.60, start exactly here.
- **Business equivalent:** a **drive-by download**: visiting a malicious site is enough to run code. *(ATT&CK: Exploitation for Client Execution, T1203)*

### ② → ③ The kernel (crossing boundary 2)
- **What happens:** code inside the sandboxed browser uses a **second bug**, this time in the kernel, to gain **kernel read/write**: the ability to read and change the kernel's memory. When the screen shows a message like "achieved kernel R/W", this is the moment the console is "jailbroken".
- **Why this step:** the browser sandbox can't do anything useful on its own. Kernel access lets the jailbreak switch off the checks, such as "only run signed code" and "stay in your sandbox".
- **The catch:** the PS5's **hypervisor** still protects the kernel's own *code*, so jailbreaks change kernel *data* (like settings and permissions) instead. Breaking the hypervisor itself is a separate, harder step. Researchers have reported one for firmware 13.60, but said it wasn't yet a practical jailbreak.
- **Business equivalent:** **privilege escalation** from a normal user to admin/SYSTEM. *(ATT&CK: Exploitation for Privilege Escalation, T1068)*

### ③ → ④ The loader (crossing boundary 3)
- **What happens:** the jailbreak leaves a small program running called an **ELF loader**. It listens on the home network, on **port 9021**, and runs any program (an **ELF** file) that is sent to it. Programs can also be loaded from a **USB stick formatted as exFAT**.
- **Why this step:** the jailbreak only lasts until the console restarts, and you don't want to redo the whole chain for every tool. The loader turns the console into something that **accepts new code over the network**.
- **Security problem:** a typical loader has **no password**. Anything on the same Wi-Fi that can reach port 9021 can run code on the console.
- **Business equivalent:** a **backdoor / remote access tool** waiting for commands. *(ATT&CK: Ingress Tool Transfer, T1105)*

### ④ → ⑤ Inside the game (crossing boundary 4)
- **What happens:** a **debugger payload** is loaded, giving the power to attach to *other* programs and read or write their memory. A tool on the PC (in the video, **ps5upload**) then waits for **GTA VI** to start and sends the mod menu into the game's memory. The menu now runs **inside GTA VI** as if it were part of the game.
- **Why this step:** the game is its own protected process. To change wanted levels or spawn cars, the menu has to live *inside* that process and edit its memory directly.
- **Business equivalent:** **process injection**: malware hides inside a trusted program, such as a browser or system service, so it looks legitimate. *(ATT&CK: Process Injection, T1055)*

---

## Why Sony fights back

| Sony's concern | Why |
|---|---|
| **Piracy** | Unsigned code can run copied games, so publishers lose sales |
| **Cheating online** | A memory-editing menu in an online lobby ruins the game for everyone, and damages trust in the platform |
| **Account and payment safety** | A console with kernel access could be used to steal account tokens |
| **The arms race** | Each firmware update patches the bugs used; for example, firmware **14.10** closed the 2026 browser-plus-kernel chain |

---

## The hidden cost to the person jailbreaking

This part rarely appears in setup videos:

1. **You have to stay on old firmware.** Updating fixes the exploit, so jailbreak users deliberately **skip security updates**. That leaves a known-vulnerable device on their home network.
2. **You run code from strangers.** Payloads and mod menus are often shared as files on Discord, with no signature and no review.
3. **You open a door on your network.** The loader on port 9021, and tools like ps5upload, accept commands over the network (see [Part 3](3-ps5upload-Security-Review.md)).
4. **Bans and bricks.** Using a modified console online can get the account and console banned, and a bad payload can make the console unusable ("brick" it).

---

## What I learned

- A "jailbreak" isn't one hack. It's a **chain of privilege escalations**, each crossing one security boundary.
- Every stage has a direct equivalent in a **corporate attack**: drive-by → privilege escalation → backdoor → process injection.
- **Defence in depth works:** the PS5's hypervisor still holds after the kernel falls, the same way a company with EDR and segmentation can still contain an attacker who got admin on one PC.
- **Patching is the defender's biggest weapon.** That's why jailbreakers avoid it, and why attackers love unpatched machines.

---

## Sources

- Cyberpress, *PS5 "Relapse" jailbreak uses WebKit and kernel exploit to gain read/write access* (Oct 2026): <https://cyberpress.org/ps5-relapse-jailbreak-uses-webkit-and-kernel-exploit/>
- Wccftech, *Byepervisor Reborn cracks the PS5 hypervisor on firmware 13.60, but developers warn it's not useful to regular users yet*: <https://wccftech.com/byepervisor-reborn-cracks-ps5-hypervisor-13-60-not-useful-regular-users-yet/>
- Help Net Security, *Inside console security: how innovations shape future hardware protection*: <https://www.helpnetsecurity.com/?p=314971>
- SlashGear, *Why you probably won't want to jailbreak your PS5*: <https://www.slashgear.com/1036646/why-you-probably-wont-want-to-jailbreak-your-ps5>
- ps5upload README (port 9021 loader, supported firmware): <https://github.com/phantomptr/ps5upload>
- MITRE ATT&CK techniques T1203, T1068, T1105, T1055: <https://attack.mitre.org/>
