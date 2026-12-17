---
title: Aftermath Walkthrough - Hacksmarter
date: 2026-12-17 07:46:00 +0530
categories: [Linux]
tags: [Linux, Linux Privilege Escalation, Credential Harvesting]
media_subpath: /assets/img/aftermath-walkthrough/
render_with_liquid: false
---

## We were given with

Two files. Names and password. Both are wordlist files.

![alt text](image-24.png)

## Machine Specific Summary

* [ ] Nmap the Target using rustscan.
* [ ] Enumeration
    * [ ] HTTP web application
        * [ ] Found Roundcube running.
        * [ ] No Credential Found.
        * [ ] No SNMP port was running.
    * [ ] SMTP was running
        * [ ] With the help of smtp-user-enum found 2 users maria and kali, here we used names.txt file provided by the platform.
        * [ ] Password access nowhere to found.
    * [ ] Now we don't know how to find password for both users.
        * [ ] We searched the web and found `cubespraying` repo, that helps decode the password for maria. [CubeSpraying](https://github.com/robotshell/cubeSpraying).
    * [ ] Roundcube
        * [ ] Login as Maria.
        * [ ] Found the first flag.
        * [ ] Enumerated the version 1.5.9.
        * [ ] Found a Public exploit. [Public Exploit](https://github.com/fearsoff-org/CVE-2025-49113).
* [ ] Initial Access
    * [ ] Took access via reverse by using public exploit.
    * [ ] Login as www-data.
        * [ ] `sudo -l` to find apt-get has NOPASSWD right.
        * [ ] Gtfobins to find privilege escalation steps.
* [ ] Root Access
    * [ ] Escate using `apt-get`.
    * [ ] Login as root.
    * [ ] Grab all flags.

## Enumeration
### Nmap Output 
```
# Nmap 7.99 scan initiated Wed Dec 16 19:11:14 2026 as: /usr/lib/nmap/nmap -vvv -p 22,25,80 -sV -v -A -Pn -oN nmap.txt 10.1.52.224
Nmap scan report for 10.1.52.224
Host is up, received user-set (0.23s latency).
Scanned at 2026-12-16 19:11:16 UTC for 28s

PORT   STATE SERVICE REASON         VERSION
22/tcp open  ssh     syn-ack ttl 62 OpenSSH 8.9p1 Ubuntu 3ubuntu0.13 (Ubuntu Linux; protocol 2.0)
| ssh-hostkey: 
|   256 a4:f0:03:80:46:18:04:53:47:2e:bf:8d:c1:9e:66:26 (ECDSA)
| ecdsa-sha2-nistp256 AAAAE2VjZHNhLXNoYTItbmlzdHAyNTYAAAAIbmlzdHAyNTYAAABBBMgbbaMyJEYXgh7IT0kwHZ4vF+bNfXi/Qo6kzc+wldKmAOfdHNrt5kZd5lG51lsL975V0F4R7RVzHDVFJEZeWQk=
|   256 ed:38:36:53:81:bf:c3:15:a2:22:d8:cc:49:3c:63:3d (ED25519)
|_ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIPxf4Ttxig7FRpqQuFy9yStc+ajfdz52dxXC3rUwH2dL
25/tcp open  smtp    syn-ack ttl 62 Postfix smtpd
| ssl-cert: Subject: commonName=kali
| Subject Alternative Name: DNS:kali
| Issuer: commonName=kali
| Public Key type: rsa
| Public Key bits: 2048
| Signature Algorithm: sha256WithRSAEncryption
| Not valid before: 2026-03-02T19:39:52
| Not valid after:  2036-02-28T19:39:52
| MD5:     25b2 9a20 c5a5 6087 df8f 476e b232 39c9
| SHA-1:   3452 1e8f 0af2 ce28 ca99 2a19 2dee 54dc b5aa a673
| SHA-256: 29b8 8b02 a633 cfb9 7523 0e9d 7d94 9b9f 9711 499e efcb 6c58 7a00 b6a8 35d1 1498
| -----BEGIN CERTIFICATE-----
| MIIC6TCCAdGgAwIBAgIUeaW7QnviaqxGa5HvkjnVU+GhQ9IwDQYJKoZIhvcNAQEL
| BQAwDzENMAsGA1UEAwwEa2FsaTAeFw0yNjAzMDIxOTM5NTJaFw0zNjAyMjgxOTM5
| NTJaMA8xDTALBgNVBAMMBGthbGkwggEiMA0GCSqGSIb3DQEBAQUAA4IBDwAwggEK
| AoIBAQCrVQbb6jV/ft5z1U6pFdKJutmgAX1YJeASr5z0ilBFDiRSTgugKAvcmyCt
| uzE0RY6Gzd4xwuZvh3ltmoXKBq11WnD2U5pYQENaPEPeJ7oFfT9+Uad780rXrmR7
| fhNtpDrZjSoshA06uF4xDgI5p2HcWCD5hINmfqbjzq1OBEtW8G3MvZd/snmGOn2v
| QpZ9uj1tUyRT55VvRohdDS+K7szLcrs9iRpqog77+N4aIC8tCZxi1h2oar+GHJR+
| r6N3J85XVyOUzZPPcRdNBtbUuGEedQxGrDY4ZAuSKawWJVOG+1V3uBA1bRAjdJJl
| w6aUpoxkuAAiwkdaSXmzRggkYMKLAgMBAAGjPTA7MAkGA1UdEwQCMAAwDwYDVR0R
| BAgwBoIEa2FsaTAdBgNVHQ4EFgQUBhinmATeQCMbrSPjOEO54MeSTwQwDQYJKoZI
| hvcNAQELBQADggEBAJ+zdoifzuC1RIQGsY3xvQVRzS4FwTQ4IHiyfULomrTVCNoB
| +Lwc0OjBGRZqPdMo/Defbb7x/eSV4X2WXC3b15jhpkY++Y7BXq6In3SKpiAPySCW
| k1bYokHYNb19xjLEZPEjeXGB2zm+ikjOZ2pAufdIfqFFU1vqwlf9b/WEm5g6/p+t
| KZF9k99LMjXo1SYCnlZXiowI6XrEIN2sBZaYcRCeIGa1pHgBxc+WQ2S5Xiy8JPtQ
| cFAFpi/I0cnLsYsF8C0CG5xCWRddbpz6pX0vdujUvF5KGTyCycTPEWtVFbrWi4I3
| bapnWexZWBnOeKdfmSWNgFSQ+/AXhp0vD+SjUqg=
|_-----END CERTIFICATE-----
|_ssl-date: TLS randomness does not represent time
|_smtp-commands: kali, PIPELINING, SIZE 10240000, VRFY, ETRN, STARTTLS, ENHANCEDSTATUSCODES, 8BITMIME, DSN, SMTPUTF8, CHUNKING
80/tcp open  http    syn-ack ttl 62 Apache httpd 2.4.52 ((Ubuntu))
|_http-server-header: Apache/2.4.52 (Ubuntu)
| http-methods: 
|_  Supported Methods: HEAD GET POST OPTIONS
|_http-title: Home
Warning: OSScan results may be unreliable because we could not find at least 1 open and 1 closed port
Device type: general purpose
Running: Linux 4.X
OS CPE: cpe:/o:linux:linux_kernel:4.15
OS details: Linux 4.15
TCP/IP fingerprint:
OS:SCAN(V=7.99%E=4%D=12/16%OT=22%CT=%CU=30885%PV=Y%DS=3%DC=T%G=N%TM=6B22E27
OS:0%P=x86_64-pc-linux-gnu)SEQ(SP=105%GCD=1%ISR=10B%TI=Z%CI=Z%II=I%TS=A)OPS
OS:(O1=M510ST11NW7%O2=M510ST11NW7%O3=M510NNT11NW7%O4=M510ST11NW7%O5=M510ST1
OS:1NW7%O6=M510ST11)WIN(W1=F4B3%W2=F4B3%W3=F4B3%W4=F4B3%W5=F4B3%W6=F4B3)ECN
OS:(R=Y%DF=Y%T=40%W=F507%O=M510NNSNW7%CC=Y%Q=)T1(R=Y%DF=Y%T=40%S=O%A=S+%F=A
OS:S%RD=0%Q=)T2(R=N)T3(R=N)T4(R=Y%DF=Y%T=40%W=0%S=A%A=Z%F=R%O=%RD=0%Q=)T5(R
OS:=Y%DF=Y%T=40%W=0%S=Z%A=S+%F=AR%O=%RD=0%Q=)T6(R=Y%DF=Y%T=40%W=0%S=A%A=Z%F
OS:=R%O=%RD=0%Q=)U1(R=Y%DF=N%T=40%IPL=164%UN=0%RIPL=G%RID=G%RIPCK=G%RUCK=G%
OS:RUD=G)IE(R=Y%DFI=N%T=40%CD=S)

Uptime guess: 37.968 days (since Sun Nov  8 19:57:26 2026)
Network Distance: 3 hops
TCP Sequence Prediction: Difficulty=261 (Good luck!)
IP ID Sequence Generation: All zeros
Service Info: Host:  kali; OS: Linux; CPE: cpe:/o:linux:linux_kernel

TRACEROUTE (using port 22/tcp)
HOP RTT       ADDRESS
1   234.58 ms 10.200.0.1
2   ...
3   235.41 ms 10.1.52.224

Read data files from: /usr/share/nmap
OS and Service detection performed. Please report any incorrect results at https://nmap.org/submit/ .
# Nmap done at Wed Dec 16 19:11:44 2026 -- 1 IP address (1 host up) scanned in 30.44 seconds
```

### HTTP Port 80

![alt text](image.png)

#### Fuzzing

![alt text](image-1.png)

#### Password Brute Forcing (Failed Because CSRF token is implemented)

![alt text](image-2.png)

#### SMTP User Enum to find users.

![alt text](image-3.png)

Two Users Confirmed maria & kali

#### What we have to operate now: 
1. Valid user : maria
2. Passowrd: password.txt file

All the option are triggering a Dictionary Attack approach.

![alt text](image-4.png)

Found Valid Credentials:

![alt text](image-5.png)

### Login as Maria in Roundcube

![alt text](image-6.png)

#### Enumerating Roundcube to initial Access

Found `Roundcube Webmail 1.5.9`

![alt text](image-7.png)

## Intial Access (Login as WWW-Data)

![alt text](image-10.png)

![alt text](image-8.png)

![alt text](image-9.png)

No permission to maria and kali user.

![alt text](image-11.png)

Since we don't have much options left let's try to harvest credentials.

![alt text](image-12.png)

Let's check the if it is a password or a hash.

![alt text](image-13.png)

Ok it is a password.

![alt text](image-14.png)

### Enumerating Maria Password from MySQL DB (Roundcubemail)

![alt text](image-17.png)

![alt text](image-16.png)

![alt text](image-15.png)

Found Hash of maria turns out to be Clent hash, this gives me an idea if the password of maria works here also.

![alt text](image-18.png)

And we got the login as Maria.

![alt text](image-19.png)

Found the First Flag.

![alt text](image-20.png)

Dumb me, classic ragebaiting

![alt text](image-21.png)

## Login as root

![alt text](image-22.png)

## Found all flags

![alt text](image-23.png)