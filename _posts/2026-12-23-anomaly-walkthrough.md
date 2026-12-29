---
title: Anomaly Walkthrough
description: "Anomaly lab walkthrough: Anomaly is a Medium-difficulty Active Directory challenge lab on Hack Smarter focused on pivoting from a Linux web server to full domain compromise on an AD environment"
date: 2026-12-26 17:25:00 +0000
categories: [HackSmarter]
tags: [Active Directory, Windows, Linux, Credentials Harvesting, Cloud]
media_subpath: /assets/img/anomaly-walkthrough/
render_with_liquid: false
---

## Machine Specific Checklist

---

## Enumeration
### Nmap Output - 10.1.243.40 (Anomaly-Web)

```
# Nmap 7.993 scan initiated Sat Dec 26 07:33:19 2026 as: /usr/lib/nmap/nmap -vvv -p 22,8080 -4 -sS -sC -oN nmap.txt 10.1.243.40
Nmap scan report for 10.1.243.40
Host is up, received echo-reply ttl 62 (0.26s latency).
Scanned at 2026-12-26 07:33:21 EST for 14s

PORT     STATE SERVICE    REASON
22/tcp   open  ssh        syn-ack ttl 62
| ssh-hostkey: 
|   256 87:54:4d:fd:a6:a9:a0:93:8d:60:69:92:dd:0a:49:b2 (ECDSA)
| ecdsa-sha2-nistp256 AAAAE2VjZHNhLXNoYTItbmlzdHAyNTYAAAAIbmlzdHAyNTYAAABBBBC4Zoj3mrl1Dfs5AEXdDRtw19cPvJvy71+7SdxHb2i/8uqjTtDCzE39jdjJ7owrsIR/F8c//tl5iiO1TQX0QMA=
|   256 3a:2b:2e:42:6d:b5:b0:fe:b4:f9:c8:88:22:fb:ab:34 (ED25519)
|_ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIPLd9rb18RfxLpdNrTIHqt5oM2sy+ZbAiAldwjg96a67
8080/tcp open  http-proxy syn-ack ttl 62
| http-robots.txt: 1 disallowed entry 
|_/
|_http-title: Site doesn't have a title (text/html;charset=utf-8).
| http-methods: 
|_  Supported Methods: HEAD POST OPTIONS

Read data files from: /usr/share/nmap
# Nmap done at Sat Dec 26 07:33:35 2026 -- 1 IP address (1 host up) scanned in 15.89 seconds
```

### HTTP (Found Jenkins Running)

![alt text](image.png)

Default Credentials Worked

![alt text](image-1.png)

![alt text](image-2.png)

Found Jenkin's Version

![alt text](image-3.png)

## Initial Access

![alt text](image-4.png)

![alt text](image-5.png)

![alt text](image-6.png)

![alt text](image-7.png)

### Nmap Output - 10.1.102.101 (Anomaly-DC)

