# Proxmox VE 9 — Operations Guide

> Operator procedure for upgrading a Proxmox VE cluster from 8.4 to 9.2 one node at a time, including EFI and legacy BIOS bootloader recovery.

![Category](https://img.shields.io/badge/category-infrastructure-2B6CB0?style=flat-square) ![Proxmox VE](https://img.shields.io/badge/Proxmox_VE-8.4_→_9.2-E57000?style=flat-square&logo=proxmox&logoColor=white) ![Debian](https://img.shields.io/badge/Debian-12_→_13-A81D33?style=flat-square&logo=debian&logoColor=white) ![Status](https://img.shields.io/badge/status-completed-2B6CB0?style=flat-square)

## At a Glance

| | |
|---|---|
| **Scope** | One node per run; repeat for each node in the order under Reference Data |
| **Versions** | PVE 8.4.x → 9.2.x · Debian 12 → 13 · kernel 6.8.x-pve → 7.0.x-pve |
| **Access** | Root shell on the node + console (physical, IPMI, or equivalent) |
| **Credentials** | `<from password manager>` |
| **Web UI** | `https://<pveXX-ip>:8006` |
| **Window per node** | ~12–15 min upgrade + reboot, plus guest shutdown/start and service cold start |
| **Recovery media** | PVE 9 installer USB |

---

## Prerequisites

- [ ] Node is running PVE 8.4.x
- [ ] Cluster quorum is healthy, and enough nodes stay online to keep it (4 of 7)
- [ ] Backup target (NAS01) is active and guests on the target node have recent backups
- [ ] Console access to the node is available
- [ ] PVE 9 installer USB is at hand
- [ ] Boot mode of the node is known: **EFI** or **legacy BIOS**
- [ ] Maintenance window covers guest shutdown, upgrade, reboot, and service cold start

---

## 1 — Pre-flight

### 1.1 Run the upgrade checker

```bash
pve8to9 --full
```

**Expected:** `0 FAILURES`. Warnings are acceptable only if they appear under Known Warnings.

### 1.2 Disable LVM autoactivation (only if the checker flags it)

```bash
/usr/share/pve-manager/migrations/pve-lvm-disable-autoactivation --assume-yes
```

**Expected:** re-running `pve8to9 --full` no longer reports the LVM item.

### 1.3 Back up local configuration

```bash
mkdir -p /root/pve8-backup
cp -a /etc/apt/sources.list /etc/apt/sources.list.d \
      /etc/network/interfaces /etc/hosts /etc/resolv.conf \
      /root/pve8-backup/
cp -a /etc/pve /root/pve8-backup/pve-config 2>/dev/null
```

**Expected:** `ls /root/pve8-backup` shows the APT, network, and `pve-config` copies.

---

## 2 — Upgrade

### 2.1 Shut down guests on this node

```bash
for vmid in $(qm list | awk 'NR>1{print $1}'); do qm shutdown $vmid --timeout 60; done
for ctid in $(pct list | awk 'NR>1{print $1}'); do pct shutdown $ctid; done
```

**Expected:** `qm list` and `pct list` show every guest as `stopped`.

> [!WARNING]
> If a guest does not stop, check its console first. Force-stop (`qm stop <vmid>`) only when you accept the risk to that guest's data.

### 2.2 Switch APT sources to Trixie

```bash
sed -i 's/bookworm/trixie/g' /etc/apt/sources.list
sed -i 's/main contrib$/main contrib non-free-firmware/' /etc/apt/sources.list
sed -i '/pve-no-subscription/d' /etc/apt/sources.list
echo "deb http://download.proxmox.com/debian/pve trixie pve-no-subscription" > /etc/apt/sources.list.d/pve-no-subscription.list
sed -i 's/^deb/#deb/' /etc/apt/sources.list.d/ceph.list
sed -i 's/^deb/#deb/' /etc/apt/sources.list.d/pve-enterprise.list 2>/dev/null
```

**Expected:** `/etc/apt/sources.list` contains:

```text
deb http://ftp.us.debian.org/debian trixie main contrib non-free-firmware
deb http://ftp.us.debian.org/debian trixie-updates main contrib non-free-firmware
deb http://security.debian.org trixie-security main contrib non-free-firmware
```

### 2.3 Run the upgrade

```bash
apt update
DEBIAN_FRONTEND=noninteractive apt dist-upgrade -y -o Dpkg::Options::="--force-confold"
```

**Expected:** completes without errors in ~5–10 minutes. `Failed to restart postfix` may appear and is harmless if mail is not critical.

### 2.4 Install microcode and clean up

```bash
DEBIAN_FRONTEND=noninteractive apt install -y intel-microcode
apt remove -y systemd-boot 2>/dev/null   # legacy BIOS nodes only
apt autoremove -y
```

**Expected:** `intel-microcode` installed; no `systemd-boot` warning on legacy BIOS nodes.

> [!NOTE]
> Remove `systemd-boot` only on legacy BIOS nodes. Confirm the boot mode before treating any bootloader warning as harmless.

### 2.5 Reinstall the bootloader before rebooting

Run the variant for this node's boot mode (§4.1 for EFI, §4.2 for legacy BIOS) *now*, before the first reboot. This prevents the GRUB EFI failure described in the README.

**Expected:** `grub-install` reports `Installation finished. No error reported.`

### 2.6 Reboot

```bash
reboot
```

**Expected:** node returns in ~2–3 minutes and rejoins the cluster.

---

## 3 — Validation (per node)

### 3.1 Verify the node

```bash
pveversion
uname -r
pvecm status | grep Quorum
pvesm status
curl -sk -o /dev/null -w "%{http_code}\n" https://localhost:8006
```

**Expected:**

- [ ] `pveversion` shows `pve-manager/9.x.x`
- [ ] `uname -r` shows `7.0.x-pve`
- [ ] Quorum intact
- [ ] All storage `active`
- [ ] Web UI returns `200`

### 3.2 Start guests and confirm services

```bash
for vmid in $(qm list | awk 'NR>1{print $1}'); do qm start $vmid; done
for ctid in $(pct list | awk 'NR>1{print $1}'); do pct start $ctid; done
```

**Expected:** every guest `running` and its application reachable. Start dependency services first where noted under Reference Data. Do not move to the next node until this passes.

---

## 4 — Bootloader Recovery

Use when a node shows `Welcome to GRUB` and then powers off or returns to firmware setup.

### 4.1 EFI nodes

1. Insert the PVE 9 installer USB and boot. The USB's removable EFI fallback path usually brings up the installed system.
2. Log in and reinstall GRUB to both the normal EFI entry and the removable fallback path. Adjust device names for the node — this example is an NVMe boot disk:

```bash
mount /dev/nvme0n1p2 /boot/efi
mount -t efivarfs efivarfs /sys/firmware/efi/efivars 2>/dev/null
grub-install --target x86_64-efi --no-floppy --bootloader-id proxmox /dev/nvme0n1
grub-install --target x86_64-efi --no-floppy --bootloader-id proxmox --removable /dev/nvme0n1
update-initramfs -u -k all
update-grub
```

3. Remove the USB and reboot.

**Expected:** node boots standalone without the USB.

### 4.2 Legacy BIOS nodes

Signs the node is legacy BIOS and §4.1 is wrong for it: no EFI system partition, `efivarfs` won't mount, `grub-install --target x86_64-efi` fails, or firmware shows legacy boot entries.

```bash
grub-install --target i386-pc /dev/sda
update-initramfs -u -k all
update-grub
reboot
```

**Expected:** node boots normally. Adjust `/dev/sda` if the boot disk differs.

---

## 5 — Validation (whole cluster)

Run after the last node.

- [ ] `pvecm status` lists all 7 nodes as members, quorum healthy
- [ ] Every node reports PVE 9.x and a 7.0.x-pve kernel
- [ ] All storage `active` in `pvesm status` on every node
- [ ] Web UI reachable on every node at port 8006
- [ ] All expected VMs and containers running; core services (SIEM, scanner, monitoring, threat intel, VPN, network controller, home automation) reachable
- [ ] Live migration succeeds between two upgraded nodes
- [ ] Old kernels removed: `apt autoremove --purge`
- [ ] Inventory tooling reflects the new PVE version
- [ ] Time log and node notes updated

---

## Troubleshooting

| Symptom | Cause | Fix |
|---------|-------|-----|
| `pve8to9 --full` reports failures | Unsupported package, repo, or config | Resolve every failure before touching repositories |
| `Welcome to GRUB`, then power-off | EFI boot entry / fallback path out of sync | §4.1 with the installer USB |
| EFI `grub-install` fails | Node is legacy BIOS, or ESP not mounted | Confirm boot mode; use §4.2 |
| Node doesn't return after reboot | Bootloader, network config, or kernel | Console in; diff `/etc/network/interfaces` against `/root/pve8-backup` |
| Port 8006 doesn't respond | `pveproxy` not up yet | `systemctl status pveproxy`; recheck after boot settles |
| Storage inactive | Backup target unreachable or storage config | `pvesm status`; check reachability and backed-up config |
| Network controller looks down | Cold start | Wait ~2 minutes, recheck |
| Guest shutdown hangs | Guest OS slow or stuck | Check console; force-stop only if the window requires it |
| VPN access drops | VPN host (PVE02) is rebooting | Use local network or console until it returns |
| Upgrade fails before reboot | Interrupted dpkg or repo error | Restore sources from `/root/pve8-backup`, `apt update`, `apt dist-upgrade` again — **do not reboot** until it completes |

---

## Quick Reference

```bash
pve8to9 --full                                  # pre-flight
pveversion; uname -r                            # versions
pvecm status | grep -E 'Quorum|Nodes'           # cluster health
pvesm status                                    # storage
curl -sk -o /dev/null -w "%{http_code}\n" https://localhost:8006   # web UI
[ -d /sys/firmware/efi ] && echo EFI || echo BIOS                   # boot mode
```

---

## Reference Data

### Upgrade order and node notes

| Order | Node | Boot | Workloads | Notes |
|:---:|------|------|-----------|-------|
| 1 | PVE04 | EFI | Low-criticality | Canary; clean |
| 2 | PVE03 | Legacy BIOS | SmokePing, Omada controller | Start Omada first; ~2 min cold start. `systemd-boot` removed pre-upgrade |
| 3 | PVE07 | EFI | Discovery DB, Ansible control node | Check for stale kernel first. Hit the GRUB EFI failure |
| 4 | PVE05 | EFI | TAK Server, n8n | Proactive GRUB fix worked |
| 5 | PVE01 | EFI | Home Assistant, jump host, asset inventory | Start Home Assistant first; slow shutdown |
| 6 | PVE02 | EFI | WireGuard, Cribl, HAProxy, Vaultwarden | VPN drops during reboot |
| 7 | PVE06 | Legacy BIOS | Graylog, OpenVAS, monitoring, MISP | Heaviest node; needed `i386-pc` GRUB target |

### Time log

| Node | Date | Duration | Outcome |
|------|------|----------|---------|
| PVE04 | 2026-07-16 | ~12 min | Clean canary |
| PVE03 | 2026-07-16 | ~15 min | Slower upgrade; Omada ~2 min cold start |
| PVE07 | 2026-07-16 | — | Upgrade fine; GRUB EFI failure on reboot; recovered via §4.1 |
| PVE05 | 2026-07-17 | ~12 min | Clean; proactive GRUB fix |
| PVE01 | 2026-07-17 | ~12 min | Clean; Home Assistant VM needed force-stop |
| PVE02 | 2026-07-17 | ~12 min | Clean; proactive GRUB fix |
| PVE06 | 2026-07-17 | ~15 min | EFI fix failed (legacy BIOS); recovered via §4.2 |

### Known warnings

| Warning | Response |
|---------|----------|
| `updates for packages available` | Expected; handled by §2.3 |
| `running guests detected` | Expected before §2.1 |
| `systemd-boot on legacy-boot` | Remove `systemd-boot` on legacy BIOS nodes only |
| `intel-microcode not found` | Install after `non-free-firmware` is enabled (§2.4) |
| `No EFI system partition` | Expected on legacy BIOS; use §4.2 |
| `Failed to restart postfix` | Harmless if mail is not on the critical path |

---

**Related:** [README](./README.md) · [Proxmox-Cluster](https://github.com/jared-labs/Proxmox-Cluster)

<sub>Part of the [jared-labs](https://github.com/jared-labs) home lab portfolio · Sanitized for public use · Last updated 2026-12-04</sub>
