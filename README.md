# TuxMusic

<p align="center">
  <img src="tuxmusic.png" alt="TuxMusic logo" width="280">
</p>

**Your Music. Your Library. Your Way.**

![Rust](https://img.shields.io/badge/Written%20in-Rust-orange?logo=rust&logoColor=white)
![Platform](https://img.shields.io/badge/Platform-Linux-blue?logo=linux&logoColor=white)
![Debian](https://img.shields.io/badge/Debian-13-A81D33?logo=debian&logoColor=white)
![Ubuntu](https://img.shields.io/badge/Ubuntu-26.04-E95420?logo=ubuntu&logoColor=white)
![Fedora](https://img.shields.io/badge/Fedora-45-51A2DA?logo=fedora&logoColor=white)
![Arch](https://img.shields.io/badge/Arch-rolling-1793D1?logo=archlinux&logoColor=white)
![License](https://img.shields.io/badge/License-Free%20for%20personal%20use-green)
![Downloads](https://img.shields.io/github/downloads/ObsidianRiftStudios/TuxMusic-releases/total?label=Downloads)

**[Download TuxMusic](https://github.com/ObsidianRiftStudios/TuxMusic-releases/releases)** · [Obsidian Rift Studios](https://obsidianrift.net/) · [Support](mailto:support@obsidianrift.net)

TuxMusic is a comprehensive music player and library manager built in Rust for Linux. Designed for music enthusiasts, collectors and listeners who want more control over their digital music collections, it brings advanced library management, high-fidelity playback, audio analysis and a highly customizable listening experience together in one application.

Whether your collection lives on your desktop, a NAS or a network share, TuxMusic helps you discover, organize, improve and enjoy it. Your library database and audio analysis are handled locally, with optional online integrations for metadata, lyrics, radio and scrobbling.

<p align="center">
  <a href="https://raw.githubusercontent.com/ObsidianRiftStudios/TuxMusic-releases/main/screenshots/now_playing.png"><img src="screenshots/now_playing.png" alt="TuxMusic — Now Playing" width="700"></a>
</p>

<p align="center"><sub>TuxMusic — Now Playing — click to view full size.</sub></p>

## Highlights

| Feature | What it brings to your listening experience |
| --- | --- |
| High&#8209;fidelity&nbsp;audio | Bit-Perfect and other playback modes, PipeWire and exclusive ALSA output, and a configurable DSP chain. |
| **Signal&nbsp;Path** | See exactly how your audio is processed from source to output, with a clear view of the signal chain for high-fidelity and bit-perfect listening. |
| **18&#8209;band&nbsp;equalizer** | Fine-tune your sound with selectable 10- or 18-band EQ, custom presets, live frequency response and spectrum displays, peak meters, automatic headroom and optional linear-phase processing. |
| Powerful&nbsp;music&nbsp;library | Live local and network library indexing, advanced searches, smart lists and optional TuxQuery integration. |
| Truth&nbsp;Check | Identify potentially fake lossless, upsampled or padded audio using quality analysis and spectrograms. |
| Music&nbsp;Galaxy | Explore your collection through sound-based relationships and discover similar tracks. |
| Whole&#8209;home&nbsp;audio | Play to DLNA devices, serve your library, and control playback from a phone browser. |
| Personalization | 17 built-in skins, 16 built-in visualizers, custom layouts and a full-screen Jukebox. |

## Features

### Music library and discovery

- Scan local folders and SMB/NFS network shares, with live updates as files change. Optional [TuxQuery](https://github.com/ObsidianRiftStudios/TuxQuery-releases) integration accelerates scanning and helps detect changes on network shares.
- Browse by artist, album, genre, year, folder, rating and recently added, using album and track views, a Column Browser or a Thumbnail Browser.
- Customize, reorder and resize columns, with per-view settings and multi-level sorting.
- Use advanced searches and search operators such as `rating:`, `plays:`, `lastplayed:` and `truth:suspect`, plus search history, saved searches and rule-based smart lists.
- Create playlists, reorder Now Playing by dragging tracks, and stop playback after the current track.
- Track ratings, favorites, play counts, last-played dates and listening history. Plays are counted after one quarter of a track.
- Review library statistics, find duplicates and missing artwork, check existing artwork and safely remove missing-file entries.
- Exclude selected files and folders, drag music into the player, or open tracks directly from your file manager.

<p align="center">
  <a href="https://raw.githubusercontent.com/ObsidianRiftStudios/TuxMusic-releases/main/screenshots/advanced_search.png"><img src="screenshots/advanced_search.png" alt="Advanced search" width="340"></a>
  <a href="https://raw.githubusercontent.com/ObsidianRiftStudios/TuxMusic-releases/main/screenshots/track_context.png"><img src="screenshots/track_context.png" alt="Track context menu" width="340"></a>
</p>

<p align="center"><sub>Advanced search &nbsp;·&nbsp; Track context menu — click to view full size.</sub></p>

### High-fidelity playback and audio control

- Five playback modes: Standard, High Fidelity, Bit-Perfect, Enhanced DSP and Custom.
- PipeWire output or exclusive hardware access through ALSA.
- Configurable 10- or 18-band equalizer with custom presets, live EQ curve and spectrum, peak meters, preamp, automatic headroom and optional linear-phase processing.
- ReplayGain track, album and smart leveling; crossfade; headphone crossfeed; balance; mono; tempo and pitch controls; silence skipping.
- Signal Path window to inspect the processing applied between the source and audio output.
- Internet radio with a station directory and saved stations, plus rule-based Auto-DJ.

<p align="center">
  <a href="https://raw.githubusercontent.com/ObsidianRiftStudios/TuxMusic-releases/main/screenshots/signal_path.png"><img src="screenshots/signal_path.png" alt="Signal Path" width="340"></a>
  <a href="https://raw.githubusercontent.com/ObsidianRiftStudios/TuxMusic-releases/main/screenshots/18-band_eq.png"><img src="screenshots/18-band_eq.png" alt="18-band equalizer" width="340"></a>
</p>

<p align="center"><sub>Signal Path &nbsp;·&nbsp; 18-band equalizer — click to view full size.</sub></p>

### Audio formats

Built-in playback supports common formats including FLAC, MP3, AAC, M4A, Ogg, Opus, WAV and AIFF. Installing optional FFmpeg extends playback support to formats including WMA, WavPack, APE and DSD.

<p align="center">
  <a href="https://raw.githubusercontent.com/ObsidianRiftStudios/TuxMusic-releases/main/screenshots/radio.png"><img src="screenshots/radio.png" alt="Internet radio" width="480"></a>
</p>

<p align="center"><sub>Internet radio — click to view full size.</sub></p>

### Metadata, artwork and lyrics

- Edit tags directly in the track list or in the full tag editor, including multiple picture types, lyrics and additional fields.
- Retrieve metadata from MusicBrainz, artwork from Cover Art Archive (up to 1200 px), lyrics from LRCLIB and optional Discogs metadata using your own token.
- Batch-tag files using filenames and common naming patterns.
- Display embedded lyrics, external `.lrc` files or LRCLIB lyrics, with synchronized scrolling when timing information is available.
- View artist images and biographies from Wikipedia.
- Analyze volume and write ReplayGain 2.0 tags; explore a Moodbar-style colored wavebar.

<p align="center">
  <a href="https://raw.githubusercontent.com/ObsidianRiftStudios/TuxMusic-releases/main/screenshots/tag_editor.png"><img src="screenshots/tag_editor.png" alt="Tag editor" width="480"></a>
</p>

<p align="center"><sub>Tag editor — click to view full size.</sub></p>

### Audio quality and file organization

- **Truth Check:** inspect lossless audio for signs of lossy sources, upsampling or padding, with spectrograms for further review. Analysis results are indicators, not definitive proof of a recording's provenance.
- **Music Galaxy:** map tracks by sound, explore paths through your collection and find similar songs.
- **Organize Files and Convert:** move, rename and convert tracks using your own naming patterns.
- **Incoming folder:** an opt-in workflow that analyzes new lossless files, extracts ZIP archives, adds volume tags, organizes music, holds back duplicates and provides undo support.

<p align="center">
  <a href="https://raw.githubusercontent.com/ObsidianRiftStudios/TuxMusic-releases/main/screenshots/truth_check.png"><img src="screenshots/truth_check.png" alt="Truth Check" width="480"></a>
</p>

<p align="center"><sub>Truth Check — click to view full size.</sub></p>

### Make TuxMusic your own

- 17 built-in skins, including light and high-contrast options, plus custom skin packs with images and configuration files.
- Skins can customize panels, controls, visual effects, audio visualizations and the Jukebox cabinet.
- Clickable Wavebar, 16 built-in visualizers and support for custom shader-based visualizers.
- Rearrange panels, use floating windows, save layouts and switch among full, compact and mini player sizes.
- Customize fonts, text sizes and logos, including seasonal holiday artwork.

### Jukebox

Turn your music library into a full-screen interactive Jukebox on any display. Create and share custom song-card designs, generate random mix pages by decade, year, genre or artist, and select music with numbered buttons. Guest mode lets visitors choose songs while restricting access to other player functions.

<p align="center">
  <a href="https://raw.githubusercontent.com/ObsidianRiftStudios/TuxMusic-releases/main/screenshots/jukebox.png"><img src="screenshots/jukebox.png" alt="Jukebox" width="340"></a>
  <a href="https://raw.githubusercontent.com/ObsidianRiftStudios/TuxMusic-releases/main/screenshots/jukebox_full.png"><img src="screenshots/jukebox_full.png" alt="Full-screen Jukebox" width="340"></a>
</p>

<p align="center"><sub>Jukebox &nbsp;·&nbsp; Full-screen Jukebox — click to view full size.</sub></p>

### Audio CDs

Play audio CDs directly or rip them to ten supported formats. Choose careful or fast reading, retrieve disc metadata from MusicBrainz, define filename patterns, calculate ReplayGain during ripping and optionally create a single-file rip with a cue sheet. A completion sound lets you know when ripping finishes.

<p align="center">
  <a href="https://raw.githubusercontent.com/ObsidianRiftStudios/TuxMusic-releases/main/screenshots/audio_cd.png"><img src="screenshots/audio_cd.png" alt="Audio CD playback and ripping" width="480"></a>
</p>

<p align="center"><sub>Audio CD playback and ripping — click to view full size.</sub></p>

### Audiobooks and podcasts

- **Audiobooks:** separate audiobook folders, series grouping, chapters, variable playback speed, sleep timer, bookmarks and progress tracking.
- **Podcasts:** directory search, subscriptions, streaming and downloading, configurable skip intervals, variable speed, automatic downloads and OPML import/export.

<p align="center">
  <a href="https://raw.githubusercontent.com/ObsidianRiftStudios/TuxMusic-releases/main/screenshots/podcast.png"><img src="screenshots/podcast.png" alt="Podcasts" width="480"></a>
</p>

<p align="center"><sub>Podcasts — click to view full size.</sub></p>

### Music throughout your home

- Discover and play to UPnP AV/DLNA speakers, receivers and televisions, with per-device format selection, volume, artwork, playback information and Up Next.
- Run a media server to let compatible devices browse and search your library. Monitor transfers, review recent activity and stop or block devices.
- Convert audio as it is sent, including FLAC, WAV, MP3 at 320 kbit/s or a format suited to the receiving device.
- Use **Phone Remote** to control playback, search and queue tracks from a phone's browser, connected via QR code without a separate app.
- **Send to Device** copies music to MTP phones, memory cards, USB drives, folders or a phone browser over Wi-Fi, with optional conversion, artwork, lyrics and playlists.
- Play another TuxMusic library over the network and discover/connect SMB and NFS shares from inside the application.

<p align="center">
  <a href="https://raw.githubusercontent.com/ObsidianRiftStudios/TuxMusic-releases/main/screenshots/casting.png"><img src="screenshots/casting.png" alt="Network playback and casting" width="480"></a>
</p>

<p align="center"><sub>Network playback and casting — click to view full size.</sub></p>

### Linux desktop integration

- MPRIS desktop controls and widgets; configurable hotkeys and KDE system-wide shortcuts.
- System tray, close-to-tray, track notifications, file-type handling and an option to make TuxMusic the default music player.
- Optional ListenBrainz and Last.fm scrobbling, with queued plays retained until they can be sent.
- Searchable built-in help (`F1`) with current hotkeys and a Message Log for troubleshooting.

Command-line playback controls:

```bash
tuxmusic --play-pause
tuxmusic --next
tuxmusic --previous
tuxmusic --stop
```

# Download and installation

Download the package for your system, and its `.sha256` file, from the [latest release](https://github.com/ObsidianRiftStudios/TuxMusic-releases/releases/latest).

| Your system | Package | Install with |
|---|---|---|
| Debian 13, Ubuntu 26.04 | `.deb` | `sudo apt install ./tuxmusic_*_amd64.deb` |
| Fedora 45, Ultramarine 45 | `.rpm` | `sudo dnf install ./tuxmusic-*.x86_64.rpm` |
| Arch, CachyOS, EndeavourOS | `.pkg.tar.zst` | `sudo pacman -U ./tuxmusic-*-x86_64.pkg.tar.zst` |

All packages are for 64-bit x86 computers. Run the install command in the folder that holds the download.

- **Fedora:** the package needs Fedora 45's system libraries and will not run on older releases.
- **Arch-based systems:** update your system first. A distribution that trails behind Arch, such as Manjaro, may not yet have the libraries the package needs.
- **Testing:** development has been on Debian 13 with KDE Plasma under Wayland. The Fedora and Arch packages are new and have had less testing.

To check a download, run this in the same folder. Each file it checks should be reported as `OK`:

```bash
sha256sum -c tuxmusic*.sha256
```

Launch TuxMusic from your application menu or run `tuxmusic` in a terminal. It asks you to accept the license agreement the first time, unless you already accepted it while installing. Press `F1` for the built-in help.

### FFmpeg (optional)

With FFmpeg, TuxMusic plays more formats (such as WMA, WavPack, APE and DSD) and internet radio. It is not included in TuxMusic. It uses the FFmpeg on your computer, including one you built yourself.

- **Debian, Ubuntu, and Fedora:** installing TuxMusic normally brings in FFmpeg. If it did not, run `sudo apt install ffmpeg` on Debian, or `sudo dnf install ffmpeg-free` on Fedora.
- **Arch:** run `sudo pacman -S ffmpeg`.


## Privacy and online services

Your music library, audio analysis and listening history are managed on your computer. Online features communicate with the services you choose to use, including metadata and lyrics providers, Internet radio and optional scrobbling services. Enabling scrobbling shares listening activity with the selected provider. Network sharing and remote-control features allow access from compatible devices on your network when configured.

## License and availability

TuxMusic is proprietary, closed-source software developed by Obsidian Rift Studios and is free for personal use. This repository distributes release binaries and does not contain the application's source code. Free access does not imply an open-source license. Refer to any license terms accompanying the distributed package for permitted use.

## Support and feedback

For bug reports, feature requests and general questions, contact [support@obsidianrift.net](mailto:support@obsidianrift.net). When reporting a problem, include the TuxMusic version, Linux distribution, desktop environment, steps to reproduce and relevant Message Log details. Remove any private information before sharing logs.

---

Developed by **[Obsidian Rift Studios](https://obsidianrift.net/)**  
*Forged in Code. Built to Perform.*
