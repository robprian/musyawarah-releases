# Musyawarah Releases

Official public binary releases for **Musyawarah** (Android APK & Windows EXE).

> This repository hosts compiled release installers and release notes only.

## Latest Release: v1.3.10

### Downloads
- **Android APK:** [Musyawarah-1.3.10.apk](https://github.com/robprian/musyawarah-releases/releases/download/v1.3.10/Musyawarah-1.3.10.apk)
- **Windows EXE:** [Musyawarah-1.3.10.exe](https://github.com/robprian/musyawarah-releases/releases/download/v1.3.10/Musyawarah-1.3.10.exe)

Or browse all releases on the [Releases page](https://github.com/robprian/musyawarah-releases/releases).

### SHA-256 Checksums (`v1.3.10`)
```text
fa7f03e296d1d27caf4b753be3c70e2d5ab7e9d02701803818b5990c0ddbc2d7  Musyawarah-1.3.10.apk
bb2b112eb5f99273e267bbd4cba880517fb3409788144358aadeb38237497767  Musyawarah-1.3.10.exe
```

### What's New in v1.3.10
- **1-Click Auto Update to Latest (Web / Windows EXE / Android APK):** Added a persistent **Auto Update** button across sidebar, update banner, and Settings. Windows Desktop now self-updates and restarts automatically (`update_download_exe`), Android downloads & launches APK installation, and Web supports force-checked `/api/latest-release?force=1`, cache-busted reload, and optional admin server self-update (`server.update` + `musyawarah-updater.path`).
- **Seamless WhatsApp-Style Chat Flow:** Default group discussion mode is now direct (`Off`), smart auto-skip prevents unnecessary multi-round team chatter or approval cards on quick questions/pings, first tokens paint immediately without `80 ms` batch delay, composer keeps focus & scrolls reliably to latest, message actions fade in cleanly on desktop hover, and response times format concisely (`5.5s` / `420ms`).
