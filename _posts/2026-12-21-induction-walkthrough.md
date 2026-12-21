---
title: Induction Walkthrough
description: "Induction lab walkthrough"
date: 2026-12-21 12:00:00 +0000
categories: [Windows Hacking]
tags: [Web Enumeration, Windows, Credential Harvesting, Password Spraying, Privilege Escalation]
media_subpath: /assets/img/induction-walkthrough/
render_with_liquid: false
---

## Machine Specific Summary Checklist

* [] Nmap the target
* [] Enumeration
    * [] HTTP
        * [] `Homepage`, `Running logs` and `login script` (login page).
    * [] SMB
        * [] There is a share which we have `read` access as a `anonymous` user. Dump all data on local macine.
        * [] Found `user=admin`, `pass=Welcome1!`. But didn't work on the application.
        * [] `app.py` contains MD5 hash, which is uncrackable.
    * [] RDP
        * [] Nothing here, as this is an independent.
* [] Initial Access
    * [] Found LFI on the `Running logs` function.
        * [] Printed `win.ini` file to confirm LFI.
    * [] Found User = Fyodor, becaus esmb share name is very unconventional.
        * [] In the `backup.ps1` file admin password disclosed.
    * [] Login as admin -> Starting my local smbserver using `impacket` and crafted a malicious payload to send data over the victim , so that it runs and gives us Reverse shell as Fyodor user.
* [] Admin Access
    * [] Ran PrivescCheck on the victim machine.
    * [] Found `Privilege Escalation` via DLL Hijacking on `tapisrv`. Enumeration reveal that current user can start/stop the tapisrv.
    * [] Shell as `NtAuthority\Network services`.
        * [] `whoami /all` reveals `SeImpersonatePrivilege` is enabled.
        * [] Exported `Printspoofer` and malicious `.exe` file to the shell.
    * [] Shell as `NtAuthority\System`.

## Enumeration

### Nmap Output

