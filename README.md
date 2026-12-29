<p align="center">
  <img src="docs/media/hero.webp" alt="AVYON. Music. Reimagined. Three designs of the floating player: Cover, Vinyl and Cassette." width="100%">
</p>

<h3 align="center">A desktop music player for Windows that follows whatever is playing<br>and lights up your screen with it.</h3>

<p align="center">
  <a href="https://github.com/k8v7n/AVYON/releases/latest"><b>Download for Windows</b></a>
</p>

<p align="center">
  <a href="#why-avyon">Why AVYON</a> &nbsp;&nbsp; <a href="#features">Features</a> &nbsp;&nbsp; <a href="#how-it-works">How it works</a> &nbsp;&nbsp; <a href="#getting-started">Getting started</a> &nbsp;&nbsp; <a href="#security-and-privacy">Privacy</a> &nbsp;&nbsp; <a href="#roadmap">Roadmap</a>
</p>

| Platform | Version | Interface | Built with | License |
|---|---|---|---|---|
| Windows 10 and 11, 64-bit | 5.1.0 | Spanish | Electron, WebGL, C# | [All rights reserved](LICENSE) |

AVYON picks up the song playing in Spotify, Apple Music, YouTube Music, SoundCloud or any other app that uses the Windows media controls. There is nothing to connect and no account to sign in to. It also plays your own music files.

<p align="center">
  <img src="docs/media/demo.webp" alt="The AVYON stage: album cover, synced lyrics and a liquid glass scene moving behind them" width="100%">
</p>
<p align="center"><sub>Recorded from the running app. Every song, artist, lyric and cover in these images was invented for the demo.</sub></p>

## Why AVYON

Music on a PC is spread across several apps, each with its own window, and none of them does much with the rest of your screen. AVYON puts one player on top of all of them.

- **One set of controls.** The same player, shortcuts, history and statistics, whichever app the music comes from.
- **The background moves with the music.** Bass swells it, every drum sends a wave of light through it, and a quiet verse calms it down. It follows the actual sound, not a loop.
- **The room changes with the song.** Colours are taken from the album cover and spread to the player, the screen edges and the desktop wallpaper.
- **Your listening stays yours.** History and statistics are stored on your computer. There is no AVYON server.

## Features

### Six floating players

<p align="center">
  <img src="docs/media/players.webp" alt="The six designs of the floating player: Vinyl, Cover, Cassette, Lyrics, Disc and Capsule" width="100%">
</p>

The progress bar is the waveform of the song itself. For your own files it is measured in full; for other apps, AVYON learns it as you listen.

### A stage for your music

| Liquid glass | Lanterns |
|:---:|:---:|
| <img src="docs/media/stage-glass.webp" alt="Liquid glass scene with synced lyrics"> | <img src="docs/media/stage-lanterns.webp" alt="Lantern scene with synced lyrics"> |
| **Dunes** | **Swarm** |
| <img src="docs/media/stage-dunes.webp" alt="Dunes scene with synced lyrics"> | <img src="docs/media/stage-swarm.webp" alt="Swarm scene with a centred cover"> |

Five generative scenes react to the music, and a sixth option leaves only the reactive background. If a song in your library has its own video file, the stage plays it behind the controls instead. Lyrics follow the song line by line, or word by word. When the lyrics do not include the timing of each word, AVYON estimates it.

### Everything else, in one window

| Home | Albums |
|:---:|:---:|
| <img src="docs/media/home.webp" alt="Home, with automatic playlists"> | <img src="docs/media/library.webp" alt="Album grid of the local library"> |
| **Equalizer** | **Statistics** |
| <img src="docs/media/equalizer.webp" alt="Ten-band equalizer"> | <img src="docs/media/statistics.webp" alt="Listening statistics by day and hour"> |

| Area | What you get |
|---|---|
| **Playback** | Play, pause, seek, shuffle, repeat, system volume, sleep timer and global shortcuts |
| **Adaptive Glass** | Five visual modes, seven colour themes and controls for transparency, blur, light and reaction to the music |
| **Screen edges** | Four styles of light around the display, on the monitors you choose, hidden during full-screen games and videos |
| **Desktop wallpaper** | Five animated styles behind the desktop icons |
| **Lyrics** | Timed lyrics from your files or from LRCLIB, on the stage, in the player or floating over the desktop, with one button to show or hide them and adjustable timing |
| **Library** | Albums, artists, playlists, queue, duplicate finder and corrections that never touch the original files |
| **Automatic playlists** | For this hour, on repeat, forgotten favourites and not yet played |
| **Sound** | Ten-band equalizer with presets, bass, volume levelling, stereo width, virtual speakers and reverb |
| **Statistics** | How much, when and what you listen to |

> [!NOTE]
> Sound effects apply to your own files only. Windows lets an app listen to the output of other apps, not change it.

## How it works

<p align="center">
  <img src="docs/media/architecture.svg" alt="Architecture: music sources reach the Windows bridge and the main process, which updates the player, main window, edge light, wallpaper and lyrics" width="100%">
</p>

