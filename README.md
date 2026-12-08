# Musyawarah Releases

Official public binary releases for **Musyawarah** (Android APK, Windows EXE, and Linux Server/Web bundle).

> This repository hosts compiled release installers and release notes only.

## Latest Release: v1.3.15

### Downloads
- **Android APK:** [Musyawarah-1.3.15.apk](https://github.com/robprian/musyawarah-releases/releases/download/v1.3.15/Musyawarah-1.3.15.apk)
- **Windows EXE:** [Musyawarah-1.3.15.exe](https://github.com/robprian/musyawarah-releases/releases/download/v1.3.15/Musyawarah-1.3.15.exe)
- **Linux Server / Web:** [musyawarah-server-1.3.15.tar.gz](https://github.com/robprian/musyawarah-releases/releases/download/v1.3.15/musyawarah-server-1.3.15.tar.gz)

Or browse all releases on the [Releases page](https://github.com/robprian/musyawarah-releases/releases).

### SHA-256 Checksums (`v1.3.15`)
```text
b68a7a8e62283831b48f03fe1b0f10d9122b215a8a05a13f0d7e400d786224ea  Musyawarah-1.3.15.apk
edd4df3b34842d3fb69204f21569f159d142ffabe4d0b6490844a41aa06b71a2  Musyawarah-1.3.15.exe
4960c0e158190267e0a06e241a219c7d8efdcd6aecbb139165c6478c51e92a9b  musyawarah-server-1.3.15.tar.gz
```

### What's New in v1.3.15
- **Sticky Healthy Proxy (Zero Unnecessary Rotation):** Keeps a clean, responsive active proxy (<= 3500ms) sticky across refreshes, liveness checks, and transient hiccups; switches only when confirmed dead or degraded across consecutive checks, and remembers lastProxy on restart.
- **US + Residential Clean Proxy Priority:** Scrapes US-first feeds (proxyscrape-us, geonode-us), enriches verified proxies with country + residential/datacenter classification, ranks by US + Residential + Clean + Latency, and shows Country & Type badges in Settings.