# Podcasts Offline — Android APK Downloads (YouTube to Offline Podcast App)

**Podcasts Offline** — a free, open-source, ad-free Android app that turns any YouTube channel into a lightweight, **100% offline audio podcast feed**.

Download long-form YouTube interviews, tech talks, lectures, and video essays as compact **OPUS, M4A, or MP3** audio files and listen anywhere with **background and lockscreen playback** — no YouTube Premium, no Google account, no API keys, and no mobile data drain.

> **Minimum requirement:** Android 8.0 (Oreo, API 26) or higher.  
> **Support development:** [Donate via PayPal (paypal.me/dkglt)](https://paypal.me/dkglt)

---

## Which APK Should I Download? (Differences Between the APKs)

Each release folder (for example, [`v1.0.1/`](./v1.0.1)) contains **4 architecture-specific (ABI) APK builds**. Because *Podcasts Offline* bundles native `yt-dlp` and `FFmpeg` binaries for on-device audio extraction, splitting the build by CPU architecture keeps each download much smaller than a single universal APK.

All 4 APKs have the **exact same features** — the only difference is the CPU architecture they target:

| APK File | CPU Architecture (ABI) | Approx. Size | Best For |
| :--- | :--- | :---: | :--- |
| **`app-arm64-v8a-release.apk`** ⭐ | 64-bit ARM (`arm64-v8a`) | ~57 MB | **Most users.** Nearly all modern Android phones and tablets (Samsung Galaxy, Google Pixel, Xiaomi, OnePlus, Motorola, etc.). |
| **`app-armeabi-v7a-release.apk`** | 32-bit ARM (`armeabi-v7a`) | ~51 MB | Older or entry-level 32-bit Android phones and tablets. |
| **`app-x86_64-release.apk`** | 64-bit Intel / AMD (`x86_64`) | ~60 MB | Chromebooks (ChromeOS), Windows Subsystem for Android (WSA), Android-x86 PCs, and 64-bit Android emulators. |
| **`app-x86-release.apk`** | 32-bit Intel / AMD (`x86`) | ~56 MB | Older 32-bit Intel-based Android tablets and 32-bit Android emulators. |

### Not sure which APK to choose?
1. Open the **latest version folder** in this repository (e.g., [`v1.0.1/`](./v1.0.1)).
2. Download **`app-arm64-v8a-release.apk`** first — it works on 95%+ of Android devices.
3. If Android shows an incompatibility or *"App not installed"* error, try **`app-armeabi-v7a-release.apk`** (for older phones) or **`app-x86_64-release.apk`** (for Chromebooks/emulators).
4. Once installed, the app's built-in updater automatically detects your device's CPU architecture and downloads the right APK for future updates.

---

## Key Features

### 1. Subscribe to Any YouTube Channel Without Login or API Keys
- Add channels using a **YouTube channel URL**, an **`@handle`** (e.g., `@lexfridman`), or a raw **`UC…` channel ID**.
- Automatically fetches the channel name, avatar, and **15 latest videos** (with durations) via YouTube's public RSS feeds — no Google sign-in and no YouTube Data API key required.

<p align="center">
  <img src="./screenshots/01-add-youtube-channel.png" alt="Add YouTube channel dialog in Podcasts Offline using @handle and group selection" width="280" />
</p>

### 2. Custom Topic Groups & Clean Channel Organization
- Create, rename, and delete custom groups such as **Tech**, **History**, **Science**, or **Comedy**.
- Filter your feed with one-tap group chips, move channels between groups anytime, and expand or collapse channel cards to browse recent episodes cleanly.

<p align="center">
  <img src="./screenshots/02-custom-topic-groups.png" alt="Channels organized into Tech, Science, and History topic groups with filter chips" width="280" />
</p>

### 3. On-Device YouTube Audio Downloader (`yt-dlp` + `FFmpeg`)
- Extracts audio directly on your phone using `youtubedl-android` (`yt-dlp` + `FFmpeg`) — no external converter websites or third-party servers.
- Reliable background downloading powered by Android **WorkManager** with live percentage progress, foreground download notifications, download queuing, cancel, and one-tap retry on failure.

<p align="center">
  <img src="./screenshots/03-download-episodes.png" alt="Expanded YouTube channel feed showing saved episodes, active download progress, queued items, and one-tap audio download" width="280" />
</p>

### 4. Flexible Audio Formats & Bitrates for Maximum Storage Savings
Choose the exact balance of audio quality and file size in Settings:
- **OPUS (`.opus`)** — Best compression (~29 MB/hour at 64 kbps), ideal for spoken-word podcasts.
- **M4A (`.m4a`)** — Efficient AAC audio with broad Android and car stereo compatibility.
- **MP3 (`.mp3`)** — Universal compatibility across virtually every media player and device.
- **5 Bitrate Presets:** `48 kbps` (~22 MB/hr), `64 kbps` (~29 MB/hr), `96 kbps` (~43 MB/hr), `128 kbps` (~58 MB/hr), and `192 kbps` (~86 MB/hr).

<p align="center">
  <img src="./screenshots/04-audio-format-bitrate.png" alt="Audio Format (OPUS, M4A, MP3) and Audio Bitrate settings with estimated MB per hour" width="280" />
</p>

### 5. Built-In Offline Podcast Player with Background & Lockscreen Playback
- Powered by **AndroidX Media3 (ExoPlayer + MediaSession)** for seamless background playback, lockscreen controls, speech-optimized audio focus, and automatic pause when headphones disconnect.
- **Persistent Mini-Player Bar** with artwork, episode title, live progress bar, play/pause, and dismiss controls.
- **Expanded Player Sheet** with a scrubbable seek bar, **-10s / +30s** podcast skip buttons, and one-tap file deletion.
- **Variable Playback Speed:** `0.75x`, `1.0x`, `1.25x`, `1.5x`, `1.75x`, and `2.0x`.
- **Remember Playback Position:** Automatically saves your spot and resumes each episode right where you left off.

<p align="center">
  <img src="./screenshots/05-offline-podcast-player.png" alt="Built-in offline podcast player sheet with playback speed, -10s/+30s skip buttons, and scrubbable seek bar" width="280" />
</p>

### 6. Real Audio Files Stored in Your Public `Music` Folder
- Every downloaded episode is saved to `Music/PodcastsOffline/<Group>/<Channel>/` via Android MediaStore.
- You fully own your audio files: open them in any external music/podcast player, copy them to a USB drive for your car, or share them directly. Removing a channel from the app keeps your already-downloaded files intact.

### 7. Dedicated Downloads & Storage Manager
- Track **Active & Queued** downloads with real-time progress bars, cancel, and retry buttons.
- Browse your **Saved Offline** library with total episode count and storage used, plus quick actions to **Play**, **Open in External App**, **Share**, or **Delete**.

<p align="center">
  <img src="./screenshots/06-downloads-storage-manager.png" alt="Downloads Manager showing active progress, saved offline episodes in Music/PodcastsOffline, external player/share actions, and mini-player bar" width="280" />
</p>

### 8. Auto-Refresh, One-Tap `yt-dlp` Updates & Built-In App Updater
- Enable **Check channels on app load** to automatically pull new episodes when you open the app, or refresh individual channels or all channels manually.
- Update the embedded **`yt-dlp` engine** (**Stable** or **Nightly**) directly inside **Settings** with one tap — no need to wait for an app update if YouTube changes its extractor.
- Check for and install **new app releases** directly inside **Settings** with automatic architecture (ABI) matching from this repository.

<p align="center">
  <img src="./screenshots/07-auto-updates-ytdlp-engine.png" alt="Settings screen showing auto-check on load, save folder path, one-tap yt-dlp Stable/Nightly updates, and in-app APK updater" width="280" />
</p>

### 9. Modern Material 3 UI, Dark Mode & Multi-Language Support
- Switch instantly between **Light** and **Dark** themes.
- Adaptive Material 3 (Jetpack Compose) layout optimized for both **portrait** and **landscape** screens.
- Built-in instant language switching for **English**, **Lietuvių (Lithuanian)**, and **Русский (Russian)**.

<p align="center">
  <img src="./screenshots/08-dark-mode-languages.png" alt="Podcasts Offline Dark Mode showing instant English, Lithuanian, and Russian language switching and theme toggle" width="280" />
</p>

### 10. 100% Free, Ad-Free & Private
- No ads, no subscriptions, no accounts, and no analytics or cloud tracking. All subscriptions, playback positions, and settings stay locally on your device.

---

## How to Install & Use

### 1. Download & Install the APK
1. Open the latest release folder in this repository (e.g., [`v1.0.1/`](./v1.0.1)).
2. Tap the APK for your device (most users should choose **`app-arm64-v8a-release.apk`**) and download it.
3. Open the downloaded `.apk` file on your Android device.
4. If prompted, allow your browser or file manager to **Install unknown apps**, then tap **Install**.

### 2. Add Your First YouTube Channel
1. Open **Podcasts Offline** on the **Channels** tab.
2. Tap **Add channel** (`+`).
3. Paste a YouTube channel URL (e.g., `https://youtube.com/@lexfridman`), an `@handle`, or a `UC…` channel ID.
4. Select an existing **Group** (or create custom groups anytime via **Manage groups**) and tap **Add**.
5. The app will automatically fetch the channel's 15 most recent videos.

### 3. Configure Format, Bitrate & Preferences (Optional)
1. Switch to the **Settings** tab.
2. Pick your preferred **Audio Format** (`OPUS`, `M4A`, or `MP3`) and **Audio Bitrate** (`48`–`192 kbps`).
3. Customize **App Language**, **Theme** (Light/Dark), **Remember playback position**, and **Check channels on app load**.

### 4. Download Episodes for Offline Listening
1. On the **Channels** tab, tap a channel card to expand its recent videos.
2. Tap **Download audio** next to any episode you want to save offline.
3. Track progress in the **Downloads** tab (or in your Android notification shade). You can queue multiple episodes, cancel active downloads, or retry failed ones.

### 5. Listen Offline Anywhere
1. Tap any saved episode in the **Channels** or **Downloads** tab to start playing immediately in the built-in offline player.
2. Tap the bottom mini-player to open the full player with **-10s / +30s** skip, **0.75x–2.0x** speed controls, and a seek bar.
3. Lock your screen or switch apps — playback continues seamlessly in the background.
4. Prefer another player? Use the menu on any downloaded episode to **Open** it in an external app or **Share** it, or access the files directly in `Music/PodcastsOffline/<Group>/<Channel>/`.

### 6. Keep the App & Download Engine Up to Date
- **App updates:** Go to **Settings → Check for app updates** to automatically download and install the latest compatible APK from this repository.
- **Download engine updates:** If a YouTube download ever fails due to a YouTube change, go to **Settings → yt-dlp Download Engine** and tap **Update yt-dlp (Stable)** (or **Nightly**).

---

## Repository Structure

This repository hosts pre-built `.apk` artifacts organized by release version:

```text
v1.0.1/
├── app-arm64-v8a-release.apk
├── app-armeabi-v7a-release.apk
├── app-x86-release.apk
└── app-x86_64-release.apk
v1.0.0/
└── ...
```

---

## Support Development

*Podcasts Offline* is 100% free, open-source, and ad-free. If you find it useful, you can support ongoing development and maintenance via PayPal:

[![Donate via PayPal](https://img.shields.io/badge/Donate-PayPal-00457C?style=for-the-badge&logo=paypal&logoColor=white)](https://paypal.me/dkglt)

Direct link: **[paypal.me/dkglt](https://paypal.me/dkglt)**
