# Turin v0.1.0 — Download, Verification & User Guide

**Release Status:** **Early Public Preview (`v0.1.0`)**  
**Publisher:** XC0MRADE TECHNOLOGIES PRIVATE LIMITED ([xcomrade.tech](https://xcomrade.tech))

> [!IMPORTANT]
> **Early Preview Notice:** TURIN `v0.1.0` is an early public preview release intended for evaluation, community testing, and feedback. Some functionality is incomplete or subject to change. We recommend testing TURIN in a controlled lab environment rather than relying on it alone for production security assessments.
>
> **Authorized Use Only:** Use TURIN only against systems you own or have explicit written authorization to test.

---

## 1. What's Inside TURIN (`v0.1.0`)

TURIN pairs a native desktop interface (Tauri v2 + React/TypeScript) with a local Go interception/scanning engine and encrypted SQLite (`SQLCipher`) project storage.

### Core Capabilities (Functional in `v0.1.0`)
- **HTTP/HTTPS Interception Proxy:** Local MITM proxy (`127.0.0.1:8080` by default) with live Intercept, HTTP History, WebSocket capture, Match & Replace rules, SSL Pass-Through, and an isolated Sandbox Browser launcher (Chrome/Chromium/Firefox).
- **Request & Response Inspection:** Raw HTTP message viewer/editor (`CodeMirror 6`), collapsible Selection Codec Inspector, and Diagnostics Console.
- **Repeater:** Manual request editing, raw replay, and response comparison routed through the Go proxy execution engine.
- **Fuzzer:** Automated parameter/header/body payload fuzzing with selectable attack modes, payload generators, and response filtering.
- **Sequencer:** Token capture and randomness analysis (FIPS-aligned statistical checks, Monte Carlo Pi estimation, bit-level entropy inspection).
- **Active & Passive Scanner:** 23 registered active scan modules (SQLi, XSS, Path Traversal, CMDi, SSRF, OOB/In-Band XXE, SSTI, NoSQLi, JWT, IDOR, GraphQL, Deserialization, Race Condition, AuthZ/BOLA, DOM-XSS taint tracking, Open Redirect, Mass Assignment, WebSocket, Cloud, Data Exposure, CORS, Session Hygiene), passive response analysis, and headless crawler discovery.
- **Collaborator / OAST Utilities:** Out-of-band interaction testing (Interactsh-compatible or local/offline mode) plus Decoder and Comparer utilities.
- **Evidence Collection & Consolidated Reporting:** Five-state finding lifecycle (`Confirmed`, `Suspected`, `Inconclusive`, `Blocked`, `Skipped`), analyst retest/verification workflows, Ed25519/Merkle `.turin-evidence` proof archives, and HTML, SARIF 2.1.0, JSON, and JUnit XML exports.

### Experimental, Preview & Optional Capabilities
- **Agent & Workflow Workspace (`Preview`):** Multi-step security workflows and autonomous task orchestration; still evolving and dependent on external or local model backends.
- **Cloud, GraphQL & Purple Team Studios (`Preview`):** Specialized auditors and visualization canvases under active refinement.
- **Extensions (`Preview`):** Local WASM and JavaScript (`Goja`) extension hooks.
- **Optional AI & PDF Sidecar (`ai-service`):** Optional Python 3.11+ service providing AI Copilot assistance, natural-language search helpers, WeasyPrint PDF report rendering, and optional REA integration. Core proxy, scanning, fuzzing, repeater, evidence, and HTML/SARIF/JSON reporting work without Python.

---

## 2. System Requirements

| Component | Minimum | Recommended |
| :--- | :--- | :--- |
| **Memory (RAM)** | 8 GB | 16 GB (for heavy crawling, large histories, or 3D/graph workspaces) |
| **Storage** | 1.5 GB free disk space | 5 GB+ SSD (for SQLCipher project DBs and evidence archives) |
| **Windows** | Windows 10 / 11 (`x64` / `x86_64`), Edge WebView2 Runtime | Windows 11 `x64` |
| **macOS** | macOS 12.0+ **Apple Silicon (`arm64` / `aarch64`) ONLY** | macOS 13+ Apple Silicon |
| **Linux** | Ubuntu 22.04+ / Debian 12+ / Kali (`amd64` / `x86_64`), `libwebkit2gtk-4.1-0` (or `4.0-37`), `libssl3`, `libnss3-tools` | 64-bit desktop X11/Wayland with `libwebkit2gtk-4.1-0` |
| **Optional Tools** | Chromium / Google Chrome / Firefox (for Sandbox Browser, Headless Crawler, and DOM-XSS) | Chromium/Chrome + Python 3.11+ (for AI Copilot & WeasyPrint PDF) |

> [!NOTE]
> **Unsupported CPU Architectures in `v0.1.0`:** Pre-built installers target **`x64` (`amd64`) on Windows/Linux** and **Apple Silicon (`aarch64`/`arm64`) on macOS**. Intel (`x86_64`) Macs and 32-bit or ARM Linux systems are **not supported** by the provided `v0.1.0` packages.

---

## 3. Available Packages (`v0.1.0`) & Signing Status

> [!WARNING]
> **Prominent Signing Notice:**
> - **Windows (`v0.1.0`):** Current preview packages are **unsigned** unless built with active Authenticode/Azure Trusted Signing credentials. Windows SmartScreen will warn, and Windows 11 **Smart App Control** will block unsigned installers.
> - **macOS (`v0.1.0`):** Current preview `.dmg` is **unsigned and un-notarized**, and supports **Apple Silicon (`aarch64`) only**. macOS Gatekeeper blocks un-notarized downloaded apps (`"Turin.app is damaged and can't be opened"`).
> - **Policy:** We will **never** ask you to disable Windows Smart App Control, Microsoft Defender, or macOS Gatekeeper system-wide to run TURIN.

| Platform | Version | Architecture | Package Filename | Format | Signing Status (`v0.1.0`) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Windows 10/11** | `v0.1.0` | `x64` (`x86_64`) | `Turin_0.1.0_x64-setup.exe` | NSIS Installer | Unsigned preview (unless CI-signed) |
| **Windows 10/11** | `v0.1.0` | `x64` (`x86_64`) | `Turin_0.1.0_x64_en-US.msi` | MSI Installer | Unsigned preview (unless CI-signed) |
| **macOS 12+** | `v0.1.0` | **Apple Silicon (`aarch64`) ONLY** | `Turin_0.1.0_aarch64.dmg` | Disk Image (`.app`) | Unsigned & un-notarized preview |
| **Linux** | `v0.1.0` | `amd64` (`x86_64`) | `Turin_0.1.0_amd64.deb` | Debian Package | Verify SHA-256 via two channels |
| **Linux** | `v0.1.0` | `amd64` (`x86_64`) | `Turin_0.1.0_amd64.AppImage` | Portable AppImage | Verify SHA-256 via two channels |

---

## 4. Verify SHA-256 Checksums Before Installing

> [!IMPORTANT]
> **Integrity vs. Authenticity:** Checking an installer against a `checksums-*.txt` file from the **same** Google Drive folder only proves the download was not corrupted in transit—it does not protect against a compromised shared folder. Always cross-check the **complete 64-character SHA-256 hash** against a **second trusted channel** (such as the official announcement/checksums page at [xcomrade.tech](https://xcomrade.tech) or the official signed release note).

### Windows (PowerShell)

```powershell
Get-Content .\checksums-windows.txt
Get-FileHash .\Turin_0.1.0_x64-setup.exe -Algorithm SHA256
Get-FileHash .\Turin_0.1.0_x64_en-US.msi -Algorithm SHA256
```

Compare the **entire 64-character hexadecimal `Hash` string** character-for-character against both `checksums-windows.txt` and our secondary published checksums—do not inspect only the first or last few characters.

### macOS (Terminal)

```bash
shasum -a 256 -c checksums-macos.txt
```

### Linux (Terminal)

```bash
sha256sum -c checksums-linux.txt
```

---

## 5. Platform Installation Instructions

### Windows (`Turin_0.1.0_x64-setup.exe` / `Turin_0.1.0_x64_en-US.msi`)

- **Signing limitation:** Early `v0.1.0` preview packages without an active Authenticode/Azure Trusted Signing certificate are **unsigned**.
- **Expected OS behavior:**
  - Microsoft Edge / Defender SmartScreen may warn *"isn't commonly downloaded"* or *"Windows protected your PC"*.
  - On Windows 11 machines with **Smart App Control** enabled, unsigned `.exe` and `.msi` installers are blocked outright. Do **not** disable Smart App Control on your daily workstation; evaluate TURIN only in an isolated test VM/lab environment, build locally from source once source access is public, or wait for an Authenticode-signed release.
- **Prerequisites:** Microsoft Edge WebView2 Runtime (built into Windows 11; installed automatically by the setup bootstrapper on Windows 10 if online).
- **Installer behavior (`NSIS` / `MSI`):** Installs per-user (`NSIS`) or via Windows Installer (`MSI`) and bundles the `turin-proxy` sidecar binary.

### macOS (`Turin_0.1.0_aarch64.dmg`)

- **Compatibility:** Supports **Apple Silicon (`arm64` / M1 and newer)** running macOS 12.0 Monterey or later. **Intel (`x86_64`) Macs are not supported** by the `v0.1.0` package.
- **Signing & notarization status (`v0.1.0`):** Current preview `.dmg` artifacts without active Apple Developer ID credentials are **unsigned and un-notarized**. macOS Gatekeeper quarantines un-notarized downloads and displays *"Turin.app is damaged and can't be opened"*. Do **not** disable Gatekeeper globally (`spctl --master-disable`); wait for an Apple-notarized release or build locally on macOS.
- **Installation Procedure *(Applicable to Future Notarized Releases)*:**
  1. Verify `Turin_0.1.0_aarch64.dmg` against the SHA-256 checksum.
  2. Open the `.dmg` and drag `Turin.app` into `/Applications`.
  3. Launch **Turin** from Applications or Spotlight.

### Linux (`Turin_0.1.0_amd64.deb` & `Turin_0.1.0_amd64.AppImage`)

#### Option A: Debian / Ubuntu / Kali (`.deb`)

`apt` resolves required runtime dependencies (`libwebkit2gtk-4.1-0`, `libssl3`, `libnss3-tools`, `python3`):

```bash
sha256sum -c checksums-linux.txt
sudo apt update
sudo apt install -y ./Turin_0.1.0_amd64.deb
```

Launch `turin` from your terminal or desktop menu.

#### Option B: Portable AppImage (`.AppImage`)

Ensure `libwebkit2gtk-4.1-0` (or `libwebkit2gtk-4.0-37`), `libssl3`, and GTK 3 are installed:

```bash
sha256sum -c checksums-linux.txt
chmod +x Turin_0.1.0_amd64.AppImage
./Turin_0.1.0_amd64.AppImage
```

On minimal hosts or containers without `libfuse2` / `libfuse2t64`, run:

```bash
./Turin_0.1.0_amd64.AppImage --appimage-extract-and-run
```

---

## 6. First-Run Walkthrough

1. **Create a Project:** On launch, create a new local project (stored as an encrypted SQLCipher `.db` file in your projects folder) or open an existing project.
2. **Verify Proxy Status:** Check the bottom status bar to confirm the MITM proxy (`:8080`) and local management API (`:8081`) are online.
3. **Launch Sandbox Browser (or Configure Proxy):** Open **Proxy → Quick Start** and launch an isolated Chrome/Chromium/Firefox sandbox profile routed through `127.0.0.1:8080`.
   - Built-in Chromium/Chrome sandbox sessions automatically trust TURIN's Root CA via its SPKI fingerprint (`--ignore-certificate-errors-spki-list`).
   - External browsers with isolated stores (such as **Tor Browser**) require downloading `http://127.0.0.1:8080/cert` (`http://turin.local/cert`) and importing it under **Settings → Privacy & Security → Certificates → View Certificates → Authorities**, plus setting HTTP/HTTPS proxy to `127.0.0.1:8080` (or configuring TURIN's upstream Tor SOCKS5 proxy under **Settings → Proxy & Network**).
4. **Capture & Inspect:** Browse your authorized target in the sandbox browser; inspect requests and responses under **Proxy → HTTP History**.
5. **Test & Scan:** Right-click any captured request to **Send to Repeater**, **Send to Fuzzer**, **Send to Sequencer**, or open **Scanner → Configure** to run a scoped active/passive audit.
6. **Verify & Export:** Review findings under **Scanner** or **Evidence**, perform manual/retest verification to promote validated issues to `Confirmed`, and generate an HTML, SARIF, JSON, or `.turin-evidence` export.

---

## 7. Known Limitations (`v0.1.0`)

- **OS Signing Gates:** Windows SmartScreen / Smart App Control and macOS Gatekeeper block unsigned/un-notarized preview installers.
- **CPU Architecture Scope:** No Intel (`x86_64`) macOS build and no ARM64/x86 32-bit Linux installers in `v0.1.0`.
- **Optional Python Sidecar (`ai-service`):** AI Copilot features, prompt helpers, and WeasyPrint PDF generation require a separate Python 3.11+ `ai-service` environment; without it, PDF export returns an explicit dependency error while HTML/SARIF/JSON/JUnit exports continue working normally.
- **Headless Browser Requirements:** Active `DOM-XSS` taint scans and headless crawling require Chrome or Chromium installed on the host.
- **Early UI & Performance Polish:** Heavy visualization views (`Target` GeoMap/Recon graphs, `Agent & Workflow`) are still being refined for memory and responsiveness on 8 GB hosts.
- **Internal Helper Domain (`turin.local`):** `http://turin` and `http://turin.local` serve TURIN's local landing page and `/cert` download inside the proxy and cannot be actively scanned.

---

## 8. Privacy & Data Handling

We do not claim "nothing ever touches the network"—below is the exact separation between local data and optional external communications in `v0.1.0`:

### What Stays Local by Default
- **Project Data & Evidence:** Captured HTTP traffic, sitemap records, scanner findings, session tokens, and audit logs are stored locally inside your encrypted SQLCipher project `.db` (defaulting to `~/Turin Projects/` on Linux/macOS or `%USERPROFILE%\Turin Projects\` on Windows).
- **Database Keys & App State:** Managed locally via OS keyring / app-data directories (`~/.local/share/tech.xcomrade.turin/` on Linux, `%APPDATA%\tech.xcomrade.turin\` on Windows, `~/Library/Application Support/tech.xcomrade.turin/` on macOS).
- **Telemetry:** Telemetry recording is **disabled by default** (`optIn = false`). Even when enabled, telemetry writes sanitized events locally into the project database and is suppressed completely in Airgap Mode.

### When Data Leaves Your Machine (Explicit Operator Actions or Features)
- **Target Systems:** Any HTTP(S) traffic you proxy, fuzz, crawl, or scan is sent directly to the target host(s) you configure.
- **Vulnerability Intelligence Feeds:** Unless Airgap Mode is enabled, advisory lookups can query `https://www.cisa.gov` (CISA KEV) and `https://api.osv.dev` (OSV).
- **Out-of-Band / OAST (`Interactsh`):** By default (`https://interact.sh`), OAST/Collaborator probes register callback tokens and poll interactions externally unless disabled, airgapped, or pointed to a self-hosted OAST server in Settings.
- **External AI Providers:** Sending a finding or request to an external AI provider (OpenAI, Anthropic, Gemini, Groq, OpenRouter, Sarvam, or remote REA) transmits that prompt context to the configured provider API. Using local Ollama or LM Studio keeps AI inference on localhost.
- **Optional `xcomrade.tech` Account / Cloud Sync / Plugin Registry:** Only invoked if you explicitly sign in (`xcomrade.tech`), trigger project/graph sync (`api.xcomrade.tech`), or browse the remote plugin registry (`plugins.xcomrade.tech`).

---

## 9. Uninstallation & Local Data Removal

### Windows
- **MSI / NSIS:** Open **Windows Settings → Apps → Installed apps**, search **Turin**, and click **Uninstall**.
- **Remove local data & logs:** Delete `%APPDATA%\tech.xcomrade.turin\`, `%APPDATA%\turin\`, and `%USERPROFILE%\Turin Projects\` (if you want to erase local projects and root CA files).

### macOS
- Move `/Applications/Turin.app` to Trash.
- Remove local data & logs: delete `~/Library/Application Support/tech.xcomrade.turin/`, `~/.config/turin/`, and `~/Turin Projects/`.

### Linux
- **`.deb`:** Run `sudo apt remove --purge turin`
- **`.AppImage`:** Delete the `.AppImage` file.
- **Remove local data & logs:** Delete `~/.local/share/tech.xcomrade.turin/`, `~/.config/turin/`, and `~/Turin Projects/`.
- If you imported TURIN's testing Root CA into an isolated browser profile or Tor Browser, delete that temporary profile or remove `Turin CA` from the browser's Authorities list.

---

## 10. Update Policy

TURIN `v0.1.0` does **not** run an automatic background updater. Future versions and security patches will be announced exclusively through our official channels ([xcomrade.tech](https://xcomrade.tech) and our official release repository when opened). Do **not** install forwarded or unverified replacement packages without verifying the complete SHA-256 checksum against our official secondary announcement channel.

---

## 11. Feedback, Bug Reports & Security Disclosures

Help us improve TURIN via a structured triage flow rather than ad-hoc chat messages:

1. **Public GitHub Issues *(when public repository is opened)*:** For reproducible crashes, UI/compatibility bugs, and feature requests.
2. **General Feedback & Bug Reports Email:** [`support@xcomrade.tech`](mailto:support@xcomrade.tech)
3. **Security Vulnerabilities ONLY (Private Disclosure):** [`security@xcomrade.tech`](mailto:security@xcomrade.tech) — do **not** report security vulnerabilities in TURIN itself via public issues or social channels.

When submitting a bug report, please include:
1. **OS, Version & Architecture** (e.g., Windows 11 24H2 `x64`, macOS 15.2 `arm64`, Ubuntu 24.04 `x86_64`)
2. **Exact Package Filename & Version** (e.g., `Turin_0.1.0_amd64.deb`)
3. **Steps to Reproduce** (minimal steps, expected behavior vs. actual behavior)
4. **Screenshots / Screen Recordings**
5. **Sanitized Logs** *(redact target URLs, cookies, tokens, and credentials first)*:
   - Linux: `~/.local/share/tech.xcomrade.turin/proxy.log`
   - Windows: `%APPDATA%\tech.xcomrade.turin\proxy.log`
   - macOS: `~/Library/Application Support/tech.xcomrade.turin/proxy.log`

> **Safe-Mode Recovery:** If a project or plugin causes startup trouble, launch `turin --safe-mode` (or set `TURIN_SAFE_MODE=1`) to start without auto-starting proxies or extensions.
