# Install Turin v0.1.0

Turin is an early public preview for evaluation. Use it only with systems you own or are authorized to test.

## System requirements

- **Windows:** Windows 10 or 11, x64, with Edge WebView2 Runtime.
- **Mac:** macOS 12 or later on Apple Silicon. Intel Macs are unsupported.
- **Linux:** Ubuntu 22.04+, Debian 12+, or Kali on x64. See the [official release notes](https://github.com/vivwerq/turin-release/releases/tag/v0.1.0) for runtime dependencies.
- **Minimum:** 8 GB RAM and 1.5 GB free disk space. There are no Windows ARM, Linux ARM, or 32-bit installers for this release.

## Verify before installing

Get the installer and its checksum file from the [official release](https://github.com/vivwerq/turin-release/releases/tag/v0.1.0): [Windows](https://github.com/vivwerq/turin-release/releases/download/v0.1.0/checksums-windows.txt), [macOS](https://github.com/vivwerq/turin-release/releases/download/v0.1.0/checksums-macos.txt), or [Linux](https://github.com/vivwerq/turin-release/releases/download/v0.1.0/checksums-linux.txt).

On Windows, use PowerShell to calculate the hash (replace the filename if you downloaded the MSI):

```powershell
Get-FileHash .\Turin_0.1.0_x64-setup.exe -Algorithm SHA256
```

On macOS or Linux, use the command for your OS:

```sh
# macOS
shasum -a 256 Turin_0.1.0_aarch64.dmg
# Linux (example: Debian package)
sha256sum Turin_0.1.0_amd64.deb
```

Compare the **entire** hash with the entry for your exact filename. If it differs, do not install. A matching hash from the same download source checks file integrity; it does not prove publisher authenticity. Verify against an independently trusted publisher checksum if available.

## Install

- **Windows:** Open the downloaded installer and follow the prompts if your OS accepts it. The preview packages are documented as unsigned. If Windows blocks installation, wait for a signed release.
- **macOS:** The preview is unsigned and not notarized. If macOS blocks it, wait for a signed and notarized release. For an accepted Mac build, open the disk image and drag Turin to Applications.
- **Linux:** Open the downloaded Debian package in your package manager, or use the portable AppImage if you prefer. See the [upstream guide](https://github.com/vivwerq/turin-release/releases/tag/v0.1.0) for platform-specific setup.

Do not disable system security protections to install Turin. For privacy, known limitations, uninstalling, and support, see the [official release notes](https://github.com/vivwerq/turin-release/releases/tag/v0.1.0).
