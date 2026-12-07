# Musyawarah Releases

Official public binary releases for **Musyawarah** (Android APK & Windows EXE).

> This repository hosts compiled release installers and release notes only.

## Latest Release: v1.3.12

### Downloads
- **Android APK:** [Musyawarah-1.3.12.apk](https://github.com/robprian/musyawarah-releases/releases/download/v1.3.12/Musyawarah-1.3.12.apk)
- **Windows EXE:** [Musyawarah-1.3.12.exe](https://github.com/robprian/musyawarah-releases/releases/download/v1.3.12/Musyawarah-1.3.12.exe)

Or browse all releases on the [Releases page](https://github.com/robprian/musyawarah-releases/releases).

### SHA-256 Checksums (`v1.3.12`)
``text
127623f7dc6cfef5217117a18c3ee7910259f378584950c56f0a6afd8d6f4019  Musyawarah-1.3.12.apk
b113fe2e7372659980debf6ea398671ac840deadd3ef7489b01c5e086c090ccf  Musyawarah-1.3.12.exe
``

### What's New in v1.3.12
- **Fixed `PASSPASSPASS` Stream Duplication Slop:** Locked each `muse.ai` Noise reply to a single active subscription stream ID, retired superseded subscription IDs, and deduplicated `delta.message_done` payloads across Windows Desktop, Server, Web, and Android APK so repeated chunks never concatenate into `PASSPASSPASS\n\nPASS\n\nPASS`.
- **Anti-Slop Group Discussions & Smart Convergence:** Hardened `isPass`, `isAgree`, `hiddenMsg`, and `cleanChatDisplay` against duplicated tokens/paragraphs, prevented agents from repeating identical answers across discussion rounds, stopped empty Mufakat loops cleanly within 1-4 focused rounds, and tightened system/discussion prompts to skip filler preambles.