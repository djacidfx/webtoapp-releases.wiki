# Release Publication & Verification Protocol

> Mandatory release standards, the Pre-Publication Verification Gateway, and zero-downtime ecosystem synchronization.

---

## 🔒 The Cardinal Release Rule

> **MANDATORY POLICY**: Users must **NEVER** receive an update notification in-app or on the website before release binaries are physically uploaded and verified.

In distributed applications, premature notification occurs when an updater manifest (`version.json`) or website download link points to a release that is still uploading. If a user clicks update during this window, the download fails with a `404 Not Found` error.

---

## 🛑 The 7-Stage Atomic Release Pipeline

All automated releases executed via `publish_release.ps1` strictly enforce the following sequence:

```
[1/7] Version Stamping & AssemblyInfo
   │
[2/7] Compilation & Binary Hardening (.NET 8 Release)
   │
[3/7] In-Memory UI Container Sealing (studio.dat)
   │
[4/7] Multi-Platform Packaging (.zip, .deb, .tar.gz) & SHA-256 Checksums
   │
[5/7] GitHub Release Publication & Asset Uploads (HTTP/1.1)
   │
   ▼
[6/7] 🛑 CRITICAL PRE-SYNC VERIFICATION GATEWAY
      - Query GitHub API for all required assets
      - Verify state == "uploaded" for 100% of packages
      - Verify byte sizes match local builds
      - [FAIL] ──> ABORT (Do NOT publish version.json or touch public branch)
      - [PASS] ──> Proceed to public announcement
   │
   ▼
[7/7] Public Manifest Publication & Ecosystem Sync
      1. Commit verified `version.json` to djacidfx/webtoapp-releases (main)
      2. Commit updated `README.md` (with #feature-checklist)
      3. Synchronize GitHub Wiki documentation (`deploy_wiki.ps1`)
      4. Update & push `wildcatstudio.us` (index.html & docs)
      5. Run VirusTotal 70+ engine security scan (`scan_release.ps1`)
      6. Commit & push `webtoapp-studio-pro` repository
```

---

## 🛡️ Anti-Malware & VirusTotal Verification

Every release binary undergoes cryptographic verification:
* **SHA-256 Integrity Verification**: Computed locally and posted to the release description, public README, and website integrity table.
* **VirusTotal API Multi-Engine Scan**: release binaries are inspected across 70+ antivirus engines (Microsoft Defender, Kaspersky, Bitdefender, Sophos, ESET).
* **Heuristic Protection**: Direct inspection links allow users and security auditors to independently verify zero malware before executing.