```
# Nmap 7.99 scan initiated Mon Dec 21 09:06:42 2026 as: /usr/lib/nmap/nmap -vvv -p 80,135,139,445,3389,49668,49667 -sV -v -A -Pn -oN nmap.txt 10.0.28.183
Nmap scan report for 10.0.28.183
Host is up, received user-set (0.20s latency).
Scanned at 2026-12-21 09:06:47 UTC for 111s

PORT      STATE SERVICE       REASON          VERSION
80/tcp    open  http          syn-ack ttl 126 Werkzeug httpd 3.1.9 (Python 3.14.8)
|_http-server-header: Werkzeug/3.1.9 Python/3.14.8
| http-methods: 
|_  Supported Methods: HEAD OPTIONS GET
|_http-title: Site doesn't have a title (text/html; charset=utf-8).
135/tcp   open  msrpc         syn-ack ttl 126 Microsoft Windows RPC
139/tcp   open  netbios-ssn   syn-ack ttl 126 Microsoft Windows netbios-ssn
445/tcp   open  microsoft-ds? syn-ack ttl 126
3389/tcp  open  ms-wbt-server syn-ack ttl 126 Microsoft Terminal Services
|_ssl-date: 2026-12-21T09:08:39+00:00; +2s from scanner time.
| ssl-cert: Subject: commonName=WIN-0MTGMLVOBBO
| Issuer: commonName=WIN-0MTGMLVOBBO
| Public Key type: rsa
| Public Key bits: 2048
| Signature Algorithm: sha256WithRSAEncryption
| Not valid before: 2026-10-11T18:31:30
| Not valid after:  2027-04-12T18:31:30
| MD5:     aeac 10ed 6e2a 5176 02e8 64dd 9f14 5a99
| SHA-1:   f325 73e4 a23f 341a 2d3f b8ad 9d06 45e9 23ac 157c
| SHA-256: 330f 1d38 5b67 79ee e2ea 11b2 7634 eeb5 fb59 0e49 6e2c f91b 9be0 a13e d63b dbac
| -----BEGIN CERTIFICATE-----
| MIIC4jCCAcqgAwIBAgIQT1c8wB8U54VIjH3r410kTjANBgkqhkiG9w0BAQsFADAa
| MRgwFgYDVQQDEw9XSU4tME1UR01MVk9CQk8wHhcNMjYxMDExMTgzMTMwWhcNMjcw
| NDEyMTgzMTMwWjAaMRgwFgYDVQQDEw9XSU4tME1UR01MVk9CQk8wggEiMA0GCSqG
| SIb3DQEBAQUAA4IBDwAwggEKAoIBAQCk8O75sF5wybGOGWDt9RCc1XI95FnezEDj
| DbMweGp8BVCi7nW5LGbEKqaoI/OBVtgjbtHttnS7XxwZsgqJDSQegokTTuSeY8yu
| fn8UQZj7iCqc++Y2eOGFvmucM6KkxKg77kb9dCVebe33wrQJsYsx8T3saIZZkn1M
| WBnjjL6RS9kdOy5wkSXeFcDFj8hhnzrgtmXHR/wiMsGamPW//C9mpnsJEuNtFB8W
| /E5b9kcVcdhJf6rybpmu/jzX2imMYmCpza+Oeh4EdoIpufDZZeIDL3T8NJjhzIv/
| jjRUO83IDrquY1WG8/QUfOOxxtMcgwpyrIXMbRqpG/Vhc4e6pmA1AgMBAAGjJDAi
| MBMGA1UdJQQMMAoGCCsGAQUFBwMBMAsGA1UdDwQEAwIEMDANBgkqhkiG9w0BAQsF
| AAOCAQEATJerAF56XTZdYXd943MjbAS14CmubcePucg73fyUDPXkOnJH0U83bZtZ
| p7rLYHwBMJqwHpqP0ATJzg2j78MZbFmTU1zzKFmL5kNDGse3XPpR1WCOq103RZA7
| RPV7eXn4G14dydIdo1/0T18n6E9BRRT4gWAKHCsZE1YPfoPfx6mhatq3uiqtCNxe
| aJq30LhjoUzVsF25hnrGIMqhin8OsHSGezZQWHiIxVjo0eWiz6jV27K4Z/9oUVev
| OJhfgvN8EKcAnbAQAUtYc7dRSRs+3HuaI4Ng2ncgQfuDW24ek/ggkLUiNvOR8P/W
| jOTCrPVla/oOvoZLCLrP729TG/V/ng==
|_-----END CERTIFICATE-----
| rdp-ntlm-info: 
|   Target_Name: WIN-0MTGMLVOBBO
|   NetBIOS_Domain_Name: WIN-0MTGMLVOBBO
|   NetBIOS_Computer_Name: WIN-0MTGMLVOBBO
|   DNS_Domain_Name: WIN-0MTGMLVOBBO
|   DNS_Computer_Name: WIN-0MTGMLVOBBO
|   Product_Version: 10.0.20348
|_  System_Time: 2026-12-21T09:07:57+00:00
49667/tcp open  msrpc         syn-ack ttl 126 Microsoft Windows RPC
49668/tcp open  msrpc         syn-ack ttl 126 Microsoft Windows RPC
Warning: OSScan results may be unreliable because we could not find at least 1 open and 1 closed port
OS fingerprint not ideal because: Missing a closed TCP port so results incomplete
No OS matches for host
TCP/IP fingerprint:
SCAN(V=7.99%E=4%D=12/21%OT=80%CT=%CU=%PV=Y%DS=3%DC=T%G=N%TM=6B28EC96%P=x86_64-pc-linux-gnu)
SEQ(SP=101%GCD=1%ISR=10C%TI=I%TS=A)
SEQ(SP=102%GCD=1%ISR=107%TI=I%TS=A)
OPS(O1=M510NW8ST11%O2=M510NW8ST11%O3=M510NW8NNT11%O4=M510NW8ST11%O5=M510NW8ST11%O6=M510ST11)
WIN(W1=FFFF%W2=FFFF%W3=FFFF%W4=FFFF%W5=FFFF%W6=FFDC)
ECN(R=Y%DF=Y%TG=80%W=FFFF%O=M510NW8NNS%CC=Y%Q=)
T1(R=Y%DF=Y%TG=80%S=O%A=S+%F=AS%RD=0%Q=)
T2(R=N)
T3(R=N)
T4(R=N)
U1(R=N)
IE(R=N)

Uptime guess: 0.006 days (since Mon Dec 21 09:00:37 2026)
Network Distance: 3 hops
TCP Sequence Prediction: Difficulty=257 (Good luck!)
IP ID Sequence Generation: Incremental
Service Info: OS: Windows; CPE: cpe:/o:microsoft:windows

Host script results:
| smb2-security-mode: 
|   3.1.1: 
|_    Message signing enabled but not required
| p2p-conficker: 
|   Checking for Conficker.C or higher...
|   Check 1 (port 53662/tcp): CLEAN (Timeout)
|   Check 2 (port 3833/tcp): CLEAN (Timeout)
|   Check 3 (port 62686/udp): CLEAN (Timeout)
|   Check 4 (port 54769/udp): CLEAN (Timeout)
|_  0/4 checks are positive: Host is CLEAN or ports are blocked
| smb2-time: 
|   date: 2026-12-21T09:08:01
|_  start_date: N/A
|_clock-skew: mean: 0s, deviation: 1s, median: -1s

TRACEROUTE (using port 139/tcp)
HOP RTT       ADDRESS
1   196.92 ms 10.200.0.1
2   ...
3   199.98 ms 10.0.28.183

Read data files from: /usr/share/nmap
OS and Service detection performed. Please report any incorrect results at https://nmap.org/submit/ .
# Nmap done at Mon Dec 21 09:08:38 2026 -- 1 IP address (1 host up) scanned in 116.36 seconds
```
#### HTTP Enumeration

