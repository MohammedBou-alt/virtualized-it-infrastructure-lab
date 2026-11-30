# Proxmox Active Directory Realm over LDAPS

The Proxmox realm named ad was configured against DC01.ad.home.arpa using AD over LDAPS (TCP 636), base DN DC=ad,DC=home,DC=arpa and certificate verification enabled. The CA trust path was /etc/ssl/certs. Domain user synchronization succeeded, and an imported test account received audit-only permissions rather than administrator rights.

## Approach
1. Confirm AD DNS resolution and connectivity to TCP 636.
2. Install the appropriate trusted CA/certificate on Proxmox.
3. Configure the AD realm with LDAPS and verification enabled, using an authorized service account.
4. Synchronize users and grant only required roles; review scope and permissions.

Read-only or diagnostic commands:
```sh
getent hosts DC01.ad.home.arpa
openssl s_client -connect DC01.ad.home.arpa:636 -servername DC01.ad.home.arpa -verify_hostname DC01.ad.home.arpa -verify_return_error </dev/null
pveum realm list
```
The historical certificate and synchronization tests succeeded. Never disable verification to work around trust errors; do not publish bind credentials, private keys or actual account names.

## Visual evidence

![Sync options dialog; credentials redacted, not evidence of successful sync.](../screenshots/active-directory/proxmox-ad-sync.png)

*Sync options dialog; credentials redacted, not evidence of successful sync.*
