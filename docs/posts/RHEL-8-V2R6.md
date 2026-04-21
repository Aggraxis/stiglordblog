---
date:
  created: 2026-02-05
authors:
  - aggraxis
---

# RHEL 8 V2R6 Changes

The big overall push in this revision seems to be a focus on the crypto-policies package with some other general updates and fixes.

Also, after having tried to post this to /r/redhat 3 different times, I have decided that the next quartely update will be my final attempt to contribute this information to the Reddit community. You can always come read it here. It's not like there are any ads or anything.

<!-- more -->


## Added Rules

- RHEL-08-010015 - RHEL 8 must have the crypto-policies package installed.
- RHEL-08-010270 - RHEL 8 cryptographic policy must not be overridden.
- RHEL-08-010275 - RHEL 8 must implement DOD-approved encryption in the bind package.
- RHEL-08-010280 - RHEL 8 IP tunnels must use FIPS 140-3-approved cryptographic algorithms.
- RHEL-08-020360 - RHEL 8 must automatically exit interactive command shell user sessions after 10 minutes of inactivity.

## Removed Rules

- RHEL-08-010287 - The RHEL 8 SSH daemon must be configured to use system-wide crypto policies.
- RHEL-08-010293 - The RHEL 8 operating system must implement DoD-approved encryption in the OpenSSL package.
- RHEL-08-010294 - The RHEL 8 operating system must implement DoD-approved TLS encryption in the OpenSSL package.
- RHEL-08-010295 - The RHEL 8 operating system must implement DoD-approved TLS encryption in the GnuTLS package.
- RHEL-08-010660 - Local RHEL 8 initialization files must not execute world-writable programs.
- RHEL-08-020340 - RHEL 8 must display the date and time of the last successful account logon upon logon.
- RHEL-08-040342 - RHEL 8 SSH server must be configured to use only FIPS-validated key exchange algorithms.

## Rule ID Changes Only

- RHEL-08-010140
- RHEL-08-010141
- RHEL-08-010149
- RHEL-08-010150
- RHEL-08-010151
- RHEL-08-010152
- RHEL-08-010190
- RHEL-08-010375
- RHEL-08-010376

## Rule ID and Check Changes

- RHEL-08-010572 - Added "For vfat file systems and for systems that use BIOS, this is Not Applicable."
- RHEL-08-010630 - Added "If no NFS mounts are configured, this requirement is Not Applicable."
- RHEL-08-010640 - Added "If no NFS mounts are configured, this requirement is Not Applicable."
- RHEL-08-010650 - Added "If no NFS mounts are configured, this requirement is Not Applicable."
- RHEL-08-010670 - No material changes
- RHEL-08-010800 - No material changes
- RHEL-08-040370 - Added "If NFS mounts are authorized and in use on the system, this control is not applicable."

## Rule ID, Check, and Fix Changes

- RHEL-08-010700 - Updated check and fix syntax for ownership of "public directories" (formerly "world-writable directories")
- RHEL-08-020060 - No material changes - still 900 seconds
- RHEL-08-040172 - Moved fix into a drop file
- RHEL-08-030655 - Corrected audit.rules syntax

## Rule ID, Title, and Other Changes

- RHEL-08-010350 - Dropped system account ownership
- RHEL-08-040070 - Removed "and is not documented with the Information System Security Officer (ISSO) as an operational requirement"
- RHEL-08-010020 - Added language for crypto sub-policies like AD-SUPPORT, specifies the FIPS 140-3 hashing algos, and min_rsa_size=2048
- RHEL-08-010290 - Changed fix to reinstall crypto-policies package and re-enforce FIPS policy - Removes requirement for same order of MACs
- RHEL-08-010291 - Changed fix to reinstall crypto-policies package and re-enforce FIPS policy - Removes requirement for same order of MACs
- RHEL-08-010296 - Changed fix to reinstall crypto-policies package and re-enforce FIPS policy - MACs entry changed to `hmac-sha2-512-etm@openssh.com,hmac-sha2-256-etm@openssh.com,hmac-sha2-512,hmac-sha2-2562`
- RHEL-08-010297 - Changed fix to reinstall crypto-policies package and re-enforce FIPS policy - Removes ordering language, ciphers changed to `aes256-gcm@openssh.com,aes256-ctr,aes128-gcm@openssh.com,aes128-ctr`
- RHEL-08-010580 - Added "This control is not applicable to vfat file systems."
- RHEL-08-010671 - Fix moved into a drop file
- RHEL-08-010673 - Fix updated drop file language
- RHEL-08-040282 - Fix moved into a drop file
- RHEL-08-040285 - Fix moved into a drop file
- RHEL-08-040140 - Updated capitalization, added command to restart usbguard service