Homepage - `http://10.0.28.183/`

![alt text](image.png)

Logs Page - `http://10.0.28.183/logs?file=app.log`

![alt text](image-1.png)

Login Page - `http://10.0.28.183/login`

* [] Here SQL injection and any other auth bypass gailed

![alt text](image-2.png)

#### SMB Enumeration

Very unconventional name for a SMB share. READ access so no luck trying NTLM relay attack here. 

```
nxc smb 10.0.28.183 -u 'Guest' -p '' --shares
```

![alt text](image-3.png)

Accessing the share via smbclient and dumping it our local system.

```
smbclient //10.0.28.183/fyodor_documents_backup
```

![alt text](image-4.png)

#### RDP ENumeration (Found Nothing)

![alt text](image-5.png)

## Initial Access

### Analyzing Exfilterated Data.

#### Found Possible Working credentials.

![alt text](image-6.png)

#### Didn't work

![alt text](image-7.png)

#### Found MD5 hash - this might be a probable password to continue.

![alt text](image-8.png)

#### Didn't work

![alt text](image-9.png)

### We might have found possible LFI.

![alt text](image-10.png)

#### Let's try execute our payload here.

![alt text](image-11.png)

#### Since we know it is a windows lab, we try to print content on `win.ini` which is located on `C:\Windows\win.ini`.

And here we have it. LFI was successful.

![alt text](image-12.png)

### Ok but this is my DEAD END because i don't know what to search for because i don't know which user has the app.py file, we can try looking in inetpub.

Didn't work

![alt text](image-13.png)

#### Let's analyze the smb share name - `fyodor_documents_backup`.

Can it be like this:

`fyodor` = `user` directory in `windows`
`documents` = directory
`backup` = in the `documents` there is a folder named backup where the `backup.ps1` will be running.

Lets create out own probability.

`C:\Users\Fyodor\Documents\backup\backup.ps1` - Failed
or
`C:\Users\Fyodor\Documents\backup.ps1` - Worked

![alt text](image-14.png)

![alt text](image-15.png)

### Logged in as admin to run script.

![alt text](image-16.png)

#### Let's run our malicous .ps1 file.

Create our malicous payload in .ps1 file as this will run .ps1 file.

![alt text](image-18.png)

![alt text](image-17.png)

Now we will start our Penelope reciever.

![alt text](image-19.png)

### Shell as fyodor.

![alt text](image-20.png)

![alt text](image-21.png)

## Privilege Escalation to Administrator Access

#### Ran Privesccheck on the system

![alt text](image-22.png)

![alt text](image-25.png)

![alt text](image-24.png)

#### Privilege Escalation

![alt text](image-23.png)

![alt text](image-26.png)

![alt text](image-28.png)

![alt text](image-27.png)

![alt text](image-29.png)

![alt text](image-31.png)

![alt text](image-30.png)

![alt text](image-33.png)

![alt text](image-32.png)

![alt text](image-34.png)

#### `nt authority\network service` to `nt authority\system`

`SeImpersonatePrivilege` Enabled

![alt text](image-35.png)

Escalating to Nt Authority\system

![alt text](image-37.png)

![alt text](image-36.png)

Crafting malicious payload for Printspoofer to run and provide us the reverse shell.

![alt text](image-38.png)

![alt text](image-39.png)

Starting Penelope on port 4445

![alt text](image-40.png)

![alt text](image-41.png)

Shell as `Nt.Authority\system`

![alt text](image-42.png)

![alt text](image-43.png)
