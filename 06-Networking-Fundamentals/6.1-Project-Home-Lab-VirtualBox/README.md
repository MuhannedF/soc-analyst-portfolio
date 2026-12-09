# 6.1 Project – Home Lab (VirtualBox)

**A safe, isolated sandbox for handling malicious samples, built from scratch on my own PC.**

| | |
|---|---|
| **Built** | 4–5 December 2026 |
| **Hypervisor** | Oracle VirtualBox 7.2.22 |
| **Guest OS** | Ubuntu 26.04.1 LTS (Desktop) |
| **Host** | Windows 11, AMD Ryzen 7 7800X3D (8 cores), 32 GB RAM |
| **Used for** | [2.1 Phishing Email Analysis](../../02-Incident-Triage/2.1-Project-Phishing-Email-Analysis/) |

## Key findings

- **A working sandbox, built in a day** with free tools: VirtualBox plus Ubuntu, sized at 8 GB RAM, 4 CPU cores and a 60 GB disk.
- **Hardened for malware handling:** the shared clipboard and drag-and-drop are **off**, so nothing can be copied between the VM and my real PC, and audio is disabled.
- **One-click recovery:** a **"Clean install" snapshot** lets me roll the VM back to a fresh state after any analysis.
- **Verified downloads:** both installers were checked against their official **SHA256** fingerprints before use.
- **Already used for real work:** the phishing email analysis (2.1) was done entirely inside this VM.

---

## Why a home lab?

SOC analysts regularly handle suspicious emails, links and files. Opening them on your everyday computer risks infecting it. A **virtual machine** is a complete computer running inside a window on your real one. If something malicious runs inside it, the damage stays in the VM and can be wiped away with a snapshot. This is the same idea as the **sandboxing** used by email security products.

---

## How I built it

### 1. Checked the host could run a VM
| Requirement | My PC | Result |
|---|---|---|
| CPU virtualisation | Enabled in firmware | ✅ |
| RAM | 32 GB | ✅ Plenty to give the VM 8 GB |
| CPU | 8 cores / 16 threads | ✅ 4 cores for the VM |
| Free disk | 600+ GB | ✅ |

### 2. Installed VirtualBox
Installed **VirtualBox 7.2.22** using Windows' package manager (`winget install Oracle.VirtualBox`). The installer came from Oracle's official site, and winget confirmed its **SHA256 hash** matched the published fingerprint before installing.

### 3. Downloaded and verified Ubuntu
Downloaded `ubuntu-26.04.1-desktop-amd64.iso` (6.5 GB) from **releases.ubuntu.com** and checked it against Ubuntu's official `SHA256SUMS` file. Result: **OK**, so the file was genuine and not corrupted or tampered with.

### 4. Created the VM

| Setting | Value | Why |
|---|---|---|
| Name | `SOC-Ubuntu` | Clear purpose |
| OS type | Ubuntu (64-bit) | Correct drivers and defaults |
| Memory | 8 GB | Smooth desktop and browser use |
| CPUs | 4 | Fast VM, while the host stays responsive |
| Disk | 60 GB VDI, **dynamically allocated** | Only uses space as it fills (about 10 GB so far) |
| Firmware | EFI | Modern boot, matches current Ubuntu |
| Graphics | VMSVGA, 128 MB | Recommended for Linux guests |
| Network | **NAT** | Internet access for tools, but the VM is hidden behind the host and not directly reachable from my home network |
| Shared clipboard | **Disabled** | 🔒 Nothing copied in the VM can be pasted on the host |
| Drag and drop | **Disabled** | 🔒 Files can't be dragged out of the VM |
| Audio | Off | Not needed |

### 5. Installed Ubuntu
Booted from the ISO and ran the installer: English (UK), wired network, **erase disk and install** (the VM's virtual disk only), ext4 file system, no disk encryption (not needed for a throwaway lab), my own user account. After installing, I **ejected the ISO** so the VM boots from its own disk.

![VM booting in VirtualBox](screenshots/01-vm-booting-in-virtualbox.png)

### 6. Took a clean snapshot
Snapshot **"Clean install"**: *fresh Ubuntu 26.04.1 install, before any analysis. Restore here if anything gets infected.*

To roll back: **VirtualBox → SOC-Ubuntu → Snapshots → "Clean install" → Restore.**

![Clean Ubuntu desktop after installation](screenshots/02-clean-ubuntu-desktop.png)

---

## The lab in use

The VM was used for the [Phishing Email Analysis](../../02-Incident-Triage/2.1-Project-Phishing-Email-Analysis/): viewing a real phishing email as raw text, then analysing it with MXToolbox, who.is, spf-record.com and VirusTotal, all inside the sandbox.

![Raw phishing email viewed safely inside the VM](screenshots/03-lab-in-use-raw-email-view.png)

---

## Lessons learned

- **Copy and paste is off on purpose.** The disabled clipboard was occasionally inconvenient (URLs had to be typed by hand), but it's the right trade-off for a malware sandbox.
- **Installer updates can surprise you.** Accepting Ubuntu's "update the installer" prompt closed and restarted the installer. Nothing was wrong, it just had to be relaunched.
- **Always verify downloads.** Checking SHA256 hashes takes seconds and proves a file is genuine. That habit matters even more when handling malicious samples.

## Next steps

- Install **VirtualBox Guest Additions** for better screen scaling (keeping clipboard and drag-and-drop off)
- Apply Ubuntu updates, then take a fresh **"Clean + updated"** snapshot
- Add a second VM running a **SIEM (Wazuh)** to collect logs from this one (planned as 1.1 SIEM home lab, see the [roadmap](../../SOC-Evidence-Portfolio-Breakdown.md#roadmap))

## Tools used

| Tool | Used for |
|---|---|
| [VirtualBox](https://www.virtualbox.org/) | Running the virtual machine |
| [Ubuntu Desktop](https://ubuntu.com/download/desktop) | Guest operating system |
| winget | Installing VirtualBox with hash verification |
| SHA256 checksums | Verifying the Ubuntu ISO |
