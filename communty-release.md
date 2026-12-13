# Introducing TURIN v0.1.0 — An Early Community Release

Hello everyone!

I'd like to share something I've been working on.

Over the past few months, I've been building **TURIN**, a desktop Dynamic Application Security Testing (DAST) and security assessment workbench developed under **XC0MRADE TECHNOLOGIES PRIVATE LIMITED**.

Today, I'm making its first early public preview (`v0.1.0`) available for Windows (`x64`), Linux (`amd64`), and macOS (Apple Silicon `aarch64`).

This is an early release, and I know there is still plenty of room for improvement. While I've spent considerable time building and testing it, security tooling behaves differently across operating systems, browser environments, and real-world targets. That's why I'd like to put this early build in front of the cybersecurity and developer community.

---

## What I'm Looking For

- People willing to install and explore the application in a lab environment
- Security researchers who can evaluate its interception, scanning, fuzzing, sequencer, and evidence workflows
- Developers who can spot unexpected behavior, crashes, or rough edges
- Honest feedback on the UI, ergonomics, performance, and stability
- Reproducible bug reports, compatibility notes, and constructive criticism

You don't need to be a specialist or write code to help—even pointing out something that feels confusing, slow, or broken is genuinely valuable.

---

## Downloads & Technical Guide

- **Download TURIN v0.1.0:** `[INSERT GOOGLE DRIVE LINK]`
- **Installation Guide, Checksums, Known Limitations & Privacy Notes:** `[INSERT DOCUMENT LINK]` *(see `docs/DISTRIBUTION_README.md`)*

> **Important Heads-Up Before Installing:**
> - **Signing limitations:** `v0.1.0` Windows installers are currently unsigned (SmartScreen / Windows 11 Smart App Control may block them) and the macOS `.dmg` is unsigned/un-notarized and supports **Apple Silicon (`aarch64`) only**. Do **not** disable OS security protections globally to run preview software; test inside an isolated lab environment or wait for signed builds if your OS enforces strict signing.
> - **Verify integrity:** Please verify the full 64-character SHA-256 checksum against both `checksums-*.txt` and our secondary checksum listing at `https://xcomrade.tech` before running any installer.
> - **Authorization:** Use TURIN only against systems you own or have explicit written authorization to test.

---

## Where to Share Feedback

To keep reports actionable (and out of scattered chat threads), please use these channels:

- **General feedback, compatibility notes & bug reports:** [`support@xcomrade.tech`](mailto:support@xcomrade.tech) *(or our public issue tracker once opened)*
- **Security vulnerabilities in TURIN itself (private disclosure only):** [`security@xcomrade.tech`](mailto:security@xcomrade.tech)

When reporting an issue, please include your **OS/architecture**, **package filename**, **steps to reproduce**, **screenshots**, and **sanitized `proxy.log`** (redacting target URLs, tokens, and credentials).

### How Community Feedback Turns Into Releases

```text
1. Download & Verify  ──▶  2. Test in Lab  ──▶  3. Report Bug / UX Note
                                                       │
5. Publish Next Release ◀── 4. Reproduce, Prioritize & Fix
```

Every reproducible bug report and verified fix will be tracked in `CHANGELOG.md` with credit to contributors who wish to be acknowledged.

---

Good software isn't built in isolation—it improves through real usage, honest criticism, and people testing edge cases I didn't anticipate. I'm not presenting `v0.1.0` as finished; this is the starting line, and I'd appreciate anyone willing to kick the tires and tell me honestly what works and what doesn't.

Built by **XC0MRADE TECHNOLOGIES PRIVATE LIMITED**. Open to community feedback.  
Website: https://xcomrade.tech

Thank you for giving an early project a fair look.
