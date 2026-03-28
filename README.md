# Network Security Design – Cisco Packet Tracer Lab
### Student ID: 2416509 | University Cybersecurity Lab

![Packet Tracer](https://img.shields.io/badge/Cisco-Packet%20Tracer-1BA0D7?style=flat-square&logo=cisco&logoColor=white)
![Security](https://img.shields.io/badge/Security-SSH%20%7C%20Port%20Security%20%7C%20Hardening-green?style=flat-square)
![Status](https://img.shields.io/badge/Status-Complete-brightgreen?style=flat-square)
![Course](https://img.shields.io/badge/Course-Cisco%20NetAcad-orange?style=flat-square)

---

## Table of Contents

1. [Overview](#overview)
2. [Architecture](#architecture)
3. [Network Topology](#network-topology)
4. [IP Addressing Table](#ip-addressing-table)
5. [Security Features Implemented](#security-features-implemented)
6. [Configuration Highlights](#configuration-highlights)
7. [Screenshots](#screenshots)
8. [How to Run in Packet Tracer](#how-to-run-in-packet-tracer)
9. [Security Considerations (DevSecOps)](#security-considerations-devsecops)
10. [Future Improvements](#future-improvements)
11. [Learning Outcomes](#learning-outcomes)
12. [References](#references)
13. [Author](#author)

---

## Overview

This project implements a **hardened small-office network** using Cisco Packet Tracer as part of the university cybersecurity curriculum (Cisco Networking Academy – *Getting Started with Cisco Packet Tracer*).

The lab demonstrates the application of **industry-standard security configurations** on a Cisco router and managed switch, including SSH-only remote access, brute-force login protection, port security, and administrative hardening — covering key concepts from the **NIST Cybersecurity Framework** and **CIS Benchmarks for Cisco IOS**.

**Key achievements:**
- Full end-to-end connectivity verified with successful ICMP ping tests
- All remote management traffic encrypted via SSHv2 (Telnet completely disabled)
- All unused router interfaces and switch ports administratively shut down
- Sticky port security deployed on active access ports
- Password encryption and minimum-length enforcement applied to all devices

---

## Architecture

```
┌─────────────────────────────────────────────────┐
│              192.168.1.0 / 24                   │
│                                                 │
│   ┌──────────┐    Fa0/1     ┌──────────┐        │
│   │ Router   │◄────────────►│ Switch   │        │
│   │   R1     │  G0/0        │   S1     │        │
│   │192.168.1.1│             │192.168.1.11│       │
│   └──────────┘             └─────┬────┘        │
│       G0/1                  Fa0/2│              │
│     (disabled)          (disabled│..Fa0/24)     │
│                                  │Fa0/1         │
│                            ┌─────▼────┐        │
│                            │   PC1    │        │
│                            │192.168.1.3│        │
│                            └──────────┘        │
└─────────────────────────────────────────────────┘
```

The topology follows a **star-bus hybrid** model standard in small enterprise environments:

| Component | Role |
|-----------|------|
| **R1** | Default gateway, LAN edge router, SSH management endpoint |
| **S1** | Layer 2 access switch, VLAN management, port security enforcer |
| **PC1** | End-user workstation, connectivity test source |

---

## Network Topology

![Network Topology](screenshots/Screenshot%202026-03-28%20155649.png)

> Full topology diagram showing R1, S1, and PC1 interconnected in Cisco Packet Tracer.

![Connectivity Test](screenshots/Screenshot%202026-03-28%20161217.png)

> Successful ping from PC1 → R1 (192.168.1.1) and PC1 → S1 (192.168.1.11), confirming end-to-end reachability.

---

## IP Addressing Table

| Device | Interface | IP Address | Subnet Mask | Default Gateway |
|--------|-----------|------------|-------------|-----------------|
| Router R1 | GigabitEthernet0/0 | 192.168.1.1 | 255.255.255.0 | N/A |
| Router R1 | GigabitEthernet0/1 | N/A | N/A | N/A (disabled) |
| Switch S1 | VLAN 1 (Management) | 192.168.1.11 | 255.255.255.0 | 192.168.1.1 |
| PC1 | NIC | 192.168.1.3 | 255.255.255.0 | 192.168.1.1 |

---

## Security Features Implemented

### Router R1

| Security Control | Command / Feature | CIS Benchmark Reference |
|------------------|-------------------|------------------------|
| Encrypted privileged access | `enable secret` (MD5) | CIS Cisco IOS 1.1.1 |
| Password encryption | `service password-encryption` | CIS Cisco IOS 1.1.4 |
| Minimum password length | `security passwords min-length 12` | CIS Cisco IOS 1.1.2 |
| Local user account + privilege | `username admin privilege 15 secret` | CIS Cisco IOS 1.2.1 |
| SSH v2 only (Telnet disabled) | `transport input ssh` + `ip ssh version 2` | CIS Cisco IOS 2.2.1 |
| 2048-bit RSA key | `crypto key generate rsa modulus 2048` | NIST SP 800-131A |
| Brute-force protection | `login block-for 120 attempts 3 within 60` | CIS Cisco IOS 1.4.1 |
| Idle session timeout | `exec-timeout 5 0` (console + VTY) | CIS Cisco IOS 1.3.1 |
| Legal warning banner | `banner motd` | CIS Cisco IOS 1.5.1 |
| Unused interfaces shutdown | `interface g0/1 → shutdown` | CIS Cisco IOS 3.1.1 |
| DNS lookup disabled | `no ip domain-lookup` | Best Practice |

### Switch S1

| Security Control | Command / Feature | Rationale |
|------------------|-------------------|-----------|
| Encrypted privileged access | `enable secret` (MD5) | Prevent credential exposure |
| Password encryption | `service password-encryption` | Obfuscate Type-0 passwords |
| SSH v2 only | `transport input ssh` | Eliminate cleartext management |
| Local authentication | `login local` | Centralised credential control |
| Idle session timeout | `exec-timeout 5 0` | Prevent unattended sessions |
| Unused ports shutdown | `interface range fa0/2-24 → shutdown` | Reduce physical attack surface |
| Port security (sticky MAC) | `switchport port-security mac-address sticky` | Prevent MAC flooding / rogue devices |
| Port security violation | `violation shutdown` | Automatic port isolation on breach |
| DTP disabled | `switchport nonegotiate` | Prevent VLAN hopping attacks |
| Management VLAN interface | `interface vlan 1` | Dedicated management plane |
| Default gateway configured | `ip default-gateway 192.168.1.1` | Out-of-band management routing |

---

## Configuration Highlights

### Router R1 – SSH & Login Hardening

```ios
! Enforce SSHv2 with 2048-bit RSA
ip domain-name securelab.local
crypto key generate rsa modulus 2048
ip ssh version 2
ip ssh time-out 60
ip ssh authentication-retries 3

! Block logins for 2 minutes after 3 failures in 60 seconds
login block-for 120 attempts 3 within 60

! VTY lines: SSH only, local auth, 5-minute timeout
line vty 0 15
 transport input ssh
 login local
 exec-timeout 5 0
exit
```

### Switch S1 – Port Security

```ios
! Active port: sticky MAC, max 1 device, shutdown on violation
interface FastEthernet0/1
 switchport mode access
 switchport port-security
 switchport port-security maximum 1
 switchport port-security violation shutdown
 switchport port-security mac-address sticky
 switchport nonegotiate
exit

! Bulk-disable all unused ports
interface range FastEthernet0/2 - 24
 shutdown
exit
```

> See [`configs/router_config.txt`](configs/router_config.txt) and [`configs/switch_config.txt`](configs/switch_config.txt) for the fully commented production-grade configurations.

---

## Screenshots

| # | Screenshot | Description |
|---|-----------|-------------|
| 1 | ![Topology](screenshots/Screenshot%202026-03-28%20155649.png) | Packet Tracer network topology |
| 2 | ![Router Config](screenshots/Screenshot%202026-03-28%20155706.png) | Router R1 running configuration |
| 3 | ![Switch Config](screenshots/Screenshot%202026-03-28%20160208.png) | Switch S1 security configuration |
| 4 | ![Ping Test 1](screenshots/Screenshot%202026-03-28%20161142.png) | Connectivity verification – ping output |
| 5 | ![Ping Test 2](screenshots/Screenshot%202026-03-28%20161217.png) | Full ping results PC1 → R1 and S1 |

---

## How to Run in Packet Tracer

### Prerequisites
- Cisco Packet Tracer 8.x or later (free via [Cisco NetAcad](https://www.netacad.com))
- Basic knowledge of Cisco IOS CLI

### Steps

1. **Open the lab file**
   ```
   File → Open → 2416509_secure_network_design.pkz
   ```

2. **Verify the topology** matches: R1 ↔ S1 ↔ PC1

3. **Enter device CLIs** by clicking each device → CLI tab

4. **Apply configurations** from `configs/router_config.txt` and `configs/switch_config.txt`
   - Copy each block into the respective device CLI
   - Confirm RSA key generation when prompted

5. **Configure PC1 IP settings**
   - Click PC1 → Desktop → IP Configuration
   - IP: `192.168.1.3` | Mask: `255.255.255.0` | Gateway: `192.168.1.1`

6. **Test connectivity**
   ```
   PC1 > Desktop > Command Prompt
   ping 192.168.1.1   (Router R1)
   ping 192.168.1.11  (Switch S1)
   ```
   Expected: `Reply from 192.168.1.1: bytes=32 time<1ms TTL=255`

7. **Verify SSH** (from PC1's terminal or another device):
   ```
   ssh -l admin 192.168.1.1
   ssh -l admin 192.168.1.11
   ```

8. **Save configurations** on all devices:
   ```
   R1# write memory
   S1# write memory
   ```

---

## Security Considerations (DevSecOps)

This section documents the **threat model** addressed by each control, bridging the gap between lab configuration and real-world DevSecOps practice.

### Threat Model

| Threat | Attack Vector | Mitigating Control |
|--------|--------------|-------------------|
| Credential theft | Cleartext Telnet interception | SSH v2 mandatory (`transport input ssh`) |
| Brute-force login | Automated password guessing | `login block-for` rate limiting |
| Unauthorised physical access | Unattended console session | `exec-timeout 5 0` |
| Rogue device insertion | Open switch port | Port security + unused port shutdown |
| VLAN hopping | DTP trunk negotiation | `switchport nonegotiate` |
| MAC flooding (CAM overflow) | Sending thousands of spoofed MACs | Port security max 1 + violation shutdown |
| Password exposure | Plaintext `show run` output | `service password-encryption` + MD5 secrets |
| Unauthorised remote access | No banner / legal warning | MOTD banner – legal deterrent |
| Weak encryption | RSA < 2048 bit | `crypto key generate rsa modulus 2048` |
| Unused interface exploit | Active but unmonitored interfaces | `shutdown` on all unused ports |

### OWASP / NIST Alignment

- **NIST CSF** — Protect (PR.AC, PR.PT): Access control, protective technology
- **NIST SP 800-53** — AC-17 (Remote Access), IA-5 (Authenticator Management), SC-8 (Transmission Confidentiality)
- **CIS Cisco IOS Benchmark** — Sections 1 (Authentication), 2 (Access), 3 (Interfaces)

---

## Future Improvements

The following enhancements would be implemented in a production or advanced lab environment:

| Priority | Improvement | Benefit |
|----------|-------------|---------|
| High | Replace VLAN 1 management with a dedicated VLAN (e.g., VLAN 99) | VLAN 1 is the default; attackers target it first |
| High | Deploy AAA with RADIUS/TACACS+ server | Centralised authentication, accounting trail |
| High | Configure NTP for synchronised timestamping | Accurate forensic log correlation |
| Medium | Enable SNMP v3 (auth + priv) for monitoring | Secure network management; v1/v2c are cleartext |
| Medium | Implement ACLs to restrict VTY access by IP | Only known management hosts can SSH in |
| Medium | Configure syslog to a remote syslog server | Centralised, tamper-resistant audit logs |
| Medium | Deploy DHCP snooping + Dynamic ARP Inspection | Prevent ARP poisoning / MITM on LAN |
| Low | CDP/LLDP disabled on external-facing interfaces | Reduces network topology information disclosure |
| Low | Upgrade to Cisco ISE for 802.1X port authentication | User/device identity before network access |
| Low | Automate config deployment with Ansible + Netmiko | Infrastructure as Code, repeatable hardening |

---

## Learning Outcomes

Upon completing this project, the following competencies were demonstrated:

- [x] **Network design** – Logical topology planning with correct IP addressing
- [x] **IOS CLI proficiency** – Router and switch configuration using Cisco IOS commands
- [x] **Authentication hardening** – Enable secrets, local users, encrypted passwords
- [x] **Secure remote access** – SSHv2 replacing Telnet entirely
- [x] **Access control** – VTY line restrictions, login rate limiting
- [x] **Physical security** – Unused port shutdown, port security with sticky MAC
- [x] **Layer 2 security** – DTP disable, VLAN management interface
- [x] **Security documentation** – Threat modelling, control mapping to NIST/CIS
- [x] **Verification methodology** – CLI verification commands and ping testing

---

## References

| Resource | URL |
|----------|-----|
| Cisco NetAcad – Getting Started with Packet Tracer | https://www.netacad.com/courses/getting-started-cisco-packet-tracer |
| CIS Benchmarks for Cisco IOS | https://www.cisecurity.org/benchmark/cisco |
| NIST SP 800-53 Rev 5 – Security Controls | https://csrc.nist.gov/publications/detail/sp/800-53/rev-5/final |
| NIST SP 800-131A – Transitioning Cryptographic Algorithms | https://csrc.nist.gov/publications/detail/sp/800-131a/rev-2/final |
| Cisco IOS Security Configuration Guide | https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/security |

---

## Author

**Baffoe**
Student ID: `2416509`
Course: Cisco Networking Academy – Network Security Design
Academic Year: 2025–2026

> *"Security is not a product, but a process."* — Bruce Schneier

---

<div align="center">

**[View Configs](configs/)** · **[View Screenshots](screenshots/)** · **[View Report](report/)**

*Network Security Design Lab – Student Project 2416509*

</div>
