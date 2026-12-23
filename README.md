# Kioptrix Level 2 | Penetration Testing Lab Report

![Status](https://img.shields.io/badge/Status-Completed-success) ![Environment](https://img.shields.io/badge/Environment-Authorized%20Lab-blue)

## Project Overview

This project documents my hands-on assessment of **Kioptrix Level 2**, an intentionally vulnerable Linux virtual machine. I practiced a structured penetration testing workflow: finding the target, enumerating services, testing the web application, obtaining an initial shell, identifying the operating system, researching a local privilege escalation vulnerability, and validating root access.

**Result:** I obtained an initial shell as the `apache` user and later verified root access (`uid=0`) on the target. This is a learning-lab write-up, not an assessment of a production system.

> **Scope and ethics:** All activities were carried out in a controlled VMware lab against an intentionally vulnerable training machine. Do not reproduce these tests on systems without explicit authorization.

## Lab Environment

| Component | Observed configuration |
| --- | --- |
| Attacker machine | Kali Linux |
| Target machine | Kioptrix Level 2 |
| Virtualization | VMware Workstation |
| Kali IP | `192.168.239.128` |
| Target IP | `192.168.239.133` |
| Target OS | CentOS release 4.5 (Final) |
| Target kernel | `2.6.9-55.EL` |
| Architecture | `i686` (32-bit) |
| Initial shell user | `apache` |
| Final verified user | `root` |

## Tools Practiced

- `arp-scan` for host discovery
- Nmap for service discovery and version enumeration
- Web browser for web application testing
- Netcat for observing the reverse shell connection
- Linux commands for system enumeration
- SearchSploit for vulnerability research
- `wget`, Python HTTP server, and GCC during the lab workflow

## Assessment Walkthrough

### 1. Host Discovery

**What I did:** Used `arp-scan -l` from Kali to identify hosts in the lab network.

**What I found:** The target was identified at `192.168.239.133` and subsequently examined with Nmap and the browser.

**What I learned:** Confirming the correct target is the first step before testing services.

![Host discovery](screenshots/01_Host_Discovery.png)

### 2. Network and Service Enumeration

**What I did:** Ran an Nmap service-version scan of observed open ports.

**What I found:** Seven open TCP ports:

| Port | Service / observation |
| --- | --- |
| 22 | SSH, OpenSSH 3.9p1 |
| 80 | HTTP, Apache 2.0.52 |
| 111 | RPC / rpcbind |
| 443 | HTTPS, Apache 2.0.52 |
| 631 | IPP / CUPS 1.1 |
| 632 | RPC status |
| 3306 | MySQL (reported `unauthorized` by Nmap) |

**What I learned:** Service information helps prioritize the next checks. Port 80 exposed a web application login page.

![Nmap service enumeration](screenshots/02_Nmap_Service_Enumeration.png)

### 3. SQL Injection and Authentication Testing

**What I did:** Tested the login form's handling of crafted input within the vulnerable lab application.

**What I found:** The test was followed by access to the **Basic Administrative Web Console**, demonstrating an authentication bypass in this lab session.

**What I learned:** Unsafely constructed database queries can undermine application authentication. Parameterized queries are an important defense.

![SQL injection test](screenshots/03_SQL_Injection_Testing.png)

![Administrative console after bypass](screenshots/04_SQL_Injection_Success.png)

### 4. Ping Functionality and Initial Shell

**What I did:** Checked the administrative console's ping feature, then assessed unsafe command handling. I configured a Netcat listener and tested a reverse shell in the isolated lab.

**What I found:** A normal ping request returned three replies. Later, a connection from the target reached the Kali listener, and `whoami` in the new shell returned `apache`.

**What I learned:** A feature that passes unsanitized user input to the operating system can create command execution risk. A remote shell should be verified by checking its actual identity, not just the connection message.

![Ping functionality](screenshots/05_Ping_Functionality_Test.png)

![Reverse shell configuration](screenshots/06_Reverse_Shell_Setup.png)

![Netcat listener preparation](screenshots/07_Netcat_Listener.png)

![Command injection test](screenshots/08_Command_Injection_Attempt.png)

![Initial shell as Apache](screenshots/09_Initial_Shell_Access.png)

### 5. System Enumeration

**What I did:** Inspected the target's OS release, kernel version, and current user from the initial shell.

**What I found:**

```text
CentOS release 4.5 (Final)
Linux kernel: 2.6.9-55.EL
Architecture: i686
Initial user: apache
```

**What I learned:** Local privilege escalation research depends on the exact kernel build, architecture, and affected configuration, not just the OS name.

![System enumeration](screenshots/10_System_Enumeration.png)

### 6. Vulnerability Research

**What I did:** Used SearchSploit to review possible CentOS/Linux local privilege escalation issues and examined the `9545.c` entry.

**What I found:** The SearchSploit listing associated this source with **CVE-2009-2692**, a Linux kernel `sock_sendpage()` vulnerability. The listing title mentions PPC; the machine was `i686`, so compatibility could not be assumed solely from the search result.

**What I learned:** A matching search result is a research lead, not proof of vulnerability. Architecture, patch state, and tested conditions matter.

![SearchSploit research](screenshots/11_SearchSploit_Exploit_Research.png)

![Retrieving exploit source for lab analysis](screenshots/12_SearchSploit_Exploit_Retrieval.png)

### 7. File Transfer, Privilege Escalation, and Verification

**What I did:** Transferred the source to the target lab environment and compiled it there. An initial download attempt encountered a permissions error; repeating the transfer from a writable working directory succeeded. I then tested the compiled program within the isolated VM.

**What I found:** The shell identity changed from `apache` to `root`. I verified the result with `whoami`, `id`, `hostname`, and `uname -r`.

```text
whoami
root

id
uid=0(root) gid=0(root) groups=48(apache)

hostname
kioptrix.level2

uname -r
2.6.9-55.EL
```

**What I learned:** Record both successful and failed steps. Crucially, privilege escalation should be supported by observed identity output rather than only an exploit's own message.

![File transfer and troubleshooting](screenshots/13_Exploit_File_Transfer.png)

![Root access verification](screenshots/14_Root_Access_Verification.png)

## Summary of Findings

| Finding | Observed impact | Suggested mitigation |
| --- | --- | --- |
| SQL injection in login workflow | Authentication bypass in lab | Parameterized queries, secure error handling, and server-side validation |
| OS command injection in ping functionality | Command execution and shell access in lab | Avoid shell invocation for user input; strict allowlisting and safer APIs |
| Local Linux kernel privilege escalation (CVE-2009-2692 research) | Root privileges obtained in lab | Apply vendor security updates; limit unnecessary local access and privileges |

These findings describe this particular intentionally vulnerable VM; they are not claims about any modern installation.

## Key Lessons

1. **Enumerate first.** Host and service discovery established where to focus.
2. **Verify each outcome.** A login page, a successful connection, and a root shell each need their own evidence.
3. **Research carefully.** OS version and architecture are useful starting points but do not alone establish exploit compatibility.
4. **Document troubleshooting.** The file-permission issue during transfer was part of the learning process.
5. **Explain defensive lessons.** The goal is to understand why weaknesses occur and how they can be reduced.

## Screenshots

The screenshots referenced above should be placed under `screenshots/` in the repository, using the filenames in the image links. I selected **14 distinct evidence images** for the report and omitted a redundant HTTP-server setup image to keep the walkthrough focused.

```text
Kioptrix-Level-2-Penetration-Testing/
├── README.md
└── screenshots/
    ├── 01_Host_Discovery.png
    ├── 02_Nmap_Service_Enumeration.png
    ├── 03_SQL_Injection_Testing.png
    ├── 04_SQL_Injection_Success.png
    ├── 05_Ping_Functionality_Test.png
    ├── 06_Reverse_Shell_Setup.png
    ├── 07_Netcat_Listener.png
    ├── 08_Command_Injection_Attempt.png
    ├── 09_Initial_Shell_Access.png
    ├── 10_System_Enumeration.png
    ├── 11_SearchSploit_Exploit_Research.png
    ├── 12_SearchSploit_Exploit_Retrieval.png
    ├── 13_Exploit_File_Transfer.png
    └── 14_Root_Access_Verification.png
```

## Disclaimer

This report is intended for education and portfolio documentation. Testing was performed only against an intentionally vulnerable Kioptrix Level 2 machine inside a controlled virtual lab. No unauthorized third-party systems were assessed.
