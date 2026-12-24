# Phase 1 – Base Install

> **Status:** ✅ Done

> **Date:** 2026-11-06 – 2026-12-24

> **Previous phase:** [Phase 0 – Preparation](phase-0-preparation.md)

<!--
REDACTION RULE (public repo / GDPR):
- No real passwords, private keys, tokens or key contents
- No public IP, no MAC addresses, no serial numbers
- Mask third-party IPs or user data in logs/screenshots before committing
Delete this comment block before publishing if you like.
-->

---

## 1. Goal & Done-when

**Goal:** A minimal, hardened Debian 13 VM on Proxmox as the base for the LAMP stack.

- [x] VM created with the documented settings (`qm config` matches decisions)
- [x] Debian minimal installed (no desktop, SSH server + standard utilities only)
- [x] sudo works for the admin user; root account is locked
- [x] Network configured (static IPv4), verified including reboot test
- [x] QEMU Guest Agent running; Proxmox shows the VM's IP
- [x] Snapshot `post-install` created and rollback tested
- [x] SSH key login works; password login and root login are rejected
- [x] Snapshot `base-install` exists

---

## 2. Starting point

Proxmox is up and running, the ISO has been [verified](phase-0-preparation.md), and the IP plan is in place.

---

## 3. Decisions

| Topic | Decision | Alternatives considered | Reasoning | Source |
|-------|----------|-------------------------|-----------|--------|
| CPU type | `host` | `x86-64-v2-AES` | Full CPU feature set for best performance; live migration not needed on a single node. | [Proxmox: CPU Type](https://pve.proxmox.com/pve-docs/chapter-qm.html#_cpu_type) |
| SCSI controller | VirtIO SCSI single + IO thread | VirtIO SCSI, LSI | One controller per disk enables a dedicated I/O thread; LSI is slow legacy emulation. | [Proxmox: Hard Disk](https://pve.proxmox.com/pve-docs/chapter-qm.html#qm_hard_disk) |
| Disk size | 32 GB | 40 GB, 60 GB, 100 GB | Sufficient for a lean LAMP stack; LVM-thin allocates space only when written. | [Proxmox: Trim/Disk](https://pve.proxmox.com/pve-docs/chapter-qm.html#qm_hard_disk:~:text=Trim/Discard) |
| Discard / SSD Emulation | Discard on & SSD emulation on | Discard off; SSD emulation off | Discard lets deleted guest data shrink the LVM-thin pool; SSD emulation presents the disk as non-rotational. | [Proxmox: SSD emulation](https://pve.proxmox.com/pve-docs/chapter-qm.html#qm_hard_disk:~:text=SSD%20emulation) |
| RAM | 4 GB, minimum = maximum | 2 GB, dynamic | Comfortable headroom for Debian, Apache, PHP-FPM and MariaDB; fixed allocation avoids memory pressure. | [Proxmox: Memory](https://pve.proxmox.com/pve-docs/chapter-qm.html#qm_memory) |
| QEMU Guest Agent | Enabled in Proxmox and installed VM | Agent disabled | Enables guest IP visibility, clean shutdown and filesystem freeze for more consistent backups | [Proxmox: QEMU Agent](https://pve.proxmox.com/pve-docs/chapter-qm.html#qm_system_settings:~:text=QEMU%20Agent) |
| Firmware / machine | OVMF (UEFI) + q35 | SeaBIOS + i440fx | Modern UEFI and PCIe-capable machine type; not required for LAMP, but future-proof. | [Proxmox: Machine Type](https://pve.proxmox.com/pve-docs/chapter-qm.html#qm_system_settings:~:text=Machine%20Type) |
| Static IP | Static IP configured directly in Debian; no FRITZ!Box DHCP reservation | DHCP reservation in FRITZ!Box | Static IP survives router changes; DHCP reservation is tied to the VM's MAC address and must be recreated after a router change. | [Debian: Network Configuration](https://www.debian.org/doc/manuals/debian-reference/ch05.de.html#5-3-moderne-netzwerkkonfiguration-ohne-grafische-oberflaeche) |
| CPU Cores | 2 vCPUs | 4vCPUs, 6 vCPUs | Enough parallelism for a small LAMP stack; leaves host capacity for Proxmox, backups and future VMs. | [Proxmox: CPU](https://pve.proxmox.com/pve-docs/chapter-qm.html#qm_cpu) |
| Firewall on NIC | Enabled | Disabled | Enables future per-VM rules and IP filtering; with the datacenter firewall off, no rules are applied yet. | [Proxmox: Firewall](https://pve.proxmox.com/pve-docs/chapter-pve-firewall.html#pve-firewall-vm-container-configuration) |
| Root password | Empty; root disabled; sudo for first user | Set root password | Avoids a directly attackable root login; administration happens through the regular user with sudo. | [Debian: Installation - Root-Passwort](https://www.debian.org/releases/stable/amd64/apas03.en.html) |
| Secure Boot | Enabled (pre-enrolled keys) | Disabled | Prevents untrusted code from running before the OS. | [Debian Wiki: SecureBoot](https://wiki.debian.org/SecureBoot) |
| SSH authentication | Key only (Ed25519, protected by a passphrase) | Password login | A key cannot be guessed like a password; the passphrase protects the private key if the laptop or the file is stolen. | [ssh-keygen(1)](https://manpages.debian.org/trixie/openssh-client/ssh-keygen.1.en.html) |
| Keys per target | One dedicated key for `lamp01` (`id_ed25519_lamp01`) | Reuse the existing GitHub key | Access can be revoked per target without touching other systems. | [ssh_config(5): IdentityFile](https://manpages.debian.org/trixie/openssh-client/ssh_config.5.en.html) |
| Client configuration | Alias `lamp01` in `~/.ssh/config` with `IdentitiesOnly yes` and `PreferredAuthentications publickey` | Typing IP, user and key path every time | Short command, only the dedicated key is offered, and a key problem shows up as `Permission denied` instead of a silent fallback to the password. | [ssh_config(5)](https://manpages.debian.org/trixie/openssh-client/ssh_config.5.en.html) |
| Where to harden sshd | Drop-in `/etc/ssh/sshd_config.d/10-hardening.conf` | Editing `/etc/ssh/sshd_config` | The `Include` line is at the top of the main file and the first obtained value wins, so the drop-in overrides it. The main file stays untouched by package updates. | [sshd_config(5)](https://manpages.debian.org/trixie/openssh-server/sshd_config.5.en.html) |
| Root login over SSH | `PermitRootLogin no` | `prohibit-password` (default) | Root does not need SSH access at all; administration uses the regular user with sudo. | [sshd_config(5): PermitRootLogin](https://manpages.debian.org/trixie/openssh-server/sshd_config.5.en.html) |
| Keyboard-interactive | `KbdInteractiveAuthentication no` set explicitly in the drop-in | Rely on Debian's main file | The OpenSSH default is `yes`; the `no` only comes from Debian's main file. Setting it in the drop-in makes it independent of later package changes. | [sshd_config(5)](https://manpages.debian.org/trixie/openssh-server/sshd_config.5.en.html) |
| Applying sshd changes | `systemctl reload ssh` | `kill -HUP`, `systemctl restart ssh` | Debian's unit runs `sshd -t` before sending SIGHUP, so a broken config is rejected instead of stopping the listener. | `systemctl cat ssh` on lamp01 |
| VM autostart | Start at boot = No | Start at boot = Yes | The VM runs only when I need it: saves resources, and a stopped VM cannot be attacked. | [Proxmox: Automatic Start](https://pve.proxmox.com/pve-docs/chapter-qm.html#qm_startup_and_shutdown) |
| Proxmox admin account | Daily work as a separate PAM user; host reboot/shutdown only as `root@pam` | Daily work as `root@pam` | Least privilege: my own user cannot reboot the host by accident. | [Proxmox: User Management](https://pve.proxmox.com/pve-docs/chapter-pveum.html) |

---

## 4. Implementation

![Debian installer: only "SSH server" and "standard system utilities" selected](../screenshots/phase-1/installer-software-selection.png)

### 4.1 VM configuration

The VM was created in the Proxmox wizard with the settings from section 3. Check on the host (2026-11-07, MAC address, UUID and VM generation ID redacted):

```
root@pve01:~# qm config 100
agent: 1
bios: ovmf
boot: order=scsi0;ide2;net0
cores: 2
cpu: host
efidisk0: local-lvm:vm-100-disk-0,efitype=4m,ms-cert=2023k,pre-enrolled-keys=1,size=4M
ide2: local:iso/debian-13.7.0-amd64-netinst.iso,media=cdrom,size=756M
machine: q35
memory: 4096
meta: creation-qemu=11.0.3,ctime=1794062209
name: lamp01
net0: virtio=<redacted>,bridge=vmbr0,firewall=1
numa: 0
ostype: l26
scsi0: local-lvm:vm-100-disk-1,discard=on,iothread=1,size=32G,ssd=1
scsihw: virtio-scsi-single
smbios1: uuid=<redacted>
sockets: 1
vmgenid: <redacted>
```

`ide2` still shows the installer ISO because this check was done before the installation. The ISO was removed afterwards.

### 4.2 Base system check

After installation I verified the base system (2026-11-08): `hostnamectl` reports KVM, Debian 13 (trixie), machine type q35 and OVMF firmware. `sudo` works, root is locked (`sudo passwd -S root` shows `L`), `ssh.service` is enabled and running, and `fstrim.timer` is active.

### 4.3 Network configuration

The check showed that `ens18` had link but no IPv4 address and no route. The installer had written only an `inet6 auto` stanza to `/etc/network/interfaces`.

Final configuration:

```
# Primary interface: static IPv4 (outside the FRITZ!Box DHCP pool .20-.200), IPv6 via autoconfiguration
auto ens18
iface ens18 inet static
        address 192.168.178.11/24
        gateway 192.168.178.1

iface ens18 inet6 auto
```

Steps: checked that `.11` is free (ping returned "Destination Host Unreachable" from my own LAN address) and lies outside the DHCP pool, edited the file with `sudo nano`, verified how ifupdown parses it (`sudo ifquery -l`, `sudo ifquery ens18`), then applied it with `sudo sh -c 'ifdown ens18; ifup -v ens18'`.

| Address | Purpose |
|---------|---------|
| .1 | FRITZ!Box (gateway, DNS) |
| .10 | pve01 (Proxmox host, web UI port 8006) |
| .11 | lamp01 (static) |
| .20-.200 | DHCP pool of the FRITZ!Box |

![FRITZ!Box DHCP settings: pool .20-.200, so .11 is outside the pool](../screenshots/phase-1/fritzbox-dhcp-pool.png)

### 4.4 QEMU Guest Agent

`apt-cache policy qemu-guest-agent` showed the package was already installed (the Debian installer included it). The service runs. Connection to the host was verified from Proxmox (see section 5).

![VM 100 summary: the guest agent reports the IPv4 address (IPv6 redacted)](../screenshots/phase-1/vm-summary-agent-ip.png)

### 4.5 Snapshot `post-install`

Snapshot `post-install` was taken without RAM on LVM-thin storage (`local-lvm`). With the guest agent running, Proxmox freezes the guest filesystem for snapshots without RAM ([Proxmox: fsfreeze](https://pve.proxmox.com/pve-docs/chapter-qm.html#qm_qga_fsfreeze)). The state is: network tested, agent running, before SSH hardening.

![Snapshot dialog: post-install, without RAM](../screenshots/phase-1/snapshot-post-install-dialog.png)

![Task log of the post-install snapshot: freeze, scsi0 and efidisk0, thaw, TASK OK](../screenshots/phase-1/snapshot-post-install-task.png)

### 4.6 SSH service check

Before touching SSH I checked the service on lamp01 (2026-11-14):

```bash
systemctl status ssh
```

Result: active and enabled, `sshd -t` succeeded at start, listening on `0.0.0.0` and `::` port 22 (IPv4 and IPv6). The hostname `lamp01` could not be resolved from the laptop (static IP outside DHCP, no DNS entry). I solved this later with the client config (4.11).

### 4.7 Client key on the laptop

The laptop already had a key for GitHub. I did not overwrite it and created a dedicated key for lamp01 instead (Windows OpenSSH, cmd), protected by a passphrase:

```cmd
ssh-keygen -t ed25519 -f "%USERPROFILE%\.ssh\id_ed25519_lamp01"
```

During this step I also reviewed the keys stored on GitHub and deleted one from a school PC that I no longer use.

### 4.8 First connection and host key verification

On the first connection the client shows the server's host key fingerprint. Before accepting it, I compared it with the key on the server through the Proxmox console, which does not depend on the network path:

```bash
ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub
```

Both showed the same ED25519 fingerprint (`SHA256:daXvsz…WEXGSk`), so I accepted it. The entry in `known_hosts` is stored under the IP.

- **Proves:** the laptop talks to lamp01 and not to another machine.
- **Does not prove:** who the client is. That is what the key login checks in the other direction.

### 4.9 Deploy the public key

Windows OpenSSH has no `ssh-copy-id`, so I copied the public key manually (password login was still active):

```cmd
scp "%USERPROFILE%\.ssh\id_ed25519_lamp01.pub" <user>@192.168.178.11:
```

On lamp01:

```bash
mkdir -p ~/.ssh
chmod 700 ~/.ssh
cat ~/id_ed25519_lamp01.pub >> ~/.ssh/authorized_keys
chmod 600 ~/.ssh/authorized_keys
rm ~/id_ed25519_lamp01.pub
```

Checks:

```
$ ls -ld ~ ~/.ssh ~/.ssh/authorized_keys
drwx------ ... <user> <user> ... /home/<user>
drwx------ ... <user> <user> ... /home/<user>/.ssh
-rw------- ... <user> <user> ... /home/<user>/.ssh/authorized_keys
$ wc -l ~/.ssh/authorized_keys
1 /home/<user>/.ssh/authorized_keys
```

`ssh-keygen -lf` showed the same fingerprint on the server and on the laptop (`SHA256:ipFbPq…A4BKY`).

- **Proves:** the right key is stored with the right owner and permissions.
- **Does not prove:** that key login works.

### 4.10 Key login test

To test the key and nothing else, I offered only this key and allowed only the publickey method:

```cmd
ssh -v -o IdentitiesOnly=yes -o PreferredAuthentications=publickey -i "%USERPROFILE%\.ssh\id_ed25519_lamp01" <user>@192.168.178.11
```

Relevant lines (2026-12-02):

```
debug1: Authentications that can continue: publickey,password
debug1: Offering public key: C:\Users\<user>/.ssh/id_ed25519_lamp01 ED25519 SHA256:ipFbPq…A4BKY explicit
debug1: Server accepts key: C:\Users\<user>/.ssh/id_ed25519_lamp01 ED25519 SHA256:ipFbPq…A4BKY explicit
Enter passphrase for key 'C:\Users\<user>/.ssh/id_ed25519_lamp01':
Authenticated to 192.168.178.11 ([192.168.178.11]:22) using "publickey".
```

Server side (journal on the Proxmox console, same minute, same fingerprint):

```
sshd-session[...]: Accepted publickey for <user> from 192.168.178.x port ... ssh2: ED25519 SHA256:ipFbPq…A4BKY
```

The passphrase prompt appears between "Server accepts key" and "Authenticated": the server first accepts the public key, then the client needs the private key to sign. The passphrase only unlocks the file locally and never goes over the network.

- **Proves:** key login works, from both sides.
- **Does not prove:** that password login is rejected. The server still offered `publickey,password`.

### 4.11 Client config alias

To avoid typing IP, user and key path, I added a block to the existing `~/.ssh/config` on the laptop. The file already contained a block for `pve01`, so I made a backup first and edited the existing file (Notepad, UTF-8 without BOM):

```cmd
copy "%USERPROFILE%\.ssh\config" "%USERPROFILE%\.ssh\config.bak-20261202"
notepad "%USERPROFILE%\.ssh\config"
```

New block:

```
Host lamp01
    HostName 192.168.178.11
    User <user>
    IdentityFile ~/.ssh/id_ed25519_lamp01
    IdentitiesOnly yes
    PreferredAuthentications publickey
```

Before connecting I checked the effective client configuration with `ssh -G` (the client-side counterpart to `sshd -T`):

```
> ssh -G lamp01 | findstr /B "hostname user identityfile identitiesonly preferredauthentications"
user <user>
hostname 192.168.178.11
identitiesonly yes
preferredauthentications publickey
identityfile ~/.ssh/id_ed25519_lamp01
```

`ssh -G 192.168.178.11` showed my Windows user, `identitiesonly no` and seven default identity files: `Host` matches the name I type, not `HostName`. Since then I always connect with `ssh lamp01`.

The `pve01` block was not affected: `ssh -G pve01` before and after the edit, compared with `fc`, showed `FC: no differences encountered`.

Login test with `ssh -v lamp01` (2026-12-05):

```
debug1: C:\Users\<user>/.ssh/config line 7: Applying options for lamp01
debug1: Connecting to 192.168.178.11 [192.168.178.11] port 22.
debug1: Host '192.168.178.11' is known and matches the ED25519 host key.
debug1: Will attempt key: C:\Users\<user>/.ssh/id_ed25519_lamp01 ED25519 SHA256:ipFbPq…A4BKY explicit
debug1: Offering public key: ... SHA256:ipFbPq…A4BKY explicit
debug1: Server accepts key: ... SHA256:ipFbPq…A4BKY explicit
Authenticated to 192.168.178.11 ([192.168.178.11]:22) using "publickey".
```

There was no new host key prompt, because the client looks up `known_hosts` by the real target (`HostName`), and that entry already existed.

### 4.12 SSH hardening

**Current state** (2026-12-12, read only): `/etc/ssh/sshd_config.d/` was empty. The effective configuration:

```
$ sudo sshd -T | grep -Ei '^(passwordauthentication|kbdinteractiveauthentication|permitrootlogin|pubkeyauthentication) '
permitrootlogin without-password
pubkeyauthentication yes
passwordauthentication yes
kbdinteractiveauthentication no
```

`/root/.ssh` exists but is empty, so root had no key access anyway. `systemctl cat ssh` shows that Debian runs `sshd -t` before the SIGHUP on reload (`ExecReload=/usr/sbin/sshd -t`, then `ExecReload=/bin/kill -HUP $MAINPID`) and uses `KillMode=process`, so logged-in sessions survive a reload or restart. That is why an open session proves nothing about a new configuration: only a new connection does.

**Safety net:**

1. Snapshot `pre-ssh-hardening` (2026-12-23, without RAM)
2. A second SSH session kept open and untouched
3. The Proxmox console with `sudo journalctl -f` as a way in that does not depend on SSH
4. Rollback plan: delete the drop-in and reload, or roll back to the snapshot

**Control test before hardening.** The command forces the password method (command line options override the config):

```cmd
ssh -v -o PreferredAuthentications=password -o PubkeyAuthentication=no lamp01
```

```
debug1: Authentications that can continue: publickey,password
debug1: Next authentication method: password
<user>@192.168.178.11's password:
Authenticated to 192.168.178.11 ([192.168.178.11]:22) using "password".
```

This proves the test can actually force a password login. Without it, a later "Permission denied" could also mean the test was built wrong.

**Drop-in:**

```bash
sudo nano /etc/ssh/sshd_config.d/10-hardening.conf
```

```
# 2026-12-23: SSH hardening, key login only, no root login
PasswordAuthentication no
KbdInteractiveAuthentication no
PermitRootLogin no
```

```
$ ls -l /etc/ssh/sshd_config.d/10-hardening.conf
-rw-r--r-- 1 root root 136 Dec 23 11:09 /etc/ssh/sshd_config.d/10-hardening.conf
$ sudo sshd -t; echo $?
0
$ sudo sshd -T | grep -Ei 'passwordauthentication|kbdinteractiveauthentication|permitrootlogin'
permitrootlogin no
passwordauthentication no
kbdinteractiveauthentication no
```

`sshd -T` reads the files on disk, so at this point it only shows what would apply after a reload, not what the running daemon uses.

**Activation.** The VM was shut down before the reload. On the next start (2026-12-24) sshd read the drop-in at startup (`ExecStartPre=/usr/sbin/sshd -t` passed), so the reload was no longer needed and the start doubled as a reboot test:

```
$ systemctl show ssh -p ActiveEnterTimestamp
ActiveEnterTimestamp=Thu 2026-12-24 13:33:47 CET
$ ls -l --time-style=full-iso /etc/ssh/sshd_config.d/10-hardening.conf
-rw-r--r-- 1 root root 136 2026-12-23 11:09:04.907344291 +0100 /etc/ssh/sshd_config.d/10-hardening.conf
```

The drop-in is older than the running sshd, so `sshd -T` now does show the running configuration (all three values `no`).

### 4.13 Host updates and reboot

Both systems had been updated with `apt update && apt upgrade` without a log entry. I reconstructed it afterwards:

```bash
grep -E 'Start-Date|Upgrade:' /var/log/apt/history.log | tail -n 6
```

- pve01: 2026-12-20 Proxmox VE 9.2 → 9.3.1 with a new kernel, 2026-12-23 another kernel update. `/var/run/reboot-required` existed, and pve01 was still running kernel `7.0.14-29` (uptime about 13 days).
- lamp01: 2026-12-20 kernel 6.12.116 → 6.12.122 (active since the next VM start), 2026-12-23 only `sudo`.

Reboot of pve01 (2026-12-24): shut down VM 100, then rebooted the node. The Reboot button is greyed out for my own PAM user, so I logged in as `root@pam` only for this action. After the reboot pve01 runs kernel `7.0.14-36-pve` and no reboot is pending. VM 100 did not start with the host (Start at boot = No).

![VM 100 options: Start at boot = No (SMBIOS UUID redacted)](../screenshots/phase-1/vm-options-start-at-boot.png)

![pve01 summary right after the reboot: new kernel, short uptime](../screenshots/phase-1/pve01-summary-after-reboot.png)

### 4.14 Snapshot `base-install`

After hardening and both reboot tests I took the snapshot `base-install` (2026-12-24, without RAM). Snapshot chain: `post-install` → `pre-ssh-hardening` → `base-install`.

![Snapshot tree and task log of base-install: freeze, scsi0 and efidisk0, thaw, TASK OK](../screenshots/phase-1/snapshot-base-install.png)

---

## 5. Verification

| Check | Command | Result |
|-------|---------|--------|
| VM settings | `qm config 100` on the host | matches the decisions in section 3 (see 4.1) |
| IPv4 address | `ip -br a` | `ens18 UP 192.168.178.11/24` |
| Default route | `ip -4 route show default` | `default via 192.168.178.1 dev ens18 onlink` |
| Gateway reachable | `ping -c 3 192.168.178.1` | 0% packet loss |
| Internet and DNS over IPv4 | `ping -4 -c 3 deb.debian.org` | 0% packet loss |
| Persistence | reboot, then `ip -br a`, `ip -4 route show default`, ping gateway | same results as before the reboot |
| Package sources | `sudo apt update` | sources reachable, all packages up to date |
| Root locked | `sudo passwd -S root` | `L` |
| Agent to host | `qm agent 100 ping` on the Proxmox host | no output, exit code 0 |
| Agent to Proxmox UI | VM 100 -> Summary | IP `192.168.178.11` shown |
| Snapshot consistency | task log of the snapshot | freeze guest filesystem -> snapshot `scsi0` and `efidisk0` -> thaw -> `TASK OK` |
| Snapshot exists | `qm listsnapshot 100` | `post-install` listed |
| Rollback | created marker file, rolled back to `post-install`, started VM | marker file gone, network up immediately |
| Host key | `ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub` (console) vs. client prompt | same ED25519 fingerprint |
| Key permissions | `ls -ld ~ ~/.ssh ~/.ssh/authorized_keys` | `drwx------`, `drwx------`, `-rw-------`, owner `<user>` |
| Key login | `ssh -v lamp01` | `Authenticated … using "publickey"`; journal: `Accepted publickey`, same fingerprint |
| Client config | `ssh -G lamp01` | hostname .11, own user, one identity file, `identitiesonly yes` |
| Config does not affect pve01 | `ssh -G pve01` before/after + `fc` | `FC: no differences encountered` |
| Drop-in valid | `sudo sshd -t; echo $?` | `0` |
| Running config | `sshd -T` with drop-in older than sshd start | `passwordauthentication no`, `kbdinteractiveauthentication no`, `permitrootlogin no` |
| Methods offered | `ssh -v lamp01` | `Authentications that can continue: publickey` (before: `publickey,password`) |
| Password login rejected | `ssh -v -o PreferredAuthentications=password -o PubkeyAuthentication=no lamp01` | `No more authentication methods to try.` / `Permission denied (publickey).`; journal: `Connection reset by authenticating user <user> … [preauth]` |
| Root login rejected | `ssh -v -o IdentitiesOnly=yes -i …\id_ed25519_lamp01 root@192.168.178.11` | `Permission denied (publickey).`; journal: `Connection reset by authenticating user root … [preauth]` |
| Hardening survives reboots | key login + password test after VM start and after host reboot | same results |
| Host kernel | `uname -r` on pve01, `ls /var/run/reboot-required` | `7.0.14-36-pve`, no reboot pending |
| Snapshot `base-install` | task log | freeze -> `scsi0` + `efidisk0` -> thaw -> `TASK OK` |

What the root test does not prove on its own: root also fails because `/root/.ssh` is empty, so it would have failed before the hardening as well. `PermitRootLogin no` is proven by `sshd -T` on the running daemon (drop-in older than the sshd start). sshd wrote no separate "ROOT LOGIN REFUSED" line.

---

## 6. Error log

| Problem | Cause | Fix / lesson |
|---------|-------|--------------|
| `qm: command not found` | `qm` needs root and its PATH | Worked in the Proxmox shell as root. |
| No network after installation | `/etc/network/interfaces` had no IPv4 stanza; `networking.service` still reported success | Added `inet static` stanza. A running service does not prove the configuration does what is intended. |
| Typo `auto_ens18` (underscore) | Typing error while editing | Found by reviewing the file before saving. `ifquery -l` is the tool that confirms the keyword is parsed. |
| Backup created after the edit | Order of steps | The backup contained the new file, so it was renamed to `interfaces.v1-untested`. The original is documented by the earlier check. Rule: backup first, then editor. |
| `dns-nameservers` has no effect | `resolvconf` is not installed | DNS works through the static `/etc/resolv.conf` written by the installer. Parsed does not mean effective. |
| First DNS test ran over IPv6 | `ping deb.debian.org` prefers IPv6 | Repeated with `ping -4`. A test must exercise the path under test. |
| Assumed the guest agent was missing | Assumption without a check | `apt-cache policy` showed it was installed. Check before installing. |
| Installer message "No network mirror selected" | Unknown | `sources.list` contains the correct mirrors, so the message had no visible effect. Cause unresolved. |
| Connection closed after the first password prompt | `LoginGraceTime` (120 s): the timer runs from the connection start, including the time spent checking the fingerprint | Second attempt worked. Confirmed on 2026-12-24 with a passphrase prompt left open too long: `Timeout before authentication`. Lesson: enter passphrases promptly. |
| `authorized_keys` created with `-rw-rw-r--` | `scp` creates files with the user's umask (002) | Set `chmod 600` explicitly and checked with `ls -l`. Never assume permissions. |
| Key login test pointed `-i` to the `.pub` file | Mixed up public and private key | `-i` needs the private key. Found during review before running the test. |
| Logout lines missing in the journal | After login the session process moves into a systemd session scope; `journalctl -u ssh.service` no longer shows its lines | Use `journalctl -t sshd-session`. A missing log line does not mean the event did not happen. |
| Updates and reboot not documented | apt upgrade run without a log entry | Reconstructed from `/var/log/apt/history.log`. Rule: log every upgrade and check `reboot-required` afterwards. |
| Password test started inside the lamp01 session | Wrong terminal: lamp01 connected to itself (Debian client, no config, unknown host key) | Answered the host key prompt with `no`, left the session, repeated the test in the Windows cmd. Check the prompt before every client test. |
| Reboot button greyed out in Proxmox | My own PAM user lacks the power management privilege (probably `Sys.PowerMgmt`, not checked yet) | Rebooted once as `root@pam`. Least privilege is intended. |
| `syslogin_perform_logout: logout() returned an error` | Unknown (assumption: changed login accounting in Debian 13) | No functional effect, logout works. Open. |
| `systemd-ssh-generator … Failed to query local AF_VSOCK CID` | Unknown (assumption: the VM has no VSOCK device) | Appears during a systemd reload after apt upgrades. No visible effect. Open. |

---

## 7. Security notes

- **Changed attack surface:** SSH accepts only key authentication. Password and keyboard-interactive login are off, root cannot log in over SSH, and root has no password. The client offers only the dedicated key for lamp01. The host key was verified out of band. The VM runs only when I start it.
- **Accepted risks:**
  - `X11Forwarding yes` (Debian default) stays on for now; there is no desktop, but I have not decided on it yet.
  - The key in `authorized_keys` has the default options (agent/port/X11 forwarding allowed). Restricting them needs research first.
  - sshd listens on IPv4 and IPv6. Before exposing any service (Phase 2), I must verify how inbound IPv6 traffic is handled by the router and decide on a firewall.
- The static IP lies outside the DHCP pool to avoid address conflicts.
- A snapshot is a rollback point, not a backup: it lives on the same storage as the VM.
- Revoking access: first on the server (`authorized_keys`), then on the client.
- Redaction: MAC addresses, global IPv6 addresses, interface alternative names (derived from the MAC), key comments and the real usernames (Linux and Windows) are replaced with `<user>` or omitted. Fingerprints of public keys are shortened.

---

## 8. Open points

- [x] SSH key login, then disable password and root login; test in a second session before applying
- [x] Snapshot `base-install` after SSH hardening
- [ ] IPv6 after boot: on 2026-11-08 `ens18` had no IPv6 addresses after a reboot until a manual `ifdown`/`ifup`. On 2026-12-24 the time sync reached an NTP server over IPv6 right after boot, so this may be fixed. Re-check with `ip -6 addr show ens18` after a fresh boot
- [ ] Clarify the installer message "No network mirror selected"
- [ ] Decide on `X11Forwarding` and on restricting key options in `authorized_keys`
- [ ] Review the remote-access tooling and the "non production-ready repository" warning on the Proxmox host before Phase 2
- [ ] Check the Proxmox permissions of my own user and decide whether it gets power management rights
- [ ] Decide whether the journal on lamp01 should be persistent (`journalctl --list-boots`)
- [ ] Rewrite Phase 0 using the template

---

## 9. Sources

- [Proxmox: QEMU Guest Agent, fsfreeze](https://pve.proxmox.com/pve-docs/chapter-qm.html#qm_qga_fsfreeze)
- [Proxmox: Automatic Start and Shutdown of Virtual Machines](https://pve.proxmox.com/pve-docs/chapter-qm.html#qm_startup_and_shutdown)
- [Proxmox: User Management](https://pve.proxmox.com/pve-docs/chapter-pveum.html)
- [Debian: interfaces(5)](https://manpages.debian.org/trixie/ifupdown/interfaces.5.en.html)
- [Debian: ifup(8) / ifdown(8) / ifquery(8)](https://manpages.debian.org/trixie/ifupdown/ifquery.8.en.html)
- [Debian: sshd_config(5)](https://manpages.debian.org/trixie/openssh-server/sshd_config.5.en.html) – drop-in, first obtained value, `PasswordAuthentication`, `PermitRootLogin`, `LoginGraceTime`
- [Debian: sshd(8)](https://manpages.debian.org/trixie/openssh-server/sshd.8.en.html) – `-t`, `-T`, SIGHUP
- [Debian: ssh_config(5)](https://manpages.debian.org/trixie/openssh-client/ssh_config.5.en.html) – `Host`, `IdentitiesOnly`, `PreferredAuthentications`
- [Debian: ssh(1)](https://manpages.debian.org/trixie/openssh-client/ssh.1.en.html) – `-G`, `-v`
- [Debian: ssh-keygen(1)](https://manpages.debian.org/trixie/openssh-client/ssh-keygen.1.en.html) – key generation, `-lf`
- [Debian: systemd.kill(5)](https://manpages.debian.org/trixie/systemd/systemd.kill.5.en.html) – `KillMode=process`
- `man sshd_config`, `man sshd`, `systemctl cat ssh` on lamp01 (OpenSSH 10.0p2, Debian 13) – checked locally
- [AVM: Fixed IP address and DHCP pool](https://fritz.com/apps/knowledge-base/FRITZ-Box-4060/549_Kein-Zugriff-auf-andere-Gerate-im-FRITZ-Heimnetz-moglich)
