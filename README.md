# Enterprise Active Directory Home Lab (Fedora KDE + KVM/libvirt)

A resource-conscious, air-gapped Active Directory Domain Services (AD DS) home lab engineered for **Fedora KDE Plasma** using **KVM/QEMU, libvirt, and virt-manager**. Designed specifically to run comfortably on a **Lenovo ThinkPad X1 (16 GB RAM, 512 GB SSD)** with strict network isolation, automated PowerShell provisioning, and reproducible validation.

> **Status & Testing Notice:** This repository provides the complete architecture, configuration templates, host shell scripts, and PowerShell automation for building the lab. No live VMs or Windows installations were executed in the environment where these files were generated; validate each script in your local isolated lab before relying on it.

---

## Architecture Overview

All lab virtual machines sit on an isolated, host-only virtual switch (`virbr-adlab` / `10.10.20.0/24`) with **no NAT, no default gateway to the physical NIC, and no internet exposure**.

```mermaid
flowchart TB
    subgraph Host["Fedora KDE Workstation (ThinkPad X1: 16 GB RAM / 512 GB SSD)"]
        direction TB
        KVM["KVM / QEMU + libvirtd + virt-manager"]
        PhysNIC["Physical NIC (Home LAN / Internet) - NO BRIDGE / NO FORWARDING"]

        subgraph IsolatedNet["Isolated Virtual Network: ad-lab-isolated (virbr-adlab: 10.10.20.0/24)"]
            direction LR
            DC01["DC01: Windows Server 2022/2025 Eval\nIP: 10.10.20.10/24 | 4 GB RAM | 40 GB qcow2\nRoles: AD DS, DNS, DHCP (10.10.20.100-150)"]
            WS01["WS01: Windows 10/11 Enterprise Eval\nIP: DHCP (10.10.20.100+) | 4 GB RAM | 40 GB qcow2\nRole: Domain-Joined Client (corp.lab.local)"]
            DC01 <-->|"LDAP / Kerberos / SMB / DNS / DHCP"| WS01
        end

        KVM --> IsolatedNet
    end

    PhysNIC -. "Air-Gapped (No Routing / No NAT)" .-x IsolatedNet
```

### Lab Specifications

| Component | Hostname | OS | IP / Network | vCPU / RAM / Disk | Roles & Services |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Domain Controller** | `DC01` | Windows Server 2022/2025 Eval | `10.10.20.10/24` (Static) | 2 vCPU / 4 GB / 40 GB `qcow2` | AD DS (`corp.lab.local`), DNS, DHCP |
| **Client Workstation** | `WS01` | Windows 10/11 Enterprise Eval | `10.10.20.100–150` (DHCP) | 2 vCPU / 4 GB / 40 GB `qcow2` | Domain-joined client, GPO target |
| **Virtual Switch** | `virbr-adlab` | libvirt isolated network | `10.10.20.0/24` | N/A | Isolated L2/L3 switch (`forward` omitted) |

---

## Hardware Budget (ThinkPad X1: 16 GB RAM / 512 GB SSD)

Running two Windows VMs on a 16 GB Linux laptop requires intentional resource discipline:

- **Concurrent Mode (8 GB VM RAM + ~8 GB Host Headroom):**
  - Close heavy browsers/Electron apps on Fedora KDE before starting both VMs.
  - `DC01`: `4096 MiB` RAM, 2 vCPUs, `40 GB` thin-provisioned `qcow2`.
  - `WS01`: `4096 MiB` RAM, 2 vCPUs, `40 GB` thin-provisioned `qcow2`.
- **One-VM-at-a-Time & Low-RAM Fallback:**
  - **Phase A (Server-Only):** Run `DC01` alone (`4096–6144 MiB` RAM) to install AD DS, DNS, DHCP, OUs, users, groups, and GPOs.
  - **Phase B (Domain Join & GPO Testing):** Use **Windows Server Core** for `DC01` (`2048 MiB` RAM) + `WS01` (`3072–4096 MiB` RAM) for a `5–6 GB` total VM footprint, or temporarily drop `DC01` to `2560 MiB` and `WS01` to `3072 MiB` while testing live Kerberos/GPOs.
  - **Phase C (Offline Client Testing):** Shut down `DC01` and run `WS01` alone to test cached domain logons and offline behavior.
- **Storage Footprint (~55–70 GB of 512 GB SSD):**
  - Installation ISOs (~12.5 GB total) can be deleted once both VMs are installed and snapshotted.
  - Thin-provisioned `qcow2` images only consume actual written blocks (~12–20 GB per VM initially).

---

## Repository Structure