| Layer | Technology | Role |
|---|---|---|
| Windows integration | C#, Windows media session API | Reads what is playing, sends commands, controls volume and places the wallpaper |
| Application | Electron, Node.js | Windows, playback state, queue, library and settings |
| Graphics | WebGL, WebGL 2, SVG filters, CSS | Scenes, light, ribbons and refracting glass, written without a 3D library |
| Sound | Web Audio API | Effects for local files and rhythm analysis |
| Tags | [music-metadata](https://github.com/Borewit/music-metadata) | Tags, covers and embedded lyrics. It is the only direct runtime dependency |

Three decisions shape the design:

1. **Instant, then verified.** A click shows its result immediately. If the real player does not confirm it within 2.5 seconds, AVYON goes back to the real state.
2. **Nothing blocks the controls.** Commands, playback state and covers travel separately, so another app freezing does not freeze AVYON.
3. **Quality adapts.** Scenes lower their resolution when the graphics card cannot keep up, and effects can be reduced on battery.

More detail in [Architecture](docs/ARCHITECTURE.md).

## Getting started

**[Download the latest version](https://github.com/k8v7n/AVYON/releases/latest)**, free for personal, non-commercial use.

**Requirements**

- Windows 10 or 11, 64-bit. Development and testing are done on Windows 11.
- About 400 MB of free disk space.
- A graphics card with WebGL support. Without it, AVYON falls back to simpler visuals.
- An internet connection for online lyrics, search and artist information. Everything else works offline.

**First run**

1. Download the ZIP file, right-click it and choose **Extract all**. There is no installer.
2. Open `AVYON.exe` in the extracted folder.
3. Play a song in any music app. AVYON finds it on its own.
4. To use your own music, drag a folder onto the main window. MP3, M4A, AAC, FLAC, WAV, OGG and Opus files are supported.

> [!NOTE]
> AVYON is not code-signed yet, so Windows may say it protected your PC. Download it only from this repository. If you decide to trust it, choose **More info** and then **Run anyway**. You can [check the file](docs/USER-GUIDE.md#check-the-download) first.

**Shortcuts, anywhere in Windows**

| Keys | Action |
|---|---|
| `Ctrl` `Alt` `P` | Play or pause |
| `Ctrl` `Alt` `N` / `B` | Next / previous |
| `Ctrl` `Alt` `V` | Show or hide the player |
| `Ctrl` `Alt` `L` | Turn the screen light on or off |
| `Ctrl` `Alt` `Q` | Quit AVYON |

### Examples

| I want to… | Do this |
|---|---|
| Sing along to a song from the browser | Play it, open **Letras** (Lyrics) and press `F11` |
| Keep a small player while I work | Choose the **Cápsula** (Capsule) design |
| Have a fixed colour instead of the cover's | Turn **Adaptive Glass** off in the side menu |
| Fall asleep to music | Set the sleep timer in **Configuración** (Settings) |

The [User guide](docs/USER-GUIDE.md) covers every section and setting.

## Repository structure

```text
.
├── README.md                  This page
├── LICENSE                    Terms: all rights reserved
├── SECURITY.md                How to report a vulnerability
├── CONTRIBUTING.md            How to send ideas and bug reports
├── THIRD-PARTY-NOTICES.md     Credits and licenses of third-party components
└── docs
    ├── ARCHITECTURE.md        Processes, data flow and design decisions
    ├── USER-GUIDE.md          Installation, settings and troubleshooting
    ├── BRAND.md               Logo, colours and usage
    └── media                  Images used in the documentation
```

The source code is kept in a private repository.

## Security and privacy

- **No account, no telemetry, no advertising.**
- **No recording.** The rhythm comes from the system's audio output, analysed in memory. The microphone is never used.
- **Your files are never modified.** Corrections to titles or artists are stored in AVYON only.
- **You are in control.** Statistics can be switched off, and both history and statistics can be erased, from the app.

AVYON contacts these services, and only for these reasons:

| Service | What is sent | When |
|---|---|---|
| [LRCLIB](https://lrclib.net) | Song title and artist | To find lyrics that are not in the file |
| iTunes Search | Your search text and country code | When you search online |
| Wikipedia | Artist name | When you open the artist card |

Links to music services and Google Translate open in your own browser or app, and only when you click them.

Please report vulnerabilities as described in [SECURITY.md](SECURITY.md).

## Roadmap

These are ideas under consideration, without dates.

- [ ] Interface in English
- [ ] Signed installer
- [ ] Crossfade between songs
- [ ] Lyrics translation inside the app
- [ ] Song recognition by sound

## Feedback

Bug reports and ideas are welcome in [Issues](../../issues). If you like AVYON, a star or sharing this page helps other people find it. [CONTRIBUTING.md](CONTRIBUTING.md) explains what to include.

## Author

AVYON is designed, developed and owned by **Kevin Alfredo**.

For permissions, press or business enquiries, open an [issue](../../issues) without confidential details and the author will arrange a private channel.

Copyright © 2026 Kevin Alfredo. All rights reserved. You may view this repository on GitHub, and use the official download for personal, non-commercial purposes. Copying, modifying, redistributing or reusing its contents requires prior written permission. See [LICENSE](LICENSE).

<sub>Spotify, Apple Music, iTunes, YouTube Music, SoundCloud, Amazon Music, Windows and other names are trademarks of their owners. AVYON is an independent project and is not affiliated with or endorsed by them.</sub>
