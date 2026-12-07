# Musyawarah Releases

Official public binary releases for **Musyawarah** (Android APK & Windows EXE).

> This repository hosts compiled release installers and release notes only.

## Latest Release: v1.3.11

### Downloads
- **Android APK:** [Musyawarah-1.3.11.apk](https://github.com/robprian/musyawarah-releases/releases/download/v1.3.11/Musyawarah-1.3.11.apk)
- **Windows EXE:** [Musyawarah-1.3.11.exe](https://github.com/robprian/musyawarah-releases/releases/download/v1.3.11/Musyawarah-1.3.11.exe)

Or browse all releases on the [Releases page](https://github.com/robprian/musyawarah-releases/releases).

### SHA-256 Checksums (`v1.3.11`)
``text
14b6f0280179f71b8068f53417040b90080cf987a24a13e0a7a5c4a9e1818c94  Musyawarah-1.3.11.apk
836a29d28eff3870e1b2218c57d62fe1973d30dea73e5a40cdab0f6441ea7603  Musyawarah-1.3.11.exe
``

### What's New in v1.3.11
- **Smart Auto-Proxy (`Use Proxy`):** Scrapes fresh free HTTP/HTTPS proxies from public feeds, verifies clean non-MITM TLS directly against `muse.ai` (`/api/auth/check`), checks liveness every 45s, auto-refreshes every 15 minutes, and auto-switches to the lowest-latency working proxy if one fails across Desktop EXE, Web Server, and Android APK.
- **Fixed Side-Chat "Bengong" Timeouts:** Fixed `MuseNoiseConn` keeping stale `404` / closed side-chat subscriptions in `subs`, added automatic re-subscription on `node.connected` events and 12s silence safety re-subscribes across Desktop, Server, and Android.
- **Instant Native `SOUL.md` / `MEMORY.md` / Skills Sync:** Reads workspace memory, soul, and skills directly over the persistent Noise socket (`~100–400 ms`) across Desktop, Android, and Web, parallelized **Import from muse.ai**, and auto-loads skills inside **Transfer Skills**.
- **Continuous Mufakat & Auto-Learning Memory:** Group discussions now default to **Mufakat** (iterating until consensus `PROPOSAL:` / `AGREE`), automatically save settled outcomes to **Shared Memory** (`learning`, `mufakat`), and inject past learnings back into future discussions.