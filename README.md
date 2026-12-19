# Cybersecurity Projects

A collection of hands-on cybersecurity learning — TryHackMe room writeups, pentest lab reports, and small Python security tools, built while working toward a career in cybersecurity.

**Background:** B.Tech CSE student, self-taught in security through TryHackMe rooms, Metasploitable2 labs, and the PortSwigger Web Security Academy. Focused on building real, independently-solved offensive security skills rather than just following along with tutorials.

---

## TryHackMe Writeups

| Room | Key Techniques | Writeup |
|---|---|---|
| Kenobi | NFS misconfiguration, ProFTPD `mod_copy` exploit, SUID binary abuse, PATH variable hijacking | [View](./thm-kenobi-writeup) |
| Mr Robot | WordPress enumeration, Hydra brute-force, Theme Editor RCE, hash cracking, SUID `nmap` privesc | [View](./thm-mr-robot-writeup) |
| Pickle Rick | Web enumeration, command injection filter bypass, `sudo` privilege abuse | [View](./thm-pickle-rick-writeup) |
| Blue (EternalBlue) | MS17-010 exploitation via Metasploit, Windows SMB RCE | [View](./thm-blue-eternalblue-writeup) |
| Basic Pentesting | Service enumeration, brute-forcing, privilege escalation fundamentals | [View](./thm-basic-pentesting-writeup) |

## Lab Reports

| Lab | Focus | Report |
|---|---|---|
| Metasploitable2 Pentest | Full vulnerability assessment and first root shell | [View](./metasploitable2-pentest) |
| John the Ripper on Metasploitable2 | Password hash cracking methodology | [View](./john-the-ripper-metasploitable2) |

## Web Application Security

| Topic | Focus | Writeup |
|---|---|---|
| Blind SQL Injection (Burp Suite) | PortSwigger Web Security Academy lab | [View](./web-app-hacking) |

## Python Security Tools

Small tools built to practice applying security concepts in code (separate from the pentest writeups above):

| Tool | Description | Status |
|---|---|---|
| Password Strength Checker | Evaluates password security and gives recommendations | Completed |
| Caesar Cipher | Encryption/decryption tool using the Caesar cipher | Completed |
| Port Scanner | Scans open ports on a target system using sockets | Completed |
| Network Monitor | Real-time network traffic monitoring and analysis | In Development |

See [`/projects`](./projects) for source code and [`project-tracker.py`](./project-tracker.py) for the script that auto-generates the project status report.

---

## Skills Demonstrated

- Linux & networking fundamentals (recon, enumeration, service exploitation)
- Web application vulnerabilities (SQLi, command injection, broken auth)
- Privilege escalation techniques (SUID abuse, PATH hijacking, sudo misconfiguration, kernel exploits)
- Password attacks (brute-forcing with Hydra, hash cracking with John the Ripper)
- Python scripting for security tooling

## What's Next

Currently working through additional TryHackMe rooms (Agent Sudo, OWASP Top 10) and building toward a Security+ or eJPT certification.
