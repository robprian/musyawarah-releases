# Musyawarah Releases

Official public binary releases for **Musyawarah** (Android APK & Windows EXE).

> This repository hosts compiled release installers and release notes only.

## Latest Release: v1.3.3

### Downloads
- **Android APK:** [Musyawarah-1.3.3.apk](https://github.com/robprian/musyawarah-releases/releases/download/v1.3.3/Musyawarah-1.3.3.apk)
- **Windows EXE:** [Musyawarah-1.3.3.exe](https://github.com/robprian/musyawarah-releases/releases/download/v1.3.3/Musyawarah-1.3.3.exe)

Or browse all releases on the [Releases page](https://github.com/robprian/musyawarah-releases/releases).

### SHA-256 Checksums (`v1.3.3`)
```text
93b6db7b4ff2c4f4f6e5f09ac0706f6638929aeb41451fd166a94097df03ba3c  Musyawarah-1.3.3.apk
5dc45034adfee7e542d9d20cf9b01cd31d61d2e028ead8f785fe91b56d19003f  Musyawarah-1.3.3.exe
```

### What's New in v1.3.3
- **Fix for missing agent replies (`"Agent has not answered here"`)**: fixed Android `JSONObject.optString` / `optBoolean` JSON `null` handling (`"null"` string / false `is_thread`) that caused `ThreadScope` to drop DM and group replies, fixed WebSocket short-timeout mid-frame tearing, eliminated `fetchPendingApproval` / `subAfterSend` races on new group side chats, and added automatic pre-ack connection drop retry.
- **Native Android edge-to-edge fullscreen + full UI/UX rebuild** (from v1.3.2): clean surface cards across dark/light modes, safe-area inset handling, collapsible chat options & task forms, and unified bottom-sheet modals.
- **Auto-detect version updates**: checks public releases automatically with one-tap Android APK install & Windows EXE download.