```
# Nmap 7.993 scan initiated Sat Dec 26 07:49:30 2026 as: /usr/lib/nmap/nmap -vvv -p 389,445,464,53,80,88,135,139,593,636,9389,49664,49670,49671,49680,49681,49699,49715,49743,51200 -4 -sS -sC -oN nmap.txt 10.1.102.101
Nmap scan report for 10.1.102.101
Host is up, received echo-reply ttl 126 (0.26s latency).
Scanned at 2026-12-26 07:49:34 EST for 126s

PORT      STATE SERVICE        REASON
53/tcp    open  domain         syn-ack ttl 126
| dns-nsid: 
|_  NSID:  ()
80/tcp    open  http           syn-ack ttl 126
| http-methods: 
|   Supported Methods: OPTIONS TRACE GET HEAD POST
|_  Potentially risky methods: TRACE
|_http-title: IIS Windows Server
88/tcp    open  kerberos-sec   syn-ack ttl 126
135/tcp   open  msrpc          syn-ack ttl 126
139/tcp   open  netbios-ssn    syn-ack ttl 126
389/tcp   open  ldap           syn-ack ttl 126
| ssl-cert: Subject: commonName=Anomaly-DC.anomaly.hsm
| Subject Alternative Name: othername: 1.3.6.1.4.1.311.25.1:<unsupported>, DNS:Anomaly-DC.anomaly.hsm
| Issuer: commonName=anomaly-ANOMALY-DC-CA-2/domainComponent=anomaly
| Public Key type: rsa
| Public Key bits: 2048
| Signature Algorithm: sha256WithRSAEncryption
| Not valid before: 2025-09-21T22:14:26
| Not valid after:  2026-09-21T22:14:26
| MD5:     2fe3 c33e 4416 0677 f09c 3141 7ebc dadb
| SHA-1:   b3a6 bd0d 65f4 b2df 70eb efa4 8743 fe35 41ad 9aaf
| SHA-256: 99ab 3b07 6b16 f90b fbfe 1f34 07c4 766c 05fb a0f1 45b5 3086 e687 7abc a5cb 1463
| -----BEGIN CERTIFICATE-----
| MIIGWjCCBUKgAwIBAgITIQAAAAM9m5XZT2Xc6AAAAAAAAzANBgkqhkiG9w0BAQsF
| ADBQMRMwEQYKCZImiZPyLGQBGRYDaHNtMRcwFQYKCZImiZPyLGQBGRYHYW5vbWFs
| eTEgMB4GA1UEAxMXYW5vbWFseS1BTk9NQUxZLURDLUNBLTIwHhcNMjUwOTIxMjIx
| NDI2WhcNMjYwOTIxMjIxNDI2WjAhMR8wHQYDVQQDExZBbm9tYWx5LURDLmFub21h
| bHkuaHNtMIIBIjANBgkqhkiG9w0BAQEFAAOCAQ8AMIIBCgKCAQEAtCagvgml4j2e
| 5nrfPKR8JZwz5cbfPbSf4QOxbZ6pEnQQVTNTEvwOd9Pc9arSMq5moBShpDALHhyv
| Pdg1nBdz6d9h7RZgqSqVDe9zbxUH067s7ePi+1Lm6VlMsprbdKRMnos2PJImKWTf
| m/SJaMAHS580EwEDH0LywUMVJjBolZulBE2kDcC0bw37AukX1HTc4r1bd5lgjwyu
| oWNcqUVH+mqA8NvNwpDefgJDEsDx9kC0mPx5Q8DokxHYURQuH0FDb5XCetEXTVmo
| qJVaYKbPOrdNuQblIWDEEf+MpEwKhAG8g23hn/jAufy50ahkcUxDjnHvN22PwHs4
| HVlT3n1k0QIDAQABo4IDWjCCA1YwLwYJKwYBBAGCNxQCBCIeIABEAG8AbQBhAGkA
| bgBDAG8AbgB0AHIAbwBsAGwAZQByMB0GA1UdJQQWMBQGCCsGAQUFBwMCBggrBgEF
| BQcDATAOBgNVHQ8BAf8EBAMCBaAweAYJKoZIhvcNAQkPBGswaTAOBggqhkiG9w0D
| AgICAIAwDgYIKoZIhvcNAwQCAgCAMAsGCWCGSAFlAwQBKjALBglghkgBZQMEAS0w
| CwYJYIZIAWUDBAECMAsGCWCGSAFlAwQBBTAHBgUrDgMCBzAKBggqhkiG9w0DBzAd
| BgNVHQ4EFgQU9eyvwJgx/LmwWxXiupvm41Ca3I0wHwYDVR0jBBgwFoAUSxx1utyZ
| SUgBUCc9j7sAqbA80EEwgdgGA1UdHwSB0DCBzTCByqCBx6CBxIaBwWxkYXA6Ly8v
| Q049YW5vbWFseS1BTk9NQUxZLURDLUNBLTIsQ049QW5vbWFseS1EQyxDTj1DRFAs
| Q049UHVibGljJTIwS2V5JTIwU2VydmljZXMsQ049U2VydmljZXMsQ049Q29uZmln
| dXJhdGlvbixEQz1hbm9tYWx5LERDPWhzbT9jZXJ0aWZpY2F0ZVJldm9jYXRpb25M
| aXN0P2Jhc2U/b2JqZWN0Q2xhc3M9Y1JMRGlzdHJpYnV0aW9uUG9pbnQwgckGCCsG
| AQUFBwEBBIG8MIG5MIG2BggrBgEFBQcwAoaBqWxkYXA6Ly8vQ049YW5vbWFseS1B
| Tk9NQUxZLURDLUNBLTIsQ049QUlBLENOPVB1YmxpYyUyMEtleSUyMFNlcnZpY2Vz
| LENOPVNlcnZpY2VzLENOPUNvbmZpZ3VyYXRpb24sREM9YW5vbWFseSxEQz1oc20/
| Y0FDZXJ0aWZpY2F0ZT9iYXNlP29iamVjdENsYXNzPWNlcnRpZmljYXRpb25BdXRo
| b3JpdHkwQgYDVR0RBDswOaAfBgkrBgEEAYI3GQGgEgQQ2h9G/HoggUulVjkhSzV/
| 4oIWQW5vbWFseS1EQy5hbm9tYWx5LmhzbTBPBgkrBgEEAYI3GQIEQjBAoD4GCisG
| AQQBgjcZAgGgMAQuUy0xLTUtMjEtMTQ5Njk2NjM2Mi0zMzIwOTYxMzMzLTQwNDQ5
| MTg5ODAtMTAwMDANBgkqhkiG9w0BAQsFAAOCAQEARRqdwM6Rha2xgQ/N/+JxwJax
| gIceINwSDTIITwNI3QB8k0QX+6oPx3JG9oAoNEVBvEbqMl9ooOTvr5u7bMqAYx44
| Rq5EELmjEJZbQYLKVAZOw60kWPJo8x1gz8nDKYT8l2XTKUjiLabKwZFgtxcDs6Xh
| QZrgx5i8uLHkN1Cpoq7ueDhchHH54oUo+IvpVkBazd5SAzN/7Tk9y5hOAbPDa1w2
| JlhjT7LDe4cONBhTlZlTk8DReJrDpNSmjfV8ooRtm3S8O6d0XTyD5g9J93TRp4yT
| MpdSNV6skrldX8GFNOy6eVbsDWAR/MUUfbTdEzsg4UwV5rk77o6TAElLZZ/0OA==
|_-----END CERTIFICATE-----
|_ssl-date: 2026-12-26T12:50:16+00:00; -1s from scanner time.
445/tcp   open  microsoft-ds   syn-ack ttl 126
464/tcp   open  kpasswd5       syn-ack ttl 126
593/tcp   open  http-rpc-epmap syn-ack ttl 126
636/tcp   open  ldapssl        syn-ack ttl 126
| ssl-cert: Subject: commonName=Anomaly-DC.anomaly.hsm
| Subject Alternative Name: othername: 1.3.6.1.4.1.311.25.1:<unsupported>, DNS:Anomaly-DC.anomaly.hsm
| Issuer: commonName=anomaly-ANOMALY-DC-CA-2/domainComponent=anomaly
| Public Key type: rsa
| Public Key bits: 2048
| Signature Algorithm: sha256WithRSAEncryption
| Not valid before: 2025-09-21T22:14:26
| Not valid after:  2026-09-21T22:14:26
| MD5:     2fe3 c33e 4416 0677 f09c 3141 7ebc dadb
| SHA-1:   b3a6 bd0d 65f4 b2df 70eb efa4 8743 fe35 41ad 9aaf
| SHA-256: 99ab 3b07 6b16 f90b fbfe 1f34 07c4 766c 05fb a0f1 45b5 3086 e687 7abc a5cb 1463
| -----BEGIN CERTIFICATE-----
| MIIGWjCCBUKgAwIBAgITIQAAAAM9m5XZT2Xc6AAAAAAAAzANBgkqhkiG9w0BAQsF
| ADBQMRMwEQYKCZImiZPyLGQBGRYDaHNtMRcwFQYKCZImiZPyLGQBGRYHYW5vbWFs
| eTEgMB4GA1UEAxMXYW5vbWFseS1BTk9NQUxZLURDLUNBLTIwHhcNMjUwOTIxMjIx
| NDI2WhcNMjYwOTIxMjIxNDI2WjAhMR8wHQYDVQQDExZBbm9tYWx5LURDLmFub21h
| bHkuaHNtMIIBIjANBgkqhkiG9w0BAQEFAAOCAQ8AMIIBCgKCAQEAtCagvgml4j2e
| 5nrfPKR8JZwz5cbfPbSf4QOxbZ6pEnQQVTNTEvwOd9Pc9arSMq5moBShpDALHhyv
| Pdg1nBdz6d9h7RZgqSqVDe9zbxUH067s7ePi+1Lm6VlMsprbdKRMnos2PJImKWTf
| m/SJaMAHS580EwEDH0LywUMVJjBolZulBE2kDcC0bw37AukX1HTc4r1bd5lgjwyu
| oWNcqUVH+mqA8NvNwpDefgJDEsDx9kC0mPx5Q8DokxHYURQuH0FDb5XCetEXTVmo
| qJVaYKbPOrdNuQblIWDEEf+MpEwKhAG8g23hn/jAufy50ahkcUxDjnHvN22PwHs4
| HVlT3n1k0QIDAQABo4IDWjCCA1YwLwYJKwYBBAGCNxQCBCIeIABEAG8AbQBhAGkA
| bgBDAG8AbgB0AHIAbwBsAGwAZQByMB0GA1UdJQQWMBQGCCsGAQUFBwMCBggrBgEF
| BQcDATAOBgNVHQ8BAf8EBAMCBaAweAYJKoZIhvcNAQkPBGswaTAOBggqhkiG9w0D
| AgICAIAwDgYIKoZIhvcNAwQCAgCAMAsGCWCGSAFlAwQBKjALBglghkgBZQMEAS0w
| CwYJYIZIAWUDBAECMAsGCWCGSAFlAwQBBTAHBgUrDgMCBzAKBggqhkiG9w0DBzAd
| BgNVHQ4EFgQU9eyvwJgx/LmwWxXiupvm41Ca3I0wHwYDVR0jBBgwFoAUSxx1utyZ
| SUgBUCc9j7sAqbA80EEwgdgGA1UdHwSB0DCBzTCByqCBx6CBxIaBwWxkYXA6Ly8v
| Q049YW5vbWFseS1BTk9NQUxZLURDLUNBLTIsQ049QW5vbWFseS1EQyxDTj1DRFAs
| Q049UHVibGljJTIwS2V5JTIwU2VydmljZXMsQ049U2VydmljZXMsQ049Q29uZmln
| dXJhdGlvbixEQz1hbm9tYWx5LERDPWhzbT9jZXJ0aWZpY2F0ZVJldm9jYXRpb25M
| aXN0P2Jhc2U/b2JqZWN0Q2xhc3M9Y1JMRGlzdHJpYnV0aW9uUG9pbnQwgckGCCsG
| AQUFBwEBBIG8MIG5MIG2BggrBgEFBQcwAoaBqWxkYXA6Ly8vQ049YW5vbWFseS1B
| Tk9NQUxZLURDLUNBLTIsQ049QUlBLENOPVB1YmxpYyUyMEtleSUyMFNlcnZpY2Vz
| LENOPVNlcnZpY2VzLENOPUNvbmZpZ3VyYXRpb24sREM9YW5vbWFseSxEQz1oc20/
| Y0FDZXJ0aWZpY2F0ZT9iYXNlP29iamVjdENsYXNzPWNlcnRpZmljYXRpb25BdXRo
| b3JpdHkwQgYDVR0RBDswOaAfBgkrBgEEAYI3GQGgEgQQ2h9G/HoggUulVjkhSzV/
| 4oIWQW5vbWFseS1EQy5hbm9tYWx5LmhzbTBPBgkrBgEEAYI3GQIEQjBAoD4GCisG
| AQQBgjcZAgGgMAQuUy0xLTUtMjEtMTQ5Njk2NjM2Mi0zMzIwOTYxMzMzLTQwNDQ5
| MTg5ODAtMTAwMDANBgkqhkiG9w0BAQsFAAOCAQEARRqdwM6Rha2xgQ/N/+JxwJax
| gIceINwSDTIITwNI3QB8k0QX+6oPx3JG9oAoNEVBvEbqMl9ooOTvr5u7bMqAYx44
| Rq5EELmjEJZbQYLKVAZOw60kWPJo8x1gz8nDKYT8l2XTKUjiLabKwZFgtxcDs6Xh
| QZrgx5i8uLHkN1Cpoq7ueDhchHH54oUo+IvpVkBazd5SAzN/7Tk9y5hOAbPDa1w2
| JlhjT7LDe4cONBhTlZlTk8DReJrDpNSmjfV8ooRtm3S8O6d0XTyD5g9J93TRp4yT
| MpdSNV6skrldX8GFNOy6eVbsDWAR/MUUfbTdEzsg4UwV5rk77o6TAElLZZ/0OA==
|_-----END CERTIFICATE-----
|_ssl-date: 2026-12-26T12:49:35+00:00; 0s from scanner time.
9389/tcp  open  adws           syn-ack ttl 126
49664/tcp open  unknown        syn-ack ttl 126
49670/tcp open  unknown        syn-ack ttl 126
49671/tcp open  unknown        syn-ack ttl 126
49680/tcp open  unknown        syn-ack ttl 126
49681/tcp open  unknown        syn-ack ttl 126
49699/tcp open  unknown        syn-ack ttl 126
49715/tcp open  unknown        syn-ack ttl 126
49743/tcp open  unknown        syn-ack ttl 126
51200/tcp open  unknown        syn-ack ttl 126

Host script results:
|_clock-skew: mean: 0s, deviation: 0s, median: -1s
| p2p-conficker: 
|   Checking for Conficker.C or higher...
|   Check 1 (port 13377/tcp): CLEAN (Couldn't establish connection (TIMEOUT))
|   Check 2 (port 15125/tcp): CLEAN (Couldn't establish connection (TIMEOUT))
|   Check 3 (port 38128/udp): CLEAN (Couldn't receive bytes: TIMEOUT)
|   Check 4 (port 14689/udp): CLEAN (Couldn't receive bytes: TIMEOUT)
|_  0/4 checks are positive: Host is CLEAN or ports are blocked
| smb2-time: 
|   date: 2026-12-26T12:49:36
|_  start_date: N/A
| smb2-security-mode: 
|   3.1.1: 
|_    Message signing enabled and required

Read data files from: /usr/share/nmap
# Nmap done at Sat Dec 26 07:51:40 2026 -- 1 IP address (1 host up) scanned in 130.30 seconds
```

