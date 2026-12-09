# Part 4 – PS5 Jailbreak vs Xbox Developer Mode

**Two ways to run your own software on a console: picking the lock, or using the door the owner built for you. What each teaches about platform security.**

[← Back to the report overview](README.md)

---

## What Xbox Developer Mode is

Microsoft lets **any retail Xbox One or Xbox Series X|S** switch into **Developer Mode**. It's an official, supported feature, meant for people making apps and games.

| Step | How it works |
|---|---|
| 1 | Install the free **Xbox Dev Mode** app from the Microsoft Store |
| 2 | Register a developer account in Microsoft's **Partner Center** |
| 3 | Enter the code the app shows into Partner Center to **activate** the console (each account has a limited number of activations) |
| 4 | The console restarts into **Dev Home**, and you can install your own **UWP** apps over the network |
| 5 | Switch back to **Retail Mode** any time to play normal games |

<p align="center">
  <img src="screenshots/05-microsoft-dev-mode-faq.png" alt="Microsoft Learn FAQ: in Developer Mode you don't have access to the store or Live services" width="70%">
  <br><em>Microsoft's own FAQ: in Developer Mode there's no access to the Store or Live services.</em>
</p>

### What the community does with it
Sites such as **Emulation Revival** (the current hub), **DevStore (xbdev.store)** and the retired **Xbox Dev Store** list homebrew made for Dev Mode. It's mostly **emulators**: XBSX2 for PlayStation 2, Dolphin for GameCube and Wii, and RetroArch for older consoles, plus fan ports and media apps. Emulation Revival's own setup steps are: activate Dev Mode officially ("no hacking required"), install apps through a browser on your network, and use games you legally own.

<p align="center">
  <img src="screenshots/06-emulation-revival.jpg" alt="Emulation Revival homepage: Activate Dev Mode, Install Emulators, Add Your Games" width="70%">
  <br><em>Emulation Revival: an official activation step, with no exploit involved.</em>
</p>

---

## The key difference: the rules still apply

In Dev Mode, your apps still run **inside the console's security model**:

| Rule | What it means |
|---|---|
| **UWP sandbox** | Each app runs in its own container with only the permissions it asks for. It can't read other apps' memory or touch the kernel |
| **Limited resources** | Dev Mode apps and games get a fixed share of memory and processing, set by Microsoft |
| **Separated from online services** | In Dev Mode you **don't get the Store or Live services**, and normal retail games don't run. Microsoft's FAQ says to switch back to Retail Mode to play games |
| **Tied to an identity** | Activation is linked to your Partner Center account, and Microsoft can deactivate it |

So a Dev Mode emulator **can't** be used to inject a mod menu into an online game. It never has access to the game, the kernel or online play.

---

## Side by side

| | **PS5 jailbreak** | **Xbox Developer Mode** |
|---|---|---|
| **Who allows it?** | Nobody: it works by **exploiting bugs** | **Microsoft**, officially |
| **How you get in** | Browser exploit → kernel exploit | An app plus a developer account |
| **Access level** | **Kernel** read/write, can inject into other processes | **Sandboxed app** only, no kernel access |
| **Runs unsigned code?** | Yes, anything sent to the loader | Only apps you deploy to your own dev console |
| **Online play while modded?** | Possible, which is how cheating happens (and leads to bans) | **No**: Dev Mode is cut off from retail games and Live services |
| **Security updates** | Must be **avoided** to keep the jailbreak working | Keep updating as normal |
| **Network exposure** | Loader on port 9021 with **no password** | Deployment uses Microsoft's dev tools, tied to your account |
| **Can the maker shut it down?** | Only by patching the bug in new firmware | Yes, by deactivating the console in Partner Center |
| **Main risk to the user** | Malicious payloads, unpatched device, bans, bricking | Low: sandboxed apps, easily reversed |
| **Security lesson** | Every boundary can eventually be broken, so you need defence in depth | Give users a **safe, legitimate path** and fewer will look for an unsafe one |

---

## What each model teaches about platform security

### What the PS5 teaches
- **Layers buy time.** Even after the browser and kernel fall, the **hypervisor** still protects the kernel's code. That's **defence in depth**, the same idea as having both a firewall *and* EDR.
- **Patching is a weapon.** Each firmware update shuts a chain down, which is why jailbreakers stay on old firmware, the same way attackers love unpatched servers.
- **Locks attract lock-pickers.** When there's no legal way to run your own code, people will break the system to do it, and in doing so they take on real security risks.

### What the Xbox teaches
- **Least privilege in action.** Dev Mode apps get *only* what they need: a sandbox, limited resources, no kernel and no online services. (Least privilege is one of the core security principles.)
- **Separate the risky from the valuable.** Keeping Dev Mode away from retail games and Live protects online play from cheats.
- **Identity and accountability.** Every Dev Mode console is tied to a registered account, so abuse can be traced and switched off. Compare the Rockstar breach in [Part 1](1-Rockstar-2022-Breach.md), where an attacker hid behind someone else's identity.

### The big takeaway
> Microsoft **controlled the risk by allowing it safely**. Sony **controls the risk by blocking it**. Both protect online play, but only one makes users break security to get what they want.

The same choice comes up in companies: if staff have no approved way to share files, they'll use personal email or USB sticks (**shadow IT**). A safe, official path usually beats a ban.

---

## Sources

- Microsoft Learn, *Xbox Developer Mode activation*: <https://learn.microsoft.com/windows/uwp/xbox-apps/devkit-activation>
- Microsoft Learn, *Frequently asked questions – UWP on Xbox* (updated 14 Jan 2026): <https://learn.microsoft.com/windows/uwp/xbox-apps/frequently-asked-questions>
- Microsoft Learn, *UWP on Xbox One* (system resources and capabilities): <https://learn.microsoft.com/windows/uwp/xbox-apps/>
- Emulation Revival: <https://emulationrevival.github.io/>
- DevStore: <https://xbdev.store/>
- Xbox Dev Store (legacy): <https://xboxdevstore.github.io/>
