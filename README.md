# Proxmox VE 9 — Rolling Cluster Upgrade

> A one-node-at-a-time upgrade of a 7-node Proxmox VE cluster from 8.4 to 9.2, completed over two days with quorum held and no full-cluster outage.

![Category](https://img.shields.io/badge/category-infrastructure-2B6CB0?style=flat-square) ![Proxmox VE](https://img.shields.io/badge/Proxmox_VE-8.4_→_9.2-E57000?style=flat-square&logo=proxmox&logoColor=white) ![Debian](https://img.shields.io/badge/Debian-12_→_13-A81D33?style=flat-square&logo=debian&logoColor=white) ![Status](https://img.shields.io/badge/status-completed-2B6CB0?style=flat-square)

## At a Glance

| | |
|---|---|
| **Category** | Infrastructure |
| **Stack** | Proxmox VE 8.4 → 9.2 · Debian 12 Bookworm → 13 Trixie · kernel 6.8 → 7.0 · GRUB (EFI + legacy BIOS) |
| **Scale** | 7 nodes · mixed EFI and legacy BIOS boot · local storage + NAS backup target |
| **Status** | Completed 2026-07-17 |
| **Operations guide** | [OPERATIONS.md](./OPERATIONS.md) |

---

## 1 — Overview

My home lab runs on a 7-node Proxmox VE cluster built from repurposed hardware, hosting the SIEM, vulnerability scanning, threat intel, VPN, network controller, and automation services. Proxmox VE 9 moved the platform to Debian 13 and the 7.0 kernel, and every node needed to follow without taking the whole lab down.

I upgraded the cluster as a rolling change: one node per maintenance window, guests on that node stopped, the rest of the cluster serving normally, and quorum maintained throughout. Each node was validated before the next one started.

One node failed to boot after an otherwise clean upgrade — a GRUB EFI failure that briefly showed `Welcome to GRUB` and dropped back to firmware. I recovered it without a reinstall, then changed the plan so every later EFI node got the fix *before* its first reboot. Most nodes finished in 12–15 minutes.

---

## 2 — Architecture

```mermaid
flowchart TD
  subgraph cluster["7-node cluster — one node out at a time, quorum held"]
    direction TB
    N4["1 · PVE04 — canary · EFI"]:::focus --> N3["2 · PVE03 — legacy BIOS"]:::node
    N3 --> N7["3 · PVE07 — EFI · GRUB failure"]:::alert
    N7 --> N5["4 · PVE05 — EFI · proactive GRUB fix"]:::node
    N5 --> N1["5 · PVE01 — EFI · proactive GRUB fix"]:::node
    N1 --> N2["6 · PVE02 — EFI · VPN host"]:::node
    N2 --> N6["7 · PVE06 — legacy BIOS · heaviest workloads"]:::node
  end
  cluster -. "pre-upgrade backups" .-> NAS[("NAS01<br/>backup target")]:::store
  style cluster fill:#F7FAFC,stroke:#CBD5E0,color:#1A202C
  classDef node  fill:#EDF2F7,stroke:#4A5568,color:#1A202C
  classDef focus fill:#EBF4FF,stroke:#2B6CB0,color:#1A202C,stroke-width:2px
  classDef alert fill:#FFF5F5,stroke:#C53030,color:#1A202C,stroke-width:2px
  classDef store fill:#F0FFF4,stroke:#2F855A,color:#1A202C
```

Arrows show the upgrade order, top to bottom. Each node went through the same loop: pre-flight check → config backup → stop guests → repository switch → upgrade → reboot → validate PVE version, kernel, quorum, storage, and web UI → start guests → confirm services. The order ran from lowest to highest blast radius.

---

## 3 — Design Decisions

- **Canary first.** PVE04 carried the least critical workloads, so its upgrade tested the procedure before anything important was at risk. The runbook was corrected after the canary, not during a critical node's window.
- **Order by blast radius.** Lightweight nodes went first; the VPN host (PVE02) and the node running the SIEM, scanner, monitoring, and threat intel (PVE06) went last, when the procedure was proven.
- **One node at a time.** With 7 voters, a single node out never threatens quorum. Guests on the node under maintenance were stopped and restarted after validation; everything else stayed online.
- **Fix GRUB proactively after the first failure.** Once one EFI node failed, I treated it as a class problem, not a one-off, and reinstalled GRUB on every remaining EFI node before its reboot.
- **Separate EFI and BIOS procedures.** The cluster mixes boot modes; recovery commands differ, so each has its own documented path.

---

## 4 — Implementation

- Switched Debian repositories from Bookworm to Trixie and enabled `non-free-firmware` for Intel microcode.
- Disabled unused Ceph and enterprise repositories.
- Backed up APT sources, network config, and `/etc/pve` to `/root/pve8-backup` on each node before changes.
- Ran `pve8to9 --full` on every node and required `0 FAILURES` before proceeding.
- Validated PVE version, kernel, quorum, storage, and the local web UI after each reboot before starting guests.
- Logged real durations and service cold-start delays per node to size future maintenance windows.

---

## 5 — Incidents & Lessons

### 5.1 GRUB EFI boot failure on PVE07

PVE07 completed the package upgrade cleanly, then failed on reboot:

```text
Welcome to GRUB
<immediate power-off or return to firmware setup>
```

Booting with the PVE 9 installer USB inserted got the node up — the USB's removable EFI fallback path supplied a working loader. From the running system I reinstalled GRUB to both the node's own EFI boot entry and the removable fallback path, rebuilt initramfs and GRUB config, pulled the USB, and confirmed a standalone boot.

```mermaid
flowchart TD
  A["Node fails after reboot"]:::alert --> B{"Boot mode?"}:::focus
  B -->|UEFI| C["Boot with installer USB inserted"]:::node
  C --> D["grub-install x86_64-efi<br/>normal entry + --removable"]:::node
  B -->|Legacy BIOS| E["grub-install --target i386-pc"]:::node
  D --> F["update-initramfs + update-grub"]:::node
  E --> F
  F --> G["Reboot without USB<br/>confirm standalone boot"]:::store
  classDef node  fill:#EDF2F7,stroke:#4A5568,color:#1A202C
  classDef focus fill:#EBF4FF,stroke:#2B6CB0,color:#1A202C,stroke-width:2px
  classDef alert fill:#FFF5F5,stroke:#C53030,color:#1A202C,stroke-width:2px
  classDef store fill:#F0FFF4,stroke:#2F855A,color:#1A202C
```

The fix changed the rollout: PVE05, PVE01, and PVE02 received the EFI reinstall before their first reboot and came up clean. PVE06 turned out to be legacy BIOS — the EFI commands failed there, and it needed the `i386-pc` target instead, which is why the boot-mode check now comes first.

### 5.2 Lessons

- A successful package upgrade does not mean a successful reboot. Validate the bootloader, not just the packages.
- Inventory boot modes before an OS upgrade; EFI and legacy BIOS recovery are different procedures.
- Keep installer media at hand for bootloader-sensitive maintenance — it turned a node reinstall into a bootloader repair.
- Treat warnings as data. The `systemd-boot` warnings exposed which nodes were legacy BIOS.
- Record real durations so the next maintenance window is estimated from evidence.

---

## 6 — Quirks & Gotchas

| Gotcha | Notes |
|--------|-------|
| Mixed EFI and legacy BIOS | EFI recovery uses `x86_64-efi`; legacy BIOS uses `i386-pc`. The wrong variant fails or does nothing useful. |
| `systemd-boot` on legacy-boot nodes | Upgrade checker warns about it; removing it is correct on those nodes only. |
| `Failed to restart postfix` | Appeared during upgrade; harmless here because mail isn't on the critical path. |
| Network controller cold start | The Omada controller container needs ~2 minutes after start before UI/API respond — don't mistake it for a failure. |
| Slow guest shutdown | The Home Assistant VM sometimes exceeded the shutdown timeout and needed a deliberate force-stop. |

---

## 7 — What This Demonstrates

- Planning and executing a major-version upgrade across a production-like cluster without a full outage
- Risk-ordered change management: canary, blast-radius ordering, per-node validation gates
- Bootloader-level troubleshooting (UEFI vs legacy BIOS, EFI fallback paths) under a live maintenance window
- Turning a single incident into a fleet-wide preventive fix
- Debian release migration and repository hygiene
- Evidence-based operations: time logs and known-warning lists feeding the next window

---

**Related:** [Proxmox-Cluster](https://github.com/jared-labs/Proxmox-Cluster) · [Ansible-Fleet-Management](https://github.com/jared-labs/Ansible-Fleet-Management)

<sub>Part of the [jared-labs](https://github.com/jared-labs) home lab portfolio · Sanitized for public use · Last updated 2026-12-04</sub>