```text
enterprise-active-directory-lab/
├── README.md
├── .gitignore
├── configs/
│   └── libvirt/
│       └── ad-lab-isolated.xml          # Isolated libvirt network (10.10.20.0/24)
├── docs/
│   ├── 01-fedora-kvm-setup.md           # KVM/QEMU/libvirt/virt-manager on Fedora KDE
│   ├── 02-isolated-networking.md        # Air-gapped virtual switch & security boundaries
│   ├── 03-windows-server-dc.md          # DC01 installation, VirtIO, AD DS/DNS/DHCP
│   ├── 04-windows-client-join.md        # WS01 installation, VirtIO, domain join
│   ├── 05-ou-users-groups-gpo.md        # Tiered OUs, RBAC groups, baseline GPOs
│   ├── 06-validation-troubleshooting.md # Verification commands & common fixes
│   └── 07-teardown-cleanup.md           # Safe snapshot revert & disk reclamation
├── scripts/
│   ├── host/
│   │   ├── 01-check-fedora-prereqs.sh   # Host virtualization & resource check
│   │   ├── 02-setup-isolated-net.sh     # Create & start ad-lab-isolated network
│   │   └── 03-teardown-lab.sh           # Destroy VMs, remove network & optional disks
│   └── powershell/
│       ├── 01-Configure-DC-Network.ps1  # Static IP, DNS, rename to DC01
│       ├── 02-Install-ADDS-Forest.ps1   # Promote DC01 to corp.lab.local
│       ├── 03-Configure-DNS-DHCP.ps1    # Reverse zone + DHCP scope 10.10.20.100-150
│       ├── 04-Build-OU-Users-Groups.ps1 # Enterprise OU tree, users, RBAC groups
│       ├── 05-Configure-GPOs.ps1        # Security & workstation baseline GPOs
│       └── 06-Validate-ADLab.ps1        # Automated health & policy validation
└── screenshots/
    └── README.md                        # Portfolio screenshot checklist & naming guide
```

---

## Quickstart Workflow

1. **Prepare Fedora KDE Host:** Follow [docs/01-fedora-kvm-setup.md](https://www.google.com/search?q=docs%2F01-fedora-kvm-setup.md) and run:
   ```bash
   chmod +x scripts/host/*.sh
   ./scripts/host/01-check-fedora-prereqs.sh
   ```
2. **Create the Isolated Lab Network:** Review [docs/02-isolated-networking.md](https://www.google.com/search?q=docs%2F02-isolated-networking.md) and run:
   ```bash
   ./scripts/host/02-setup-isolated-net.sh
   ```
3. **Provision `DC01` (Windows Server Evaluation):** Follow [docs/03-windows-server-dc.md](https://www.google.com/search?q=docs%2F03-windows-server-dc.md), attach `virtio-win.iso` during setup, and run PowerShell scripts `01` through `05` in order on `DC01`.
4. **Provision & Join `WS01` (Windows 10/11 Evaluation):** Follow [docs/04-windows-client-join.md](https://www.google.com/search?q=docs%2F04-windows-client-join.md) to boot on `ad-lab-isolated`, receive a DHCP lease from `DC01`, and join `corp.lab.local`.
5. **Validate & Troubleshoot:** Run `scripts/powershell/06-Validate-ADLab.ps1` on `DC01` and follow [docs/06-validation-troubleshooting.md](https://www.google.com/search?q=docs%2F06-validation-troubleshooting.md).
6. **Capture Screenshots & Tear Down:** Use [screenshots/README.md](https://www.google.com/search?q=screenshots%2FREADME.md) for portfolio documentation and [docs/07-teardown-cleanup.md](https://www.google.com/search?q=docs%2F07-teardown-cleanup.md) when reclaiming disk space.

---

## Security Boundaries

- **No Home LAN or Internet Exposure:** `configs/libvirt/ad-lab-isolated.xml` omits any `<forward>` element. VMs cannot reach your home router, LAN devices, or the public internet, and external devices cannot reach the lab.
- **No Shared Clipboard/Folders by Default:** Keep SPICE clipboard sharing and `virtiofs` host mounts disabled unless transferring `scripts/powershell/` via a read-only ISO image.
- **Evaluation & Non-Production Credentials:** Use lab-only passwords and non-routable internal naming (`corp.lab.local`, `10.10.20.0/24`). Never reuse personal, work, or production credentials.
- **Snapshot Discipline:** Take clean `libvirt` snapshots (`virsh snapshot-create-as`) before testing destructive GPOs or security misconfigurations.

---

## Screenshots (Placeholders)

Add your captured lab screenshots to `screenshots/` using the filenames below (see [screenshots/README.md](https://www.google.com/search?q=screenshots%2FREADME.md) for details):

- `screenshots/01-virt-manager-isolated-network.png` — `ad-lab-isolated` network details in `virt-manager`
- `screenshots/02-aduc-ou-hierarchy.png` — Active Directory Users and Computers (`corp.lab.local` OUs)
- `screenshots/03-dns-dhcp-consoles.png` — Forward/reverse DNS zones and active DHCP lease for `WS01`
- `screenshots/04-gpmc-baseline-gpos.png` — Group Policy Management Console showing linked GPOs
- `screenshots/05-ws01-domain-join-gpresult.png` — `WS01` joined to `corp.lab.local` with `gpresult /r`

---

## Publishing to GitHub Manually

```bash
cd enterprise-active-directory-lab
git init -b main
git add .
git commit -m "feat: add enterprise Active Directory home lab for Fedora KDE KVM"
# Create an empty repository named enterprise-active-directory-lab on GitHub, then:
git remote add origin git@github.com:<your-username>/enterprise-active-directory-lab.git
git push -u origin main
```
