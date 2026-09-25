# Metasploitable 2 Recon, Exploitation, and Remediation

## Overview

This lab was performed in my isolated cybersecurity home lab using Kali Linux and a Metasploitable 2 virtual machine.

The purpose of the exercise was to practice the full vulnerability-assessment process:

- Network reconnaissance
- Service enumeration
- Vulnerability research
- Exploitation
- Post-exploitation
- Password auditing
- Remediation
- Verification

> **Disclaimer:** This activity was performed only against systems that I own and intentionally configured as vulnerable for educational purposes.

---

## 1. Initial Reconnaissance

I began by scanning the Metasploitable 2 virtual machine with Nmap.

The initial scan identified **23 open TCP ports**.

This provided a starting point for determining which services were exposed and which ones might contain known vulnerabilities.

### Tools Used

- Kali Linux
- Nmap

---

## 2. Service Enumeration

I performed service and version detection using Nmap:

```bash
nmap -sV <TARGET-IP>
```

This allowed me to identify the software and protocols running on the exposed ports.

One of the services discovered was:

```text
Port: 21/tcp
Service: FTP
Software: vsftpd 2.3.4
```

---

## 3. Vulnerability Research

After identifying the service version, I used SearchSploit to research known vulnerabilities affecting vsftpd 2.3.4.

I discovered that this version is associated with a known backdoor vulnerability.

I also inspected available exploit code to better understand how the vulnerability worked rather than executing an exploit without first reviewing it.

Example:

```bash
searchsploit vsftpd 2.3.4
```

I then reviewed relevant exploit code using SearchSploit's inspection functionality.

---

## 4. Exploitation

Using Metasploit Framework, I configured the exploit for the vulnerable Metasploitable 2 machine.

After configuring the target and listener information, I executed the exploit.

The exploit successfully created a Meterpreter session.

I verified my privilege level using:

```text
getuid
```

The session returned root-level privileges, confirming that the vulnerability had been successfully exploited.

---

## 5. Post-Exploitation

After confirming access, I performed additional post-exploitation testing within the lab environment.

I used Metasploit's Linux password-hash gathering functionality to retrieve password-hash information from the compromised machine.

The resulting data was saved for offline password auditing.

---

## 6. Password Auditing

I used **John the Ripper** to test the retrieved password hashes.

Example commands included:

```bash
john --single hashes.txt
```

and:

```bash
john --show hashes.txt
```

John successfully identified credentials associated with the intentionally vulnerable Metasploitable 2 system.

Because Metasploitable 2 uses intentionally weak/default credentials, this result was expected.

---

## 7. Remediation

After successfully demonstrating the vulnerability, I moved to the defensive portion of the lab.

The vulnerable FTP service was being managed through **xinetd**.

I disabled the vsftpd service so that FTP would no longer listen on TCP port 21.

After making the change, I verified locally that port 21 was no longer listening.

I then returned to Kali Linux and rescanned the target using Nmap.

```bash
nmap -sV -p 21 <TARGET-IP>
```

The rescan confirmed that the FTP service was no longer accessible.

### Real-World Remediation

In a production environment, simply disabling the service may not always be the preferred solution.

Depending on business requirements, remediation could include:

- Removing the vulnerable version of vsftpd
- Upgrading to a supported and secure version
- Disabling FTP entirely if it is unnecessary
- Replacing FTP with a more secure file-transfer method
- Restricting network access using firewall rules
- Verifying remediation with a vulnerability scan

Because my Metasploitable 2 VM is intentionally isolated from the Internet, disabling the vulnerable service was the most appropriate remediation for this lab.

---

## 8. Verification

The final step was to verify that the remediation actually worked.

Verification was performed in two locations:

1. **Metasploitable 2:** Confirmed TCP port 21 was no longer listening.
2. **Kali Linux:** Performed another Nmap scan and confirmed the FTP service was no longer exposed.

This demonstrated that the remediation successfully removed the vulnerable network service from the attack surface.

---

## What I Learned

This lab helped reinforce the importance of following the complete vulnerability-management lifecycle instead of stopping after exploitation.

The exercise gave me hands-on experience with:

- Network reconnaissance
- Service enumeration
- Vulnerability research
- Reviewing exploit code
- Metasploit Framework
- Meterpreter
- Linux privilege verification
- Password-hash auditing
- John the Ripper
- Service configuration
- Vulnerability remediation
- Post-remediation verification

Most importantly, I practiced both the **offensive and defensive sides** of cybersecurity by identifying a vulnerability, demonstrating its impact, remediating it, and verifying that the remediation was effective.