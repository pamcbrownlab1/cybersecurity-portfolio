# Network Reconnaissance with Nmap

## 1. Project Overview

This project documents a network reconnaissance exercise performed in an isolated virtual lab environment.

The objective was to identify active services, open ports, and service versions on a deliberately vulnerable Linux machine.

## 2. Lab Environment

| Component | Configuration |
|---|---|
| Attacker machine | Kali Linux |
| Target machine | Metasploitable 2 |
| Virtualization | Oracle VirtualBox |
| Network mode | Host-Only |
| Target IP | 192.168.56.101 |
| Attacker IP | 192.168.56.102 |

All tests were conducted in an isolated environment under my control.

## 3. Tools Used

- Nmap 7.99
- Kali Linux
- Metasploitable 2
- VirtualBox

## 4. Reconnaissance

### Initial port scan

Command:

```bash
nmap -v -T4 -sS -Pn --open 192.168.56.101
```

Command options:

- `-v`: Verbose output.
- `-T4`: Faster scan timing.
- `-sS`: TCP SYN scan.
- `-Pn`: Skip host discovery.
- `--open`: Display open ports.

### Service and version detection

Nmap service detection was used to identify the services and their reported versions.

Examples of identified services included:

| Port | Service | Identified version |
|---|---|---|
| 21 | FTP | vsftpd 2.3.4 |
| 22 | SSH | OpenSSH 4.7p1 |
| 23 | Telnet | telnetd |
| 80 | HTTP | Apache 2.2.8 |
| 139/445 | SMB | Samba 3.0.20 |
| 3306 | MySQL | MySQL 5.0.51a |
| 5432 | PostgreSQL | PostgreSQL 8.3 |
| 6667 | IRC | UnrealIRCd |

### Initial Port Scan — Evidence

The following screenshots show the results of the initial Nmap TCP SYN scan.

**Screenshot 1 — Port discovery**

![Nmap initial scan - part 1](nmap-initial-scan-1.webp.PNG)

**Screenshot 2 — Open ports and services**

![Nmap initial scan - part 2](nmap-initial-scan-2.webp.JPG)

## 5. Findings and Analysis

The scan revealed multiple exposed network services, including legacy protocols and outdated software versions.

Some observations:

- FTP allowed anonymous authentication.
- Telnet was exposed and uses an unencrypted communication protocol.
- SMB was available for further enumeration.
- Several services reported old software versions.

These findings indicate potential security risks and areas requiring further investigation.

**Important:** Service version detection alone does not confirm that a system is vulnerable. Additional validation is necessary.

## 6. Security Recommendations

- Disable unnecessary network services.
- Replace insecure protocols such as Telnet and unencrypted FTP.
- Restrict access to administrative services.
- Keep operating systems and services updated.
- Review authentication and access control policies.
- Monitor exposed services and network activity.

## 7. Learning Outcomes

Through this exercise, I practiced:

- Identifying open TCP ports.
- Understanding TCP SYN scans.
- Detecting service versions.
- Interpreting Nmap output.
- Identifying potential security risks.
- Connecting technical findings to defensive recommendations.

## 8. Conclusion

This exercise demonstrated how network reconnaissance can help identify exposed services and potential security weaknesses.

It also reinforced the importance of service management, secure configurations, and continuous vulnerability assessment.

---

*Environment: Authorized isolated virtual lab. Target: Metasploitable 2.*
