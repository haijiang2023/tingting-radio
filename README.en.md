# Dingding Radio · TingTing Radio

**Internet Radio / Online Radio Player for Android** · Minimalist e-ink style · MP3 / M3U8 streams

[简体中文](README.md) · [繁體中文](README.zh-Hant.md) · [English](README.en.md)

Dingding Radio (TingTing Radio) is a minimalist, e-ink-style internet radio player for Android. MP3 and M3U8 (HLS) live streams play out of the box, playback continues with the screen off, and there is no account and no ads.

> This repository is for the app introduction, user guide and official APK releases only. **Source code is not included.**

<p align="center">
  <img src="screenshots/skin-1.jpg" width="230" alt="Skin 1">
  <img src="screenshots/skin-2.jpg" width="230" alt="Skin 2">
  <img src="screenshots/skin-3.jpg" width="230" alt="Skin 3">
</p>

## Download

| Item | Details |
|---|---|
| Latest version | [v2026.12.15](https://github.com/haijiang2023/tingting-radio/releases/latest) |
| Package (recommended) | `01-ting-radio-android7-17_armeabi-v7a-v8a-2026.12.15.apk` (~39.7 MB) |
| Package (legacy devices) | `02-ting-radio-android4-9_armeabi-v7a-2026.12.5.apk` (~2.6 MB, still available in the v2026.12.5 release) |
| Requirements | **7.0 (API 24) and above**: armeabi-v7a / arm64-v8a; **4.x (API 17+) – 9**: armeabi-v7a |
| Languages | Follow system + 14 languages: Simplified/Traditional Chinese, English, Español, Deutsch, Français, Русский, Português, Italiano, Ελληνικά, Nederlands, Română, Polski |
| Price | Free, no ads, no sign-in required |

**[⬇ Download the latest APK (GitHub Releases)](https://github.com/haijiang2023/tingting-radio/releases/latest)**

SHA-256 (v2026.12.15):

```
armeabi-v7a / arm64-v8a / Android 7.0+ (main build): F03CB9CCB9D0534B7193591AF8EC2858C3DDAD4E6C21DB1C5BEE154A22108274
```

Verify the checksum after downloading, then install. Most devices should use the **main build**; Android 4.x devices should get the legacy build from the [v2026.12.5 release](https://github.com/haijiang2023/tingting-radio/releases/tag/v2026.12.5).

## What's new (v2026.12.15)

1. New automatic loudness leveling — volume no longer jumps when switching stations;
2. New automatic multi-device sync: pair devices on the same Wi-Fi and stations, groups and favorites merge automatically;
3. New real spectrum animation — the player's spectrum follows the actual audio;
4. Various other improvements and bug fixes.

## Features

- **MP3 & M3U8 support** — the stream format is detected from the URL automatically.
- **M3U8 import** — import station lists from a network URL or a local file.
- **Multiple player screens** — Simple, Compact, Vinyl and Radio skins, including a draggable FM dial.
- **Automatic frequency assignment** — reuse FM slots when stations outnumber them, without dropping stations.
- **Bluetooth controls** — switch stations from a connected Bluetooth device.
- **Multi-device sync** — pair phones / tablets on the same Wi-Fi; stations, groups and favorites merge automatically.
- **Automatic loudness leveling** — evens out volume between stations, so switching no longer jumps from quiet to loud.
- **Real audio spectrum** — the player's spectrum is driven by the actual audio.
- **Keeps playing with the screen off** — foreground media service + wake lock; playback continues when locked or backgrounded.
- **Notification and lock-screen controls** — play, pause, previous, next, stop.
- **Your own station library** — add MP3 / M3U8 stations manually or bulk-import them from the clipboard; edit, move, delete, group, bulk-group and bulk-delete.
- **Favorites and resume** — star the stations you use and return to the last one on cold start.
- **Sleep timer** — stop automatically after 15 / 30 / 60 minutes, or reuse the last duration.
- **Auto skip on failure** — when a stream fails, the app offers a clear message and tries the next station.
- **System volume sync** — the volume bar reads and writes Android media volume directly.
- **Multilingual interface** — follow system or manually pick one of 14 languages. Changes take effect immediately.
- **Paper-and-ink UI** — paper `#F2F2EC` + ink `#16160F`, inverted selection, no colors, gradients or shadows.

## Quick start

1. Download the APK from [Releases](https://github.com/haijiang2023/tingting-radio/releases/latest).
2. Allow “Install unknown apps” on your phone, then install it.
3. Open the app and tap `+` in the top-right corner. Enter a station name and its MP3 / M3U8 URL manually, or bulk-import stations from the clipboard.
4. Tap a station to play. Playback continues after you press the power button, and controls stay available in the notification shade.

Detailed guide (Simplified Chinese): [使用教程](docs/使用教程.md) · FAQ: [常见问题](docs/常见问题.md)

## Ways to add stations

| Method | Best for |
|---|---|
| Add manually | You already know an MP3 direct link or M3U8 URL and want to enter stations one by one |
| Bulk import from clipboard | You have copied several stream URLs and want to parse and import them at once |

You can create a group while adding a station. Groups are optional; the home screen shows a mixed list with groups on top and ungrouped stations below.

## Screenshots

<p align="center">
  <a href="screenshots/library.jpg"><img src="screenshots/library.jpg" width="200" alt="My stations"></a>
  <a href="screenshots/home.jpg"><img src="screenshots/home.jpg" width="200" alt="History"></a>
  <a href="screenshots/lang.jpg"><img src="screenshots/lang.jpg" width="200" alt="Language"></a>
  <a href="screenshots/player.jpg"><img src="screenshots/player.jpg" width="200" alt="Now playing"></a>
</p>

<p align="center">
  My stations · History · Language (14) · Now playing
</p>

## About internet radio and online radio

Dingding Radio (TingTing Radio) is a free **internet radio** and **online radio** player for Android, also known as a streaming radio app or web radio client. It supports MP3 direct links and M3U8 (HLS) live streams, which makes it suitable for music stations, city stations and kids' radio programs. No account, no ads, and all your station data stays on your device.

## Notes

- No station directory or sample stations are built in. Add all stations yourself.
- You provide the stream URLs; third-party streams may expire or be region-restricted.
- Stations, groups, favorites and volume are stored on your device only. Multi-device sync runs directly over your local network and never touches a server. Uninstalling clears them.
- Two builds are published: **armeabi-v7a / arm64-v8a (Android 7.0+)** and **armeabi-v7a (Android 4–9)**.
- Source code is not provided. The app and this repository's content are copyrighted. The APK may be downloaded and installed for personal listening. Do not repackage, modify and redistribute it, or use it commercially.

Official website: <https://www.caicaiapp.com/radio/>

## Feedback

For bugs or feature requests, please open an [Issue](https://github.com/haijiang2023/tingting-radio/issues) and include your phone model, Android version, the station URL and steps to reproduce.

**Keywords**: internet radio, online radio, radio player, streaming radio, HLS radio, M3U8 radio, MP3 radio, Android radio app, free radio app, no ads, e-ink radio player, minimalist radio app, Chinese radio app.

中文關鍵字：網路電台、網路收音機、電台 App、線上廣播。中文关键词：网络电台、网络收音机、电台 App、在线广播。
