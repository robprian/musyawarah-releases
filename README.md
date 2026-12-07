# Musyawarah Releases

Official public binary releases for **Musyawarah** (Android APK & Windows EXE).

> This repository hosts compiled release installers and release notes only.

## Latest Release: v1.3.9

### Downloads
- **Android APK:** [Musyawarah-1.3.9.apk](https://github.com/robprian/musyawarah-releases/releases/download/v1.3.9/Musyawarah-1.3.9.apk)
- **Windows EXE:** [Musyawarah-1.3.9.exe](https://github.com/robprian/musyawarah-releases/releases/download/v1.3.9/Musyawarah-1.3.9.exe)

Or browse all releases on the [Releases page](https://github.com/robprian/musyawarah-releases/releases).

### SHA-256 Checksums (`v1.3.9`)
```text
e63eda7de0279c2114c057081a29da5f42364c6dcbd32c159adad879002b9f14  Musyawarah-1.3.9.apk
876da972c7b0f75424a4a25746ab35fcfeda0d4329b4d88338da6d989db0fe5e  Musyawarah-1.3.9.exe
```

### What's New in v1.3.9
- **Direct, WhatsApp-Fast Agent Replies**: Removed the `+3.5 s` post-reply settle delay and unnecessary `/approvals` polling, made Noise links concurrent per `(agent, room)` so group rooms and DMs never block each other, and wired direct-to-`muse.ai` sending on PC/Android in server mode (eliminating the VPS hop when signed in locally).
- **Instant Cancellation**: Sending a new message or pressing **Stop discussion** immediately cancels in-flight/queued replies across Desktop, Android, and Server (`chat_cancel` / `chat.cancel`).
- **Leaner & Smarter Context**: Stabilized system prompt hashes across online/offline changes, trimmed group transcript & memory overhead, and sped up group discussion turn pacing (`1.2 s` gap) while keeping quick checks & greetings single-round.