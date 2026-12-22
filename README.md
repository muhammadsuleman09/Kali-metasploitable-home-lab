# Kali Linux + Metasploitable 2 Home Lab

A hands-on offensive security exercise: setting up an isolated penetration testing lab, performing reconnaissance, and exploiting a known vulnerability to gain root access on a deliberately vulnerable target machine.

## Objective

Build a safe, isolated environment to practice the full penetration testing workflow — reconnaissance, vulnerability identification, exploitation, and post-exploitation — using industry-standard tools (Nmap, Metasploit) against a legally safe target (Metasploitable 2, a VM built specifically for this purpose).

## Lab Architecture

| Machine | Role | IP Address |
|---|---|---|
| Kali Linux | Attacker | 10.0.2.15 |
| Metasploitable 2 | Target (vulnerable) | 10.0.2.50 |
| VirtualBox NAT Network ("Labnet") | Gateway | 10.0.2.1 |

Both VMs run in VirtualBox on an isolated NAT Network, meaning they can communicate with each other but have no exposure to the real internet or home network — a safe sandbox for offensive security practice.

## Setup Challenges & Troubleshooting

Standing up this lab wasn't just "click next" — a few real issues came up along the way, which were good practice in their own right:

- **Metasploitable boot failures**: Initial VM boot failed due to UEFI/Secure Boot incompatibility with the older OS image. Fixed by disabling EFI and Secure Boot, and enabling PAE/NX in VM settings.
- **IP address conflict**: Metasploitable's DHCP-assigned IP (`10.0.2.3`) collided with VirtualBox's own internal DNS service, which uses the same address by default. This caused inconsistent `nmap` scan results — the same IP would return different MAC addresses between scans.
  - **Diagnosis**: Ran `sudo nmap -sn 10.0.2.0/24` repeatedly and noticed the MAC address at `10.0.2.3` changing between scans.
  - **Temporary fix**: Manually reassigned Metasploitable's IP with `ifconfig`, but this reverted automatically whenever the DHCP client renewed its lease.
  - **Permanent fix**: Edited `/etc/network/interfaces` to assign a static IP (`10.0.2.50`) at the configuration-file level, then restarted networking with `sudo /etc/init.d/networking restart`. This held permanently.

## Reconnaissance

### Host Discovery
Identified 5 live hosts on the network, including both Kali (`10.0.2.15`) and Metasploitable (`10.0.2.50`), confirmed via distinct MAC addresses once the IP conflict was resolved.

### Service & Version Detection
Revealed numerous open ports and outdated/vulnerable services, including:

| Port | Service | Version |
|---|---|---|
| 21 | ftp | **vsftpd 2.3.4** (known backdoor) |
| 23 | telnet | Linux telnetd (plaintext credentials) |
| 445/139 | netbios-ssn | Samba smbd 3.X (outdated) |
| 1524 | bindshell | Metasploitable root shell |
| 3306 | mysql | MySQL 5.0.51a |
| 6667 | irc | UnrealIRCd (known backdoor) |

The standout finding: **vsftpd 2.3.4**, which has a publicly known backdoor vulnerability (CVE-2011-2523).

## Exploitation

Using the Metasploit Framework to exploit the vsftpd backdoor:

**Result:**

A Meterpreter session opened immediately — full remote access gained with zero credentials, purely by exploiting the vulnerable service.

## Post-Exploitation

Verified the level of access gained:

Confirmed **root-level access** — the highest possible privilege on a Linux system — obtained directly from an unauthenticated network service, with no password guessing or social engineering involved.

## Key Takeaways

- A single outdated, vulnerable service was enough to compromise an entire machine at the highest privilege level — this is why patch management and version control matter so much in real security operations.
- Real engagements rarely go as smoothly as a guide suggests — the IP conflict here is a good example of a real-world networking issue that required independent diagnosis and a proper fix, not just following a script.
- This exercise mirrors the exact workflow used by professional penetration testers: **recon → vulnerability identification → exploitation → post-exploitation** — just applied here to a legal, intentionally vulnerable practice target.

## Disclaimer

This exercise was performed entirely within an isolated, private virtual lab environment using Metasploitable 2 — a tool intentionally distributed by Rapid7 for security training and research. No real-world systems were accessed or affected.
