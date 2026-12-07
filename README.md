# Musyawarah Releases

Official public binary releases for **Musyawarah** (Android APK & Windows EXE).

> This repository hosts compiled release installers and release notes only.

## Latest Release: v1.3.7

### Downloads
- **Android APK:** [Musyawarah-1.3.7.apk](https://github.com/robprian/musyawarah-releases/releases/download/v1.3.7/Musyawarah-1.3.7.apk)
- **Windows EXE:** [Musyawarah-1.3.7.exe](https://github.com/robprian/musyawarah-releases/releases/download/v1.3.7/Musyawarah-1.3.7.exe)

Or browse all releases on the [Releases page](https://github.com/robprian/musyawarah-releases/releases).

### SHA-256 Checksums (`v1.3.7`)
```text
a3a2f79e6e5017e5dc9ff869e021c1207376096dad0ec8800516c31a0ebd140b  Musyawarah-1.3.7.apk
508247562bcaa9d501ea253cedc8f106a4d8672ba69fdcd0de47a330c96e78b2  Musyawarah-1.3.7.exe
```

### What's New in v1.3.7
- **Reliable auto-detect new version**: Multi-tier native update checks across Android (`UpdateChecker`), Windows Desktop (`update_check`), and Web (`/api/latest-release` cache + raw README fallback), re-checking automatically on resume/focus/online/Settings, plus Android "Install unknown apps" permission prompt and banner layout fix.
- **Fixed Android `muse.ai` sign-in stuck & Cancel losing session**: Detects sign-in via broadened DOM selectors + cookie `authCheck`, returns to the app immediately in 1–4 s without blocking on SOUL/MEMORY scraping, and preserves valid sessions on Done/Cancel/Back.
- **Fixed Windows EXE signed-in accounts not syncing to Server / Android / Web**: Async `auth_export` with WebView2 retry and vault cookie cache, animated avatar capture on sign-in, and reliable Web/Android `status` refreshes.
- **Push Sync to All Platforms (Web + Android + EXE)**: Server `sync.push` real-time broadcast (`sync:refresh`), full queue flush, and one-tap **Sync All** / **Push Sync to All Platforms** buttons in Home and Settings.
