# HTB Writeups

Hack The Box machine writeups — attack chains, commands, and lessons learned.

## Machines

| Machine | OS | Difficulty | Key Techniques |
|---------|-----|-----------|----------------|
| [Cap](cap.md) | Linux | Very Easy | FTP, PCAP Analysis, Linux Capabilities (cap_setuid) |
| [Dancing](Dancing.md) | Windows | Very Easy | SMB Enumeration, Anonymous Share Access |
| [Redeemer](Redeemer.md) | Linux | Very Easy | Redis Enumeration, In-Memory Key-Value Store |
| [Appointment](Appointment.md) | Linux | Very Easy | SQL Injection Authentication Bypass |
| [Sequel](Sequel.md) | Linux | Very Easy | MySQL Anonymous Root Login, Database Enumeration |
| [TwoMillion](TwoMillion.md) | Linux | Easy | API Enumeration, Broken Access Control, Command Injection, CVE-2023-0386 OverlayFS |
| [Connected](Connected.md) | Linux | Easy | FreePBX SQLi + File Upload CVE Chain, incron + DAHDI PrivEsc |
| [Enigma](Enigma.md) | Linux | Easy | NFS, Roundcube, OpenSTAManager CVE, OliveTin Command Injection, Chisel |
| [Touch](Touch.md) | Linux | Medium | Kiosk Escape, ONNX Runtime Exploitation |
| [Management](Management.md) | Linux | Medium | OpenAM CVE, GLPI DB, XChaCha20 Decryption, sudo rdiff-backup |
| [Cohort](Cohort.md) | Linux | Easy | SSRF Bypass (127.1), Internal Service Discovery, Marimo CVE-2026-39987, PackageKit TOCTOU CVE-2026-41651 |
| [Hackviser ZX305-SC0-004](Hackviser-ZX305-SC0-004.md) | Windows (AD) | Lab | SMB/AD Enumeration, AS-REP Roasting, DCSync, Pass-the-Hash |

## About

Writeups from my OSCP preparation and cybersecurity studies.  
Each writeup includes the full attack chain, commands used, and key takeaways.
