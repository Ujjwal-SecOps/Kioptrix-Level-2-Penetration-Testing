# Kioptrix Level 2 | Penetration Testing Lab Report

![Status](https://img.shields.io/badge/Status-Completed-success) ![Environment](https://img.shields.io/badge/Environment-Authorized%20Lab-blue)

## Project Overview

This project documents my hands-on assessment of **Kioptrix Level 2**, an intentionally vulnerable Linux virtual machine. I practiced a structured penetration testing workflow: finding the target, enumerating services, testing the web application, obtaining an initial shell, identifying the operating system, researching a local privilege escalation vulnerability, and validating root access.

**Result:** I obtained an initial shell as the `apache` user and later verified root access (`uid=0`) on the target. This report documents a learning lab, not a production system.

> **Scope and ethics:** All activities were carried out in a controlled VMware lab against an intentionally vulnerable training machine. Do not reproduce these tests on systems without authorization.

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

- ARP Scan for host discovery
- Nmap for port and service enumeration
- Web browser for web application testing
- Netcat for reverse shell connection verification
- Linux commands for system enumeration
- SearchSploit for vulnerability research
- Wget, Python HTTP server, and GCC in the isolated lab

## Assessment Walkthrough

### 1. Host Discovery

**What I did:** Used `arp-scan -l` to discover hosts on the virtual lab network.

**What I found:** Identified the target IP `192.168.239.133` and subsequently confirmed its services.

**What I learned:** Accurate host identification establishes the scope for subsequent testing.

![Host discovery](kioptrixlevel2_penetration_testing/01_Host_Discovery.png)

### 2. Network and Service Enumeration

**What I did:** Used Nmap to scan and identify services on the target.

**What I found:** Seven open TCP ports:

| Port | Service / observation |
| --- | --- |
| 22 | OpenSSH 3.9p1 |
| 80 | HTTP, Apache 2.0.52 |
| 111 | RPC / rpcbind |
| 443 | HTTPS, Apache 2.0.52 |
| 631 | IPP / CUPS 1.1 |
| 632 | RPC status |
| 3306 | MySQL (`unauthorized` reported by Nmap) |

**What I learned:** Service versions help prioritize assessment targets. Port 80 exposed a web login page.

![Nmap service enumeration](kioptrixlevel2_penetration_testing/02_Nmap_Service_Enumeration.png)

### 3. SQL Injection and Authentication Testing

**What I did:** Assessed the login form's handling of crafted input.

**What I found:** The test led to access to the **Basic Administrative Web Console**, indicating an authentication bypass in the lab.

**What I learned:** Database queries should be parameterized rather than assembled directly from user input.

![SQL injection test](kioptrixlevel2_penetration_testing/03_SQL_Injection_Testing.png)

![Administrative console after bypass](kioptrixlevel2_penetration_testing/04_SQL_Injection_Success.png)

### 4. Command Injection and Initial Access

**What I did:** Tested the administrative console's ping functionality and unsafe command handling. I prepared a reverse shell and a Netcat listener in the isolated lab.

**What I found:** A connection from the target reached my Kali listener, and `whoami` returned `apache`.

**What I learned:** Unsafe operating-system command execution can lead to unauthorized access. Confirming the actual shell identity is important.

![Reverse shell configuration](kioptrixlevel2_penetration_testing/05_Reverse_Shell_Setup.png)

![Netcat listener preparation](kioptrixlevel2_penetration_testing/06_Netcat_Listener.png)

![Command injection attempt](kioptrixlevel2_penetration_testing/07_Command_Injection_Attempt.png)

![Initial shell as Apache](kioptrixlevel2_penetration_testing/08_Initial_Shell_Access.png)

### 5. System Enumeration

**What I did:** Reviewed the OS release, kernel, architecture, and initial user from the shell.

**What I found:**

```text
CentOS release 4.5 (Final)
Linux kernel: 2.6.9-55.EL
Architecture: i686
Initial user: apache
```

**What I learned:** Understanding the exact target environment helps avoid assumptions during vulnerability research.

![System enumeration](kioptrixlevel2_penetration_testing/09_System_Enumeration.png)

### 6. Vulnerability Research

**What I did:** Used SearchSploit to review CentOS/Linux local privilege escalation candidates. I retrieved the C source for the entry identified as `9545.c`.

**What I found:** The entry referenced **CVE-2009-2692**, associated with `sock_sendpage()` in older Linux kernels. The listing title mentions PPC while this target uses `i686`, so compatibility should not be assumed from search results alone.

**What I learned:** A vulnerability search result is a starting point for investigation, not by itself proof of successful exploitation.

![SearchSploit research](kioptrixlevel2_penetration_testing/10_SearchSploit_Exploit_Research.png)

![Exploit source retrieval](kioptrixlevel2_penetration_testing/11_SearchSploit_Exploit_Retrieval.png)

### 7. File Transfer and Privilege Escalation

**What I did:** Hosted the source from Kali and transferred it to the target. The first transfer failed with a permission error. Downloading from a writable working directory worked, and the source was compiled and tested in the lab.

**What I found:** After the local test, the shell reported `root` and `uid=0(root)`.

**What I learned:** Document troubleshooting and verify privilege changes using independent identity commands.

![HTTP file hosting](kioptrixlevel2_penetration_testing/12_HTTP_Server_Setup.png)

![File transfer and troubleshooting](kioptrixlevel2_penetration_testing/13_Exploit_File_Transfer.png)

### 8. Root Access Verification

**What I did:** Verified the resulting identity and environment from the target shell.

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

**What I found:** Root privileges were verified on the Kioptrix Level 2 virtual machine.

![Root access verified](kioptrixlevel2_penetration_testing/14_Root_Access_Verification.png)

## Summary of Findings

| Finding | Observed impact | Suggested mitigation |
| --- | --- | --- |
| SQL injection in login workflow | Authentication bypass | Parameterized queries and secure validation |
| OS command injection in ping functionality | Command execution and initial shell | Avoid shell invocation using untrusted input and use safer APIs |
| Legacy kernel local privilege escalation | Root access in the lab | Apply vendor security updates and limit local privileges |

These findings describe this intentionally vulnerable lab image, not current production systems.

## Key Lessons

1. **Enumerate first:** Discover the correct host and exposed services.
2. **Verify findings:** Capture evidence for authentication, initial access, and root access separately.
3. **Research compatibility:** Inspect actual OS and kernel details, not only generic exploit titles.
4. **Document setbacks:** Permission issues during transfer were useful troubleshooting practice.
5. **Think defensively:** Explain how to reduce the underlying security risks.

## Repository Files

All 14 images are located in `kioptrixlevel2_penetration_testing/` and linked above with matching names.

## Disclaimer

This report is intended for educational and portfolio purposes. All tests were carried out against an intentionally vulnerable machine in a controlled lab. No unauthorized third-party systems were assessed.
