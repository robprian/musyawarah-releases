# Musyawarah Releases

Official public binary releases for **Musyawarah** (Android APK, Windows EXE, and Linux Server/Web bundle).

> This repository hosts compiled release installers and release notes only.

## Latest Release: v1.3.14

### Downloads
- **Android APK:** [Musyawarah-1.3.14.apk](https://github.com/robprian/musyawarah-releases/releases/download/v1.3.14/Musyawarah-1.3.14.apk)
- **Windows EXE:** [Musyawarah-1.3.14.exe](https://github.com/robprian/musyawarah-releases/releases/download/v1.3.14/Musyawarah-1.3.14.exe)
- **Linux Server / Web:** [musyawarah-server-1.3.14.tar.gz](https://github.com/robprian/musyawarah-releases/releases/download/v1.3.14/musyawarah-server-1.3.14.tar.gz)

Or browse all releases on the [Releases page](https://github.com/robprian/musyawarah-releases/releases).

### SHA-256 Checksums (`v1.3.14`)
```text
1dab2a9e5ac42eed56f2c9224ec1573693bc9f5c927f05372c151bf6a37a8e23  Musyawarah-1.3.14.apk
cd3819e046a58757a04af262692925431273b7de272181102b022eb3514a6c94  Musyawarah-1.3.14.exe
e01449296d23cab9fa595ccf3924587c54fc5a36a2f7d96c6b3d60d63c4e2498  musyawarah-server-1.3.14.tar.gz
```

### What's New in v1.3.14
- **Zero-Wipe Cross-Device Sync (Android ↔ Web ↔ Windows):** Compares session richness (docRichness) on login and merges additively (smartMergeDocs) from whichever session has existing/richer data without wiping Web, backed by isDestructiveWipe client & server ops mass-wipe guards and pulled-first session sync.
- **Strict Room & Thread Isolation:** Prevents side-chat links from subscribing to main chat or hijacking another group's session_id, enforces one active subscription per Noise connection, and prevents duplicate session collisions in state.threads.
- **Reliable Group Replies & Video Creation Delivery:** Removes premature 1.5s/8s settle cutoffs during active tool/video runs, extends stream timeouts (90s idle / 360s hard), expands video extraction across widgets/resources/text paths, protects busy in-flight agents from cancellation/double-prompts, and preserves media-only replies/reports.