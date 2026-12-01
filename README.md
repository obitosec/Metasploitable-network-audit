# 🛡️ Virtual Network Security Audit & Cleartext Traffic Analysis

## 📌 Executive Summary

This project is an internal network security audit performed in an isolated virtual lab on VMware Fusion. Using **Kali Linux** as the auditor host and **Metasploitable 2** as the target, I conducted host discovery, full service enumeration, and real-time packet analysis.

The audit identified multiple critical vulnerabilities, including legacy unencrypted protocols (Telnet) exposing administrative credentials in cleartext, exposed database services, outdated file-sharing daemons, and an unauthenticated root bindshell.

---

## 📐 Lab Architecture & Host Verification

The environment was deployed on an isolated VMware Fusion private network (`172.16.5.0/24`).

* **Auditor Host (Kali Linux):** `172.16.5.149` (Interface: `eth0`, MAC: `00:0c:29:85:9a:2b`)
* **Target Host (Metasploitable 2):** `172.16.5.148` (Interface: `eth0`, MAC: `00:0c:29:92:9e:87`)
* **Analysis Suite:** Nmap v7.99 & Wireshark v4.x

```text
+-------------------------------------------------------------------------+
|                      VMware Fusion Private Network                      |
|                            (172.16.5.0/24)                              |
|                                                                         |
|  [ Kali Linux (Auditor) ] <-------------------> [ Metasploitable 2 ]    |
|     IP: 172.16.5.149                               IP: 172.16.5.148     |
|   (Running Nmap/Wireshark)                       (Vulnerable Target)    |
+-------------------------------------------------------------------------+
```

### Host Interface Verification

Interface details were pulled from both endpoints before scanning to confirm connectivity.

| Auditor Interface (Kali Linux) | Target Interface (Metasploitable 2) |
| :---: | :---: |
| <img src="images/kali-ip.png" width="300"/> | <img src="images/target-ip.png" width="300"/> |

---

## 🔍 Methodology & Execution

### Phase 1: Subnet Host Discovery (Nmap)

An ICMP/ARP sweep was run from Kali Linux to map active devices on the /24 subnet:

```bash
sudo nmap -sn 172.16.5.149/24
```

**Result:** Discovered the target at `172.16.5.148` with MAC address `00:0C:29:92:9E:87` (VMware OUI).

<img src="images/nmap-sweep.png" width="500"/>

### Phase 2: Detailed Service & Version Enumeration

A full service version scan was run against the target to enumerate running daemons:

```bash
sudo nmap -sV -sC -p- 172.16.5.148
```

<img src="images/nmap-scan.png" width="500"/>

---

## 📊 High-Risk Findings & Vulnerability Inventory

Deep service enumeration on `172.16.5.148` identified multiple unencrypted protocols, legacy daemons, and unauthenticated listeners.

### Service Vulnerability Matrix

| Port / Protocol | Service | Version / Banner | Key Vulnerability & Risk | Severity |
| :--- | :--- | :--- | :--- | :--- |
| **139 / 445** | Samba | `smbd 3.0.20-Debian` | Remote Code Execution via `username map script` (CVE-2007-2447). | **CRITICAL** |
| **1524** | Bindshell | `Metasploitable root shell` | Unauthenticated backdoor listener offering immediate root access over TCP. | **CRITICAL** |
| **23** | Telnet | Linux telnetd | Transmits administrative credentials and session data in unencrypted text. | **HIGH** |
| **512 / 513** | exec / login | `netkit-rsh` / `rlogind` | Obsolete trust protocols vulnerable to cleartext interception and session takeover. | **HIGH** |
| **2121** | FTP | `ProFTPD 1.3.1` | Legacy file transfer service with unpatched command execution flaws. | **HIGH** |
| **3306** | MySQL | `MySQL 5.0.51a-3ubuntu5` | Database daemon listening on a public interface without network access control. | **HIGH** |

---

## 🦈 Proof of Concept: Unencrypted Traffic Capture (Wireshark)

To confirm the risk of legacy management services (Port 23 Telnet), live packets were captured on `eth0` during an active login and inspected in Wireshark.

Filter applied:

```text
tcp.stream eq 3
```

<img src="images/wireshark-stream.png" width="600"/>

**Key Findings:**

* **Cleartext Banner Leakage:** The target disclosed system details (`metasploitable2`, `DISPLAY.kali:0.0`) before authentication.
* **Credential Sniffing:** The username and password (`msfadmin` / `msfadmin`) were transmitted in cleartext ASCII across TCP stream 3.
* **Eavesdropping Risk:** Anyone on the local segment can passively capture session payloads and compromise credentials without brute-forcing.

---

## 🛡️ Recommended Security Mitigations

1. **Disable Unencrypted Protocols:** Decommission Telnet (Port 23) and replace it with SSH (Port 22) using strong key exchange algorithms.
2. **Close Unnecessary Backdoors:** Terminate the root bindshell listener on TCP port 1524.
3. **Patch Outdated Daemons:** Upgrade Samba 3.0.20 and ProFTPD 1.3.1 to supported, patched versions.
4. **Network Access Control:** Restrict MySQL (Port 3306) to loopback (`127.0.0.1`) or enforce strict firewall ACLs.