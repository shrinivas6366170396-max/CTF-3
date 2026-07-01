# CTF 3 Lab Report — WestWild Machine (Boot2Root)

## Overview
This repository/submission contains the lab report for **CTF 3: WestWild Machine**, a Boot2Root penetration testing exercise completed as part of the *Security and Defensive Programming* course.

- **Student:** Shrinivas Gopalkrishna More
- **SRN:** R25DE168
- **Course:** Security and Defensive Programming
- **Program:** MCA, 1st Year, Section D
- **University:** Reva University, Bengaluru
- **Date:** June 25, 2026

## Objective
Gain root-level access on the target machine (**WestWild**), capture all flags placed on the system, and perform basic post-exploitation tasks in a controlled virtual lab environment.

## Environment
| Role | System | IP Address |
|---|---|---|
| Attacker | Kali Linux | — |
| Target | Ubuntu 14.04.6 LTS (WestWild) | 192.168.153.132 |

## Tools Used
- **Nmap** — service/version enumeration
- **smbclient** — SMB share enumeration and file retrieval
- **SSH** — remote shell access
- Standard Linux commands (`find`, `su`, `sudo`, `cat`, `nano`, `useradd`, `userdel`, etc.)

## Methodology
1. **Reconnaissance** — Nmap scan to identify open ports and running services (SSH, HTTP, SMB).
2. **SMB Enumeration** — Anonymous login to the `wave` share; retrieved `FLAG1.txt` and a hint file.
3. **Flag 1 Capture** — Decoded a Base64-encoded flag, which also revealed SSH credentials.
4. **SSH Access** — Logged in as user `wavex` using the discovered credentials.
5. **Privilege Escalation** — Found a world-readable script in a writable directory that leaked credentials for user `aveng`.
6. **Root Access** — Escalated to root via `sudo su` using `aveng`'s credentials; captured `FLAG2.txt`.
7. **Post-Exploitation** — Explored the web root, reviewed system files, and performed basic user management tasks (`useradd`, `passwd`, `userdel`) to demonstrate administrative control.

## Flags Captured
| Flag | Value | Location |
|---|---|---|
| FLAG1 | `Flag1{Welcome_T0_THE-W3ST-W1LD-B0rder}` | SMB share (`wave`) — `FLAG1.txt`, Base64 encoded |
| FLAG2 | `Flag2{WeeeeeeeeeeeellcoOoOom_T0_WestWild}` | `/root/FLAG2.txt` — after privilege escalation |

## Key Vulnerabilities Identified
- Anonymous SMB access exposing sensitive files
- Credentials stored in a world-readable shell script
- Misconfigured sudo permissions allowing full root access
- Weak, predictable passwords

## Conclusion
The WestWild Boot2Root machine was successfully compromised through a straightforward attack chain: SMB enumeration → credential leak → SSH access → lateral movement → privilege escalation to root. The exercise demonstrates core penetration testing methodology, including reconnaissance, service enumeration, credential exploitation, privilege escalation, and post-exploitation.

## Files
- `Shrinivas_Gopalkrishna_More_R25DE168_CTF_3.pdf` — Full lab report with step-by-step screenshots and findings.

## Disclaimer
This exercise was conducted strictly within an isolated, controlled virtual lab environment for educational purposes. The techniques documented here should not be used against systems without explicit authorization.
