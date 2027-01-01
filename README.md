# Homelab Infrastructure

Reproducible documentation and configuration for my self-hosted homelab running on Proxmox VE, with Dockerized services, Tailscale HTTPS ingress, and automated encrypted backups.

## Architecture Overview

```text
Tailnet (HTTPS via Tailscale Serve)
  ├── https://<tailnet-host>        ──▶ 192.168.1.93:9090 (Linkding)
  ├── https://<tailnet-host>:9090   ──▶ 192.168.1.93:9090 (Linkding)
  └── https://<tailnet-host>:2283   ──▶ 192.168.1.93:2283 (Immich)
          │
          ▼
Proxmox Host: pve (192.168.1.85)
  ├── OS: Proxmox VE (Debian 13 trixie, kernel 7.0.2-6-pve)
  ├── Storage:
  │     ├── 238.5 GB NVMe (OS + local-lvm thinpool)
  │     └── 931.5 GB HDD (LUKS encrypted ─▶ /mnt/backup ─▶ NFS export)
  └── VM 100: apps (192.168.1.93)
        ├── OS: Debian 13 (trixie), 6 vCPU, 8 GB RAM, 141 GB disk
        ├── NFS Mount: 192.168.1.85:/mnt/backup ─▶ /mnt/backup
        ├── Docker Compose:
        │     ├── Immich (server, machine-learning, valkey, postgres+vectorchord)
        │     └── Linkding (bookmarks)
        └── Backups: restic-backup.timer (daily at 03:00 ─▶ /mnt/backup/apps)
```

## Hardware & Network

| Host | Role | IP Address | Specs |
| :--- | :--- | :--- | :--- |
| `pve` | Proxmox VE Hypervisor, NFS, Tailscale | `192.168.1.85/24` (GW `192.168.1.254`) | Intel Core i5-8265U (8 vCPUs), 16 GB RAM, 238.5 GB NVMe, 931.5 GB HDD |
| `apps` (VM 100) | Docker Application Host | `192.168.1.93/24` | 6 vCPUs (`x86-64-v2-AES`), 8200 MB RAM, 141 GB disk |

## Repository Layout

```text
.
├── README.md
├── services/
│   ├── immich/
│   │   ├── docker-compose.yml
│   │   └── .env.example
│   └── linkding/
│       ├── docker-compose.yml
│       └── .env.example
└── systemd/
    ├── restic-backup.service
    └── restic-backup.timer
```

---

## 1. Proxmox Host Setup (`pve` - `192.168.1.85`)

### 1.1 Network Bridge
`/etc/network/interfaces`:
```ini
auto lo
iface lo inet loopback

iface nic0 inet manual

auto vmbr0
iface vmbr0 inet static
	address 192.168.1.85/24
	gateway 192.168.1.254
	bridge-ports nic0
	bridge-stp off
	bridge-fd 0
```

### 1.2 LUKS Encrypted Backup Drive
The secondary 1 TB HDD (`/dev/sda1`) is encrypted with LUKS, unlocked at boot via `/root/backup.key`, and mounted at `/mnt/backup`:

1. Format and unlock the LUKS partition (one-time setup):
   ```bash
   dd if=/dev/urandom of=/root/backup.key bs=4096 count=1
   chmod 0400 /root/backup.key
   cryptsetup luksFormat /dev/sda1
   cryptsetup luksAddKey /dev/sda1 /root/backup.key
   cryptsetup open /dev/sda1 backup --key-file /root/backup.key
   mkfs.ext4 /dev/mapper/backup
   ```
2. Add to `/etc/crypttab`:
   ```text
   backup UUID=<sda1-uuid> /root/backup.key luks
   ```
3. Add to `/etc/fstab` and mount:
   ```text
   /dev/mapper/backup /mnt/backup ext4 defaults 0 2
   ```
   ```bash
   mkdir -p /mnt/backup
   mount -a
   ```

### 1.3 NFS Server Export
Install `nfs-kernel-server` on `pve` and export `/mnt/backup` to the `apps` VM:

`/etc/exports`:
```text
/mnt/backup 192.168.1.93(rw,sync,no_subtree_check)
```
Apply with:
```bash
exportfs -ra
systemctl enable --now nfs-server
```

