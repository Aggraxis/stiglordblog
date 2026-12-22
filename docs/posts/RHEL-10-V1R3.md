---
date:
  created: 2026-10-19
authors:
  - aggraxis
---

# RHEL 10 V1R3 Changes

This document is my change summary notes based on a diff analysis of the RHEL 10 STIG V1R2 and V1R3.

<!-- more -->

## Added Rules

- RHEL-10-300085: (CAT I) `/etc/pki/tls/openssl.cnf` must contain `.include = /etc/crypto-policies/back-ends/opensslcnf.config`
- RHEL-10-500605: (CAT II) Requires an auditd rule entry for `/usr/sbin/useradd`

## Removed Rules

- RHEL-10-200050: (CAT II) TFTP server must operate in secure mode

## Rule ID only Changes

- Around 80 of them. I am not typing them out.

## Rule ID and Title Changes

- RHEL-10-700920: Title fix changes 15 minutes of inactivity to 10

## Rule ID and Check Changes

- RHEL-10-300090: Removes the remark about nss.config
- RHEL-10-500105: Updates `space_left` to `admin_space_left` for the audit volume check

## Rule ID, Check, and Fix Changes

- RHEL-10-001030: gpgcheck in `/etc/dnf/dnf.conf` can now be either "1", "true", or "yes", case insensitive
- RHEL-10-001040: local_gpgcheck in `/etc/dnf/dnf.conf` can now be either "1", "true", or "yes", case insensitive
- RHEL-10-001050: gpgcheck in `/etc/yum.repos.d/*` can now be either "1", "true", or "yes", case insensitive
- RHEL-10-200000: clean_requirements_on_remove in `/etc/dnf/dnf.conf` can now be either "1", "true", or "yes", case insensitive
- RHEL-10-200090: changes package name from `vsftp` to `vsftpd`
- RHEL-10-200640: changes package name from `rsyslogd` to `rsyslog`
- RHEL-10-200648: changes rsyslog cron logging syntax and moves the configuration into a drop file
- RHEL-10-500450: changes auditd rule syntax for `/usr/bin/gpasswd`
- RHEL-10-500490: changes auditd rule syntax for `/usr/bin/passwd`
- RHEL-10-500610: changes audit key from `export` to `privileged-mount` for `mount` auditd rule
- RHEL-10-500680: changes audit key from `logins` to `identity` for `/etc/sudoers` auditd rule
- RHEL-10-500690: removes trailing slash in auditd rule path for `/etc/sudoers.d`
- RHEL-10-600020: updates check command and specifies `/usr/sbin/nologin` as the required shell for noninteractive accounts
- RHEL-10-600750: updates grep regex and corrects config section from`[default]` to `[defaults]`
- RHEL-10-700950: moves configuration into a drop file

## Rule ID, Title, Check, and Fix Changes

- RHEL-10-500720: auditd syntax deck chair shuffling for `/etc/security/opasswd`

## Other Bear Traps

- RHEL-10-600000: requires grub2 password to start with `grub.pbkdf2.sha512`
- RHEL-10-701210: removes documentation out for filesystem automount - it must be disabled
- RHEL-10-600100: updates `PASS_MAX_DAYS` in `/etc/login.defs` from `60` to `180`
- RHEL-10-600110: updates maximum password age in `/etc/shadow` from `60` to `180` days
- RHEL-10-600740: clarifies that yescrypt as a whole is not recognized or validated by the NIST Cryptographic Module Validation Program (so don't use it)
- RHEL-10-200730: updates required package name from `openssl-pkcs11` to `pkcs11-provider`

## The Rest

Every other change in this list of 135 changed rules is just replace `DoD` with `DoW`
