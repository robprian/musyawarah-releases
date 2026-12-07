# Musyawarah Releases

Official public binary releases for **Musyawarah** (Android APK & Windows EXE).

> This repository hosts compiled release installers and release notes only.

## Latest Release: v1.3.8

### Downloads
- **Android APK:** [Musyawarah-1.3.8.apk](https://github.com/robprian/musyawarah-releases/releases/download/v1.3.8/Musyawarah-1.3.8.apk)
- **Windows EXE:** [Musyawarah-1.3.8.exe](https://github.com/robprian/musyawarah-releases/releases/download/v1.3.8/Musyawarah-1.3.8.exe)

Or browse all releases on the [Releases page](https://github.com/robprian/musyawarah-releases/releases).

### SHA-256 Checksums (`v1.3.8`)
```text
3df6e99e308cf4a88124af821ed7fd01646c7a9ef0555ede9fe1c275cb760958  Musyawarah-1.3.8.apk
ec74041ce5fd9913f98c0e51a36e8d38810ccb8f35882c89538cf1d209b4e2d3  Musyawarah-1.3.8.exe
```

### What's New in v1.3.8
- **Fixed Android `muse.ai` sign-in & Sync**: Verifies cookies via `/api/auth/check` before saving sessions, serializes hidden sync activities (`syncMutex`) so cookies are not wiped mid-load, awaits `CookieManager.setCookie()`, uses desktop layout during identity scraping (`SOUL`/`MEMORY.md`), and avoids false `session expired` on transient network errors.
- **Fixed Windows EXE Tauri ACL**: Registered server sync & import commands in `build.rs` and `capabilities/main.json` (resolving `Command server_login not allowed by ACL`).
- **Two-Way Session Sync (PC / Android ↔ Web)**: Added server `account.pull` + desktop/Android `auth_import` & `identity_import`, auto-pulling missing sessions on connect, plus **Send to Web (↑)**, **Pull from Web (↓)**, and **Sync All (⇄)** controls in Right Panel, Sidebar, Home, Settings, and Mobile Header.
- **Natural, Human-Like AI Replies**: Removed confusing `cites M#` / `uses S#` chat pills and internal codes from agent replies, and kept casual greetings brief and natural without triggering formal proposals.