### 1.4 Tailscale HTTPS Reverse Proxy
Tailscale is installed on `pve` and uses `tailscale serve` to expose the VM's services over HTTPS within the tailnet:
```bash
# Linkding on :443 and :9090
tailscale serve --bg --https=443 http://192.168.1.93:9090
tailscale serve --bg --https=9090 http://192.168.1.93:9090

# Immich on :2283
tailscale serve --bg --https=2283 http://192.168.1.93:2283
```

### 1.5 VM 100 (`apps`)
Create a Debian 13 (`trixie`) cloud-init VM with:
- **VMID**: `100`
- **CPU**: `6` cores (`x86-64-v2-AES`)
- **Memory**: `8200` MB
- **Disk**: `141G` on `local-lvm` (`virtio-scsi-single`, `iothread=1`)
- **Network**: `virtio` on `vmbr0`, `firewall=1`, static IP `192.168.1.93/24`
- **Start at boot**: `onboot: 1`

---

## 2. Application VM Setup (`apps` - `192.168.1.93`)

### 2.1 Base Packages & NFS Mount
Install Docker Engine, Docker Compose plugin, `nfs-common`, and `restic`:
```bash
sudo apt update && sudo apt install -y nfs-common restic
```
Mount the NFS backup share in `/etc/fstab`:
```text
192.168.1.85:/mnt/backup  /mnt/backup  nfs  defaults,_netdev  0  0
```
```bash
sudo mkdir -p /mnt/backup
sudo mount -a
```

### 2.2 Directory Layout on `apps`
```text
/home/apps/
├── app_data/
│   ├── immich/
│   │   ├── library/
│   │   └── postgres/
│   └── linkding/
├── immich-app/
│   ├── docker-compose.yml
│   └── .env
└── linkding/
    └── linkding/
        ├── docker-compose.yml
        └── .env
```

### 2.3 Deploy Immich
```bash
mkdir -p /home/apps/immich-app /home/apps/app_data/immich/{library,postgres}
cp services/immich/docker-compose.yml /home/apps/immich-app/
cp services/immich/.env.example /home/apps/immich-app/.env
# Edit /home/apps/immich-app/.env and set a strong DB_PASSWORD
cd /home/apps/immich-app && docker compose up -d
```
Access locally at `http://192.168.1.93:2283` or via Tailscale at `https://<tailnet-host>:2283`.

### 2.4 Deploy Linkding
```bash
mkdir -p /home/apps/linkding/linkding/app_data/linkding
cp services/linkding/docker-compose.yml /home/apps/linkding/linkding/
cp services/linkding/.env.example /home/apps/linkding/linkding/.env
# Edit /home/apps/linkding/linkding/.env if needed
cd /home/apps/linkding/linkding && docker compose up -d
```
Access locally at `http://192.168.1.93:9090` or via Tailscale at `https://<tailnet-host>`.

---

## 3. Automated Backups (Restic)

Immich data (`/home/apps/app_data/immich`, excluding live PostgreSQL 19 data files `/home/apps/app_data/immich/postgres/19`) is backed up daily at `03:00` to `/mnt/backup/apps` via systemd.

### 3.1 Initialize Restic Repository
```bash
sudo mkdir -p /etc/restic
echo "your-strong-restic-password" | sudo tee /etc/restic/password > /dev/null
sudo chown -R apps:apps /etc/restic
sudo chmod 0600 /etc/restic/password

mkdir -p /mnt/backup/apps
RESTIC_PASSWORD_FILE=/etc/restic/password restic -r /mnt/backup/apps init
```

### 3.2 Install Systemd Units
```bash
sudo cp systemd/restic-backup.service /etc/systemd/system/
sudo cp systemd/restic-backup.timer /etc/systemd/system/
sudo systemctl daemon-reload
sudo systemctl enable --now restic-backup.timer
```

### 3.3 Useful Restic Commands
```bash
# Check timer status
systemctl list-timers restic-backup.timer

# Trigger a manual backup
sudo systemctl start restic-backup.service

# List snapshots
RESTIC_PASSWORD_FILE=/etc/restic/password restic -r /mnt/backup/apps snapshots

# Restore latest snapshot to a target directory
RESTIC_PASSWORD_FILE=/etc/restic/password restic -r /mnt/backup/apps restore latest --target /tmp/restore
```
