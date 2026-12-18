# HT ISO Creator — releases

**HT ISO Creator** is a Windows utility from **HTREASURE LTD** for creating and verifying ISO disc images.

This repository holds **release downloads only**: installers, portable packages, documentation packages, checksums and release notes. The source code is private.

- **Downloads:** see [Releases](https://github.com/HTREASURE-LTD/HTREASURE-ISOcreator-releases/releases).
- **Security advisories:** see [SECURITY.md](SECURITY.md). **HTSA-2026-0001 (High)** affects 1.0.0 to 1.1.0: until 1.2.0 is released, turn off *Also mount with Windows when verifying* in Tools > Settings.
- **Check every download** against the release's `SHA256SUMS.txt` before running it:
  ```powershell
  Get-FileHash .\<downloaded file> -Algorithm SHA256
  ```
- **Signing:** the program and installer are not yet Authenticode-signed, so Windows SmartScreen may warn. From version 1.1.0 the bundled security advisory data is signed by HTREASURE LTD.
- **Licence:** free for personal, non-commercial use under the HTREASURE LTD End-User Licence Agreement included in every package. Business use needs a separate licence from HTREASURE LTD.
- **Website:** https://htreasure.com · **Support:** support@htreasure.com

Copyright © 2026 HTREASURE LTD. All rights reserved.
