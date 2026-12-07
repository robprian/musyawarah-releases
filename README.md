# Musyawarah Releases

Official public binary releases for **Musyawarah** (Android APK & Windows EXE).

> This repository hosts compiled release installers and release notes only.

## Latest Release: v1.3.4

### Downloads
- **Android APK:** [Musyawarah-1.3.4.apk](https://github.com/robprian/musyawarah-releases/releases/download/v1.3.4/Musyawarah-1.3.4.apk)
- **Windows EXE:** [Musyawarah-1.3.4.exe](https://github.com/robprian/musyawarah-releases/releases/download/v1.3.4/Musyawarah-1.3.4.exe)

Or browse all releases on the [Releases page](https://github.com/robprian/musyawarah-releases/releases).

### SHA-256 Checksums (`v1.3.4`)
```text
539da555748014f6b75afe94d5bedfac5c18ed1506d982f9170e36aa90fcd733  Musyawarah-1.3.4.apk
5343018169c764195cf45676b258fa0d9bd25b2d18454fb1d5bd49817afcf2ad  Musyawarah-1.3.4.exe
```

### What's New in v1.3.4
- **Multi-user server login & isolated persistence**: Sign in with server username/email + password from Android, Windows, or Web. All memories, skills, groups, chats, agent identities, and muse.ai sessions persist per user on the server, plus an Admin Users panel in Settings.
- **Quote / Reply messages in chat**: Quote any message (agent or boss), preview the quoted snippet in the composer, jump back to the original message on tap, and pass reply context directly to agents.
- **Form layout & help-text polish**: Eliminated overlapping inline help text, overflowing checkboxes, and clipped placeholders across forms and modals on mobile and desktop.
- **Stronger muse.ai reply reliability (`"has not answered here"` fix)**: Per-stream JSON line buffering (`\n` + SSE `data:` + flush on stream end), verified main-chat `subscribeAndSettle`, active 15s WebSocket ping keepalive, extended idle/hard deadlines, throttled `/approvals` checks, richer `message_done` text extraction, and automatic post-ack reconnect recovery.
