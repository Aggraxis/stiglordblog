---
date:
  created: 2026-10-19
authors:
  - aggraxis
---

# RHEL 9 V2R10 Changes

This document is my change summary notes based on a diff analysis of the RHEL 9 STIG V2R9 and V2R10.

<!-- more -->

## Added Rules

- RHEL-09-271011: (CAT II) DoW Notice and Consent Banner for graphical login
- RHEL-09-654176: (CAT II) requires an auditd rule entry for `/usr/sbin/useradd`
- RHEL-09-672055: (CAT I) `/etc/pki/tls/openssl.cnf` must contain `.include = /etc/crypto-policies/back-ends/opensslcnf.config`

## Removed Rules

- RHEL-09-171011: (CAT II) replaced by RHEL-09-271011
- RHEL-09-215030: (CAT II) `ypserv` package must not be installed
- RHEL-09-215065: (CAT II) `quagga` package must not be installed

## Stuff that might bite you

- RHEL-09-653110: updates check and fix text to require `0600` permissions instead of `0640` for `audit.rules` and `auditd.conf`, as well as any drop-in files.

## Rule ID Changes Only

- Around 153 of them. I am not typing them out.

## Rule ID and Check Changes

- RHEL-09-412080: adds N/A statement for "cloud-hosted" systems
- RHEL-09-611135: adds N/A statement if `libuser` is not installed 

## Rule ID, Check, and Fix Changes

- RHEL-09-214015: gpgcheck in `/etc/dnf/dnf.conf` can now be either "1", "true", or "yes", case insensitive
- RHEL-09-214020: local_gpgcheck in `/etc/dnf/dnf.conf` can now be either "1", "true", or "yes", case insensitive
- RHEL-09-214025: gpgcheck in `/etc/yum.repos.d/*` can now be either "1", "true", or "yes", case insensitive
- RHEL-09-214035: clean_requirements_on_remove in `/etc/dnf/dnf.conf` can now be either "1", "true", or "yes", case insensitive
- RHEL-09-215105: editorial changes, nothing of technical relevance
- RHEL-09-411035: updates check command and specifies `/usr/sbin/nologin` as the required shell for noninteractive accounts
- RHEL-09-432015: timestamp_timeout in `/etc/sudoers` must be present and must be `0`
- RHEL-09-652060: changes rsyslog cron logging syntax and moves the configuration into a drop file
- RHEL-09-653110: changes the check and fix syntax; `audit.rules` still needs `0600` permissions
- RHEL-09-654100: changes auditd rule syntax for `/usr/bin/gpasswd`
- RHEL-09-654120: changes auditd rule syntax for `/usr/bin/passwd`

# Other Bear Traps

- RHEL-09-211045: adds `[Manager]` ini file heading for the `ctrlaltdelburstaction` drop file
- RHEL-09-651010: sample output changed to reflect FIPS 140-3 compliance
- RHEL-09-411010: updates `PASS_MAX_DAYS` in `/etc/login.defs` from `60` to `180`
- RHEL-09-411015: updates maximum password age in `/etc/shadow` from `60` to `180` days
- RHEL-09-654235: changes auditd rule syntax for `/etc/security/opasswd`
- RHEL-09-212010: requires grub2 password to start with `grub.pbkdf2.sha512`
- RHEL-09-231040: removes documentation out for filesystem automount - it must be disabled
- RHEL-09-653045: adds discussion about `admin_space_left` using a percentage argument and how auditd deals with it
- RHEL-09-611195: nothing actually changes about the requirement, just how the STIG fix text approaches it
- RHEL-09-611200: nothing actually changes about the requirement, just how the STIG fix text approaches it

## The Rest

Every other change in this list of 211 changed rules is just replace `DoD` with `DoW`
