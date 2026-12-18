# HT ISO Creator — security advisories

Security advisories published by HTREASURE LTD for HT ISO Creator. Report a security problem to **support@htreasure.com**.

## HTSA-2026-0001: command execution through a crafted ISO file name in the optional Windows mount check

| | |
|---|---|
| **Severity** | High (CVSS 3.1 base score 7.0, `CVSS:3.1/AV:L/AC:H/PR:N/UI:R/S:U/C:H/I:H/A:H`) |
| **Affected versions** | 1.0.0, 1.0.1, 1.0.2 and 1.1.0 (all Windows platforms) |
| **Fixed version** | 1.2.0 (not released yet) |
| **Published** | 18 December 2026 |

### What the problem is
HT ISO Creator can run commands contained in the **file name** of an ISO image when that image is verified with the optional **"Also mount with Windows and compare"** check. The mount check passes the image's path to Windows PowerShell without quoting it safely, so a deliberately crafted file name can add commands of its own. Those commands run with the rights of the Windows user running HT ISO Creator; no administrator rights are gained.

### Who is affected
Only users who verify an ISO file they did not create themselves, such as a downloaded image, **with the Windows mount check turned on**. The check is **off by default**. Creating images, verifying without the mount check, ISO Information and all other features are not affected.

### What to do now
A fixed release is not available yet. Until it is, turn the Windows mount check off:

1. In HT ISO Creator, open **Tools > Settings** and clear **Also mount with Windows when verifying**.
2. In the **Verify** window, leave **Also mount with Windows and compare** clear.

With the mount check off, HT ISO Creator does not start PowerShell. Alternatively, use the mount check only with ISO files you created yourself.

### Fix
The correction is complete and tested and will be in **HT ISO Creator 1.2.0**: the image path is passed to PowerShell separately from the command text, so a file name can no longer change the command. Update when 1.2.0 appears on the [Releases](https://github.com/HTREASURE-LTD/HTREASURE-ISOcreator-releases/releases) page.

### Background
Found by HTREASURE LTD's internal security review on 18 December 2026. HTREASURE LTD is not aware of it being used in an attack. No CVE identifier has been assigned.

Copyright © 2026 HTREASURE LTD.
