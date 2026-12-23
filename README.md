# Moonridge Podcast Player

A private, offline podcast and audio player built with Hype Apps HAM.

![Moonridge screenshot](store/screenshots/ios-6.9/05-welcome.png)

## Features

- Open local audio files in MP3, M4A, M4B, AAC, OGG, OGA, OPUS, FLAC, WAV, WebM and WEBA formats.
- Resume where you left off — the open file, playback position and speed are saved automatically.
- Playback speed: slide continuously from 0.5× to 4×, or tap a preset (1×, 1.5×, 2×, 3×).
- Scrub with the slider, or jump back or ahead 10 seconds.
- Keep playing when the display is off (background playback).
- Auto-restart (loop) when an episode finishes.
- Recents: jump back to recently played tracks, resuming where you left off.
- Queue: line up several audio files and they play one after another automatically.
- First-run welcome hint pointing to a web search for “LibriVox audiobooks” for free public-domain titles.
- Chapters when the file carries chapter metadata (MP3 ID3, M4A/M4B, OGG/Opus, FLAC, WebM).
- Timed captions from a local WebVTT (`.vtt`) or JSON caption file, with a CC on/off toggle. On Android, the phone's built-in Live Caption (Settings → Accessibility) can also caption audio playing on the device.
- Dark and light themes, for phones and tablets.

## Privacy

- No ads, no in-app purchases, no accounts, and no tracking or analytics.
- No network features: your files and playback state stay on your device, and nothing is sent to any remote server. The optional LibriVox hint opens a web search in your browser only when tapped; the app itself makes no network request.
- Only the audio files you choose through the system file picker are opened; a copy is kept in the app's private storage so playback can resume. Recents and queue entries are stored only in the app's local on-device database.

## Supported formats

Android playback uses the engine's media player and supports MP3, M4A, M4B, AAC, OGG, OGA, OPUS, FLAC, WAV and WebM/WEBA. iOS builds use the system player, which supports MP3, M4A/M4B, AAC, FLAC and WAV.

## Project structure

| Path | Purpose |
| --- | --- |
| `app/index.ham` | The app screen (HAM). |
| `hype.toml` | Hype project config: app name, bundle id, version, app folder and icon. |
| `store/` | Store listing metadata, icons, feature graphic and screenshots. |
| `LICENSE` | Apache License 2.0 (source code; the Moonridge name and icon are not licensed as trademarks). |

## Building

Requires Hype Apps CLI 1.0.4 or later (engine f55a10f or later).

```sh
hype check .
hype run android
hype build android --apk
```

Store builds (publishing uses your own Hype Apps license and store accounts; signing keys and credentials are not part of this repository):

```sh
hype build android    # .aab for Google Play
hype build ios        # .ipa for the App Store (requires macOS with Xcode)
```

## License

Apache License 2.0 — see `LICENSE`.
