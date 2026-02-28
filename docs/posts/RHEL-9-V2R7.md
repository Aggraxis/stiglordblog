---
date:
  created: 2026-02-05
authors:
  - aggraxis
---

# RHEL 9 V2R7 Changes

There is a session lock timer lowered this go around, so check your remediation products. :)

## Added Rules

- RHEL-09-654097 - (Cat 2) RHEL 9 must audit any script or executable called by cron as root or by any privileged user

## Removed Rules

- RHEL-09-411115 - (Cat 2) Local RHEL 9 initialization files must not execute world-writable programs
- RHEL-09-412075 - (Cat 3) RHEL 9 must display the date and time of the last successful account logon upon logon

## Stuff that might bite you

- RHEL-09-412080 - MATERIAL CHANGE: StopIdleSessionSec lowered from 900 to 600 (15 minutes to 10 minutes)
- RHEL-09-271065 - MATERIAL CHANGE: GUI session lock changed from 900 to 600 (15 minutes to 10 minutes)
- RHEL-09-671010 - Fix text adds `fips=1` kernel parameter in addition to `fips-mode-setup --enable`
- RHEL-09-253035 - `net.ipv4.conf.all.rp_filter` must be 1. Previously it could have been 1 or 2.

## Rule ID Changes Only

- RHEL-09-212010
- RHEL-09-212020
- RHEL-09-232103
- RHEL-09-232104
- RHEL-09-232245

## Rule ID and Check Changes

- RHEL-09-214025 - Added subdirectory sample output and clarifies that gpgcheck must be 1 in all repo files
- RHEL-09-215045 - (no gssproxy) Added "If NFS mounts are authorized and in use on the system, this control is not applicable."
- RHEL-09-215101 - (must have postfix) Added "If the admin can demonstrate that there is another system/service to send audit failure notifications to the administrator/ISSO, this control is not applicable."
- RHEL-09-231105 - Added vfat file systems in addition to BIOS systems to the N/A statement
- RHEL-09-231200 - Added N/A for vfat file systems
- RHEL-09-271035 - Added clarification/correction to check language
- RHEL-09-431016 - Slight grammar change
- RHEL-09-432035 - Grammar, clarification
- RHEL-09-651010 - Language shuffled around
- RHEL-09-653090 - Updated command sample output
- RHEL-09-654010 - corrected audit.rules syntax
- RHEL-09-654025 - corrected audit.rules syntax
- RHEL-09-654065 - corrected audit.rules syntax
- RHEL-09-654070 - corrected audit.rules syntax
- RHEL-09-654075 - corrected audit.rules syntax
- RHEL-09-654080 - corrected audit.rules syntax
- RHEL-09-654205 - corrected audit.rules syntax
- RHEL-09-654210 - corrected audit.rules syntax

## Rule ID, Check, and Fix Changes

- RHEL-09-211045 - Updated check to look for a drop file and fix text to prescribe the use of a drop file
- RHEL-09-213080 - Updated text, but nothing materially different about the control
- RHEL-09-213095 - Updated fix notes that core dumps should be disabled for all users and all non zero entries should be removed
- RHEL-09-231110 - Updated text uses a different command for checking, fix text has more instructions on how to implement the fix
- RHEL-09-231115 - Streamlined check and fix
- RHEL-09-231120 - Changed command used to locate mount, explicit instructions for updating the mount options immediately
- RHEL-09-232240 - Updated check command syntax, fix allows for designated system accounts besides root
- RHEL-09-253050 - STIG author self identifies as a vi lover. No material change.
- RHEL-09-411065 - Added clarification for non-interactive (human) user accounts
- RHEL-09-611160 - Corrected fix syntax and check sample output
- RHEL-09-611195 - Fix text prescribes using a drop file instead of modifying emergency.service directly
- RHEL-09-652025 - Returns N/A caveat for systems designated as log aggregation servers
- RHEL-09-652055 - Fix text adds sample alternative syntax
- RHEL-09-611200 - Check and fix updated to use a drop file
- RHEL-09-213030 - Use a drop file
- RHEL-09-213035 - Use a drop file
- RHEL-09-215060 - Completely reworked so that it is N/A if TFTP is not installed, but if it is installed it needs to operate in secure mode 
- RHEL-09-255155 - Added sudo to fix command
- RHEL-09-611190 - changed flag from `-n` to `-N`

## Rule ID, Check, and Vuln Discussion

- RHEL-09-211010 - Added EOL dates for EL9 releases. Good news, Maintenance support until 31 May 3032. (LOL!)
- RHEL-09-214030 - Grammar
- RHEL-09-255130 - Added compression options explanation
- RHEL-09-654015 - Grammar, corrected audit.rules syntax
- RHEL-09-654020 - Grammar, corrected audit.rules syntax

## Sysctl Changes

These items are flagged with changes to rule id, vuln discussion, check, and fix. Collectively they appear to be sysctl parameter rules where the control specifies placing the individual fixes in different drop files under `/etc/sysctl.d/`. Unless otherwise noted, not much else has changed in the rule. I already noted the one with a value change earlier in this document.

- RHEL-09-213010
- RHEL-09-213015
- RHEL-09-213020
- RHEL-09-213025
- RHEL-09-213040
- RHEL-09-213070
- RHEL-09-213075
- RHEL-09-213105
- RHEL-09-251045
- RHEL-09-253010
- RHEL-09-253015
- RHEL-09-253020
- RHEL-09-253025
- RHEL-09-253030
- RHEL-09-253040
- RHEL-09-253045
- RHEL-09-253055
- RHEL-09-253060
- RHEL-09-253065
- RHEL-09-253070
- RHEL-09-253075
- RHEL-09-254010
- RHEL-09-254015
- RHEL-09-254020
- RHEL-09-254025
- RHEL-09-254030
- RHEL-09-254035
- RHEL-09-254040
