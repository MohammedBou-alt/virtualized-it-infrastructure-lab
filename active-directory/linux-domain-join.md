# Zorin OS Domain Integration

VM 103 is a Zorin OS client on VLAN 20 with reserved IP 192.168.20.100. It joined ad.home.arpa using realmd, SSSD and Kerberos. The computer object was observed in Active Directory; a domain login created a home directory. A fresh Kerberos ticket and group resolution were validated in November.

## Workflow
- Configure DC01 as the client's DNS and verify time synchronization.
- Discover the domain using realmd; join with a permitted account.
- Restrict access to the approved domain group using the local access policy.
- Verify identity resolution and a fresh login.

Illustrative validation commands (replace TEST_USER locally; never commit its actual value):
```sh
realm list
getent hosts dc01.ad.home.arpa
id 'TEST_USER@ad.home.arpa'
kinit TEST_USER@AD.HOME.ARPA
klist
```
The commands are a reproducibility guide, not fabricated output. The validated result was a domain identity and a fresh TGT.

## Visual evidence

![Historical login and home directory creation, identities redacted.](../screenshots/active-directory/linux-domain-login.png)

*Historical login and home directory creation, identities redacted.*
