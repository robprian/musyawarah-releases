# Musyawarah Releases

Official public binary releases for **Musyawarah** (Android APK & Windows EXE).

> This repository hosts compiled release installers and release notes only.

## Latest Release: v1.3.5

### Downloads
- **Android APK:** [Musyawarah-1.3.5.apk](https://github.com/robprian/musyawarah-releases/releases/download/v1.3.5/Musyawarah-1.3.5.apk)
- **Windows EXE:** [Musyawarah-1.3.5.exe](https://github.com/robprian/musyawarah-releases/releases/download/v1.3.5/Musyawarah-1.3.5.exe)

Or browse all releases on the [Releases page](https://github.com/robprian/musyawarah-releases/releases).

### SHA-256 Checksums (`v1.3.5`)
```text
7df7d74a3bcec54b7d5656ed42e6d55562d03a914c4ad12bf86c46f07ed9b7e3  Musyawarah-1.3.5.apk
2e73ec6fab6aed88fee747c69f089598ac19ea77432d6ba161c2a7d6ef7dd713  Musyawarah-1.3.5.exe
```

### What's New in v1.3.5
- **Web no longer blank**: CSP now allows WebSocket, and the initial sync wait dropped from 60 s to 4 s.
- **Faster web**: HTML/JS/CSS served gzip-compressed; parallel avatar and sign-in sync, cached avatar uploads.
- **Animated avatars load fully**: HTTP Range support for videos, preload and poster fallback.
- **Secure login**: apps require https:// for internet servers (http only on local networks) when signing in with username and password.
- **Android icon**: adaptive launcher icon with a solid background (plus themed icon), no more mixed black/white corners.
