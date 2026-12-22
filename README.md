# ISO Creator Utility — releases

**ISO Creator Utility** (formerly **HT ISO Creator**) is a Windows utility from **HTREASURE LTD** for creating and verifying ISO disc images.

- **Latest version:** 1.2.0 (22 December 2026).
- **Microsoft Store:** https://apps.microsoft.com/detail/9P7JD84SWDBR (free; Windows 10 version 1903 or later, or Windows 11, x64).

This repository holds **release downloads only**: installers, portable packages, documentation packages, checksums and release notes. The source code is private.

- **Downloads:** see [Releases](https://github.com/HTREASURE-LTD/HTREASURE-ISOcreator-releases/releases).
- **Security advisories:** see [SECURITY.md](SECURITY.md). **HTSA-2026-0001 (High)** affects 1.0.0 to 1.1.0 and is fixed in 1.2.0. Update to 1.2.0.
- **Check every download** against the release's `SHA256SUMS.txt` before running it:
  ```powershell
  Get-FileHash .\<downloaded file> -Algorithm SHA256
  ```
- **Signing:** the program and installer are not yet Authenticode-signed, so Windows SmartScreen may warn. From version 1.1.0 the bundled security advisory data is signed by HTREASURE LTD.
- **Licence:** free for personal, non-commercial use under the HTREASURE LTD End-User Licence Agreement included in every package. Business use needs a separate licence from HTREASURE LTD.
- **Website:** https://htreasure.com/iso-creator-utility · **Support:** support@htreasure.com

Copyright © 2026 HTREASURE LTD. All rights reserved.
