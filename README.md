# Musyawarah Releases

Official public binary releases for **Musyawarah** (Android APK & Windows EXE).

> This repository hosts compiled release installers and release notes only.

## Latest Release: v1.3.2

### Downloads
- **Android APK:** [Musyawarah-1.3.2.apk](https://github.com/robprian/musyawarah-releases/releases/download/v1.3.2/Musyawarah-1.3.2.apk)
- **Windows EXE:** [Musyawarah-1.3.2.exe](https://github.com/robprian/musyawarah-releases/releases/download/v1.3.2/Musyawarah-1.3.2.exe)

Or browse all releases on the [Releases page](https://github.com/robprian/musyawarah-releases/releases).

### SHA-256 Checksums (`v1.3.2`)
```text
271d09b1657b2a64e008b72745fb54359bc13917a9d7dc2c6b5132974187b4ae  Musyawarah-1.3.2.apk
7eb9e2d5d10cb0e278a768582c5fb946ee999da42cb06e8d0911bdf468b99d6c  Musyawarah-1.3.2.exe
```

### What's New in v1.3.2
- **Native Android edge-to-edge fullscreen**: uses `WindowCompat` + `WindowInsetsCompat` (`systemBars`, `displayCutout`, `ime`) to prevent Android status bar / cutout / gesture bar overlap and keep the chat composer flush above the soft keyboard.
- **Full UI/UX rebuild**: clean flat-elevated surface & card design across dark and light modes (with matching Android system bar icons), redesigned Task/Memory/Skill cards, slide-over drawers, collapsible task & chat headers, auto-growing chat composer dock, and unified bottom-sheet modals.
- **Auto-detect version updates**: checks public releases automatically, shows update banner & changelog in Settings > Updates, and supports one-tap Android APK download & install.
