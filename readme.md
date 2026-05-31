# Lab 02: Building a Secure 2-Tier Web Application on Azure

> Deploying a classic IaaS architecture with network isolation — a public web tier and a private database tier — secured with Network Security Groups (NSGs).

**Platform:** Microsoft Azure &nbsp;|&nbsp; **Difficulty:** Beginner &nbsp;|&nbsp; **Time:** ~60 min

---

## Objective

Build a two-tier network architecture that mirrors a real production environment:

- A **public subnet** hosting a web server reachable from the internet.
- A **private subnet** hosting a database server with **no public IP**, reachable only from inside the virtual network.
- **Network Security Group (NSG)** rules that explicitly allow traffic from the web subnet to the database server while keeping the database isolated from the internet.

The goal is to prove that the database tier is protected and that the only path to it runs through the web tier — the "jump box" pattern.

---

## Architecture

```
                          Internet
                             |
                             |  (HTTP 80 / SSH 22)
                             v
        +----------------------------------------+
        |  Public Subnet  (snet-web 10.0.1.0/24) |
        |                                         |
        |            [ vm-web-01 ]                |
        |          Public IP: 20.119.99.123       |
        +----------------------------------------+
                             |
                             |  Private VNet traffic only
                             v
        +----------------------------------------+
        |  Private Subnet (snet-db 10.0.2.0/24)  |
        |                                         |
        |            [ vm-db-01 ]                 |
        |          Private IP: 10.0.2.4           |
        |          (No public IP)                 |
        +----------------------------------------+

        VNet: vnet-lab02  (10.0.0.0/16)
```

---

## Resources Deployed

| Resource | Name | Details |
|---|---|---|
| Resource Group | `rg-lab02` | Container for all lab resources |
| Virtual Network | `vnet-lab02` | Address space `10.0.0.0/16` |
| Public Subnet | `snet-web` | `10.0.1.0/24` |
| Private Subnet | `snet-db` | `10.0.2.0/24` |
| Web VM | `vm-web-01` | Ubuntu 20.04 LTS, B-series, public IP |
| Database VM | `vm-db-01` | Ubuntu 20.04 LTS, B-series, **no** public IP |
| SSH Key | `key-lab02` | Used to authenticate to the VMs |
| NSG Rule | `Allow-Web-Subnet` | Allows inbound from `10.0.1.0/24` only |

---

## Build Steps

### Phase 1 — Network Foundation
Created the virtual network `vnet-lab02` with address space `10.0.0.0/16`, then carved out two subnets:
- `snet-web` (`10.0.1.0/24`) for the public web tier
- `snet-db` (`10.0.2.0/24`) for the private database tier

### Phase 2 — Deploy the Web Server
Deployed `vm-web-01` (Ubuntu 20.04) into `snet-web` with a public IP and inbound ports **HTTP (80)** and **SSH (22)** open. Generated the SSH key pair `key-lab02` and downloaded the private key.

### Phase 3 — Deploy the Database Server
Deployed `vm-db-01` (Ubuntu 20.04) into `snet-db`. The **critical step** here was setting **Public IP = None**, so the database server has no direct path from the internet and exists only on the private network.

### Phase 4 — Validate Connectivity (The "Jump")
Connected to `vm-web-01` over SSH using its public IP, then pinged the database server's private IP (`10.0.2.4`) from inside the web server to confirm the two tiers can communicate privately:

```bash
azureuser@vm-web01:~$ ping 10.0.2.4
```

**Result — successful, zero packet loss:**

```
64 bytes from 10.0.2.4: icmp_seq=82 ttl=64 time=0.761 ms
--- 10.0.2.4 ping statistics ---
82 packets transmitted, 82 received, 0% packet loss, time 81866ms
rtt min/avg/max/mdev = 0.674/2.251/15.321/3.031 ms
```

This confirms the web and database tiers are connected inside the VNet, even though the database has no public-facing access.

### Phase 5 — Configure the Firewall (NSG)
Added an inbound NSG rule on `vm-db-01` to explicitly allow traffic only from the web subnet:

| Setting | Value |
|---|---|
| Source | IP Addresses |
| Source CIDR | `10.0.1.0/24` (web subnet) |
| Destination | Any |
| Destination ports | `*` (or `3306`/`5432` for MySQL/PostgreSQL) |
| Action | Allow |
| Priority | 100 |
| Name | `Allow-Web-Subnet` |

Because the database VM has no public IP, internet traffic was already blocked. This rule makes the internal access policy **explicit** rather than implicit — least-privilege networking.

---

## Troubleshooting & Lessons Learned

Real issues encountered during the lab and how they were resolved:

### 1. `QuotaExceeded` error on VM creation
**Error:**
```
Operation could not be completed as it results in exceeding approved
standardBBasv2Family Cores quota ... Current Limit: 0 (Code: QuotaExceeded)
```
**Cause:** The selected VM size (`Standard B2ats v2`) belongs to a newer burstable family that had a default core quota of **0** in the chosen region.
**Fix:** Switched to a VM size from a family with available quota (the standard `Bs` burstable series, e.g. `Standard_B1s`) in a supported region. Lesson: VM quotas are **per-family and per-region** — a size showing in the picker doesn't guarantee you have quota to deploy it.

### 2. PuTTY couldn't use the `.pem` key
**Symptom:** "Private key file path missing" / unable to authenticate.
**Cause:** PuTTY on Windows doesn't accept Azure's `.pem` private key directly — it requires its own `.ppk` format.
**Fix:** Used **PuTTYgen** to load `key-lab02.pem` and export it as `key-lab02.ppk`, then pointed PuTTY at the `.ppk` under *Connection → SSH → Auth → Credentials*. Logged in as user `azureuser`.

### 3. "Permission denied (publickey)" when running SSH *inside* the web server
**Symptom:**
```
Warning: Identity file key-lab02.pem not accessible: No such file or directory.
azureuser@20.119.99.123: Permission denied (publickey).
```
**Cause:** The `ssh -i key-lab02.pem ...` command from the lab is meant to be run from the **local machine** to connect *into* the web server. It was accidentally re-run from inside the web server — but the `.pem` key only lives on the local laptop, not on the VM, and the target IP was the web server's own public IP.
**Lesson:** Know *where* you are in the chain. The private key stays on your client; you don't copy it onto the VM unless you intentionally want to "jump" from web → db (an advanced step requiring secure key forwarding rather than copying the key).

---

## Key Concepts Demonstrated

- **Network segmentation** using subnets to separate public and private tiers.
- **Defense in depth** — combining "no public IP" with explicit NSG allow rules.
- **The jump box / bastion pattern** for reaching private resources.
- **Least-privilege networking** — only the web subnet can reach the database.
- **Azure quotas** and how family/region limits affect deployments.
- **SSH key management** across Windows (PEM → PPK conversion).

---

## Clean Up

To avoid ongoing charges, all resources were removed by deleting the resource group:

```bash
az group delete --name rg-lab02 --yes --no-wait
```

(Or via the portal: delete the `rg-lab02` resource group.)

---

*Lab completed as part of a hands-on Azure cloud security learning track.*
