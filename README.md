<p align="center">
  <img src="./assets/snuggle-logo.png" alt="Snuggle Musix" width="128" />
</p>

<h1 align="center">Snuggle Musix Desktop</h1>

<p align="center">
  Native desktop music streaming client for <strong>Snuggle Musix</strong>, built in Go with hardware-accelerated rendering and zero Electron overhead.
</p>

<p align="center">
  <strong>Version 1.0.0</strong> · Developed by <strong>Abberant (Prasanna)</strong> ·
  <a href="https://prasanna0705.netlify.app/Snuggle-Musix">Website</a> ·
  <a href="https://github.com/prasanna172605">GitHub</a>
</p>

---

## Overview

**Snuggle Musix Desktop** brings an ad-free YouTube Music experience natively to **Windows**, **macOS**, and **Linux**. Written in Go using `mygo`, it launches quickly, uses minimal memory, and includes desktop-first integrations such as system tray mini-player controls, media keys, synced lyrics, a 10-band equalizer, offline downloads, local MCP AI control, and **Snuggle Connect** for seamless LAN sync with Snuggle Musix on Android.

### Screenshots

| Now Playing & Queue | Full-Screen Album Art | Full-Screen Synced Lyrics |
| :---: | :---: | :---: |
| ![Now Playing](./assets/now-playing.jpg) | ![Full-Screen Album Art](./assets/fullscreen-art.jpg) | ![Full-Screen Synced Lyrics](./assets/fullscreen-lyrics.jpg) |

---

## Features

- **Native Go + GPU UI**: Compiled native binary with hardware-accelerated rendering and fast cold starts.
- **Snuggle Connect (LAN Continuity & Sync)**: Pair with Snuggle Musix Android over local Wi-Fi via a 6-digit code for instant playback handoff, remote control, Google account sync, local & Spotify playlist sync, and podcast progress sync.
- **Full-Screen 3D Art & Synced Lyrics**: Switch between cursor-reactive 3D album artwork and word-synced lyrics with click-to-seek navigation.
- **Podcasts & Library Workspace**: Browse Podcasts, Explore, Home, Library, and Downloads from a unified navigation rail.
- **10-Band Equalizer & Audio Controls**: Real-time 10-band EQ (`31 Hz – 16 kHz`) with presets, loudness normalization, track crossfade, playback speed, and audio output switching.
- **Material You & Dynamic Themes**: Monochrome, Tonal Spot, Vibrant, Expressive, and Gradient palettes with dynamic album artwork color extraction.
- **Offline Cache, Downloads & Listening Stats**: Automatic song caching, offline downloads, on-device listening history & stats, and local MCP AI control.

---

## Building from Source

### Prerequisites

- **Go** `1.27+` (see [go.mod](./go.mod))
- `ffmpeg`, `yt-dlp`, and a JavaScript runtime (such as QuickJS, Node.js, or Bun) on `PATH` (or bundled into `resources/<platform>/bin/`)

### Windows Build

```bash
GOFLAGS="-modfile=$(./scripts/dux-go-modfile.sh)" go tool mygo build -o build -platform windows/amd64
```

Output artifacts are written to `build/` (configured in [mygo.json](./mygo.json)).

### Run Tests

```bash
GOFLAGS="-modfile=$(./scripts/dux-go-modfile.sh)" go test ./...
```

---

## License

This project is licensed under the **GNU General Public License v3.0 (GPL-3.0)** — see [LICENSE](./LICENSE).
