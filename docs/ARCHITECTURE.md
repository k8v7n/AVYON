# Architecture

An overview of how AVYON is built and why. It describes the design, not the source code, which is private.

<p align="center"><img src="media/architecture.svg" alt="AVYON architecture diagram" width="100%"></p>

## Processes

| Part | Runs in | Responsibility |
|---|---|---|
| Main process | Electron, Node.js | Windows, playback state, queue, library, lyrics, search and settings |
| Windows bridge | Own process, C# | What is playing, commands, volume, full-screen detection and placing the wallpaper behind the icons |
| Library worker | Own thread | Reads tags, covers and embedded lyrics |
| Floating player | Own window | Playback of local files, sound effects and rhythm analysis |
| Main window | Own window | Home, library, stage, sound, statistics and settings |
| Edge light | One window per monitor | Light around the screen and floating lyrics |
| Wallpaper | Own process | Animated desktop background |

The wallpaper has its own process because Windows ties the input of a window to the desktop it is placed in. Kept apart, a busy desktop cannot slow down the player's buttons.

## Following other apps

Windows publishes the song, position and cover of any app that uses its media controls. The bridge reads that information and sends commands back, so AVYON needs no account, API key or browser extension.

Commands, state and cover travel on separate paths, and every call to another app has a time limit. If that app stops responding, AVYON keeps working.

## Playback state

The state always comes from the real player: the audio element for your files, or Windows for other apps.

1. You press a button and the interface shows the result at once.
2. The command is sent to the real player.
3. When the player confirms it, nothing else changes. If it does not within 2.5 seconds, the interface returns to the real state.

## Graphics

- **Scenes** are procedural and written directly in WebGL 2, without models or a 3D library.
- **The ear** (`pulse.js`) analyses the system output about 60 times a second, in memory only. It gives bass, middle, treble, overall energy and hits, all relative to the song's recent peak, so it works at any volume. A hit is a sudden rise in the bass, or in the middle if there are no drums. If an app keeps its sound from being captured, the light drifts calmly; no beat is ever invented.
- **The reactive background** (`field.js`) turns those values into a cloth of light in the cover's colours. Its brightness is capped so that white text stays readable on any cover. It stops drawing when the music pauses or the window is hidden.
- **Video mode** (`film.js`) plays the user's own video file under the same canvas, which then paints only a rim of light and the passing waves.
- **Light** for the player, screen edges and wallpaper uses WebGL. Shaders compile in the background when the graphics driver supports it, so opening a window does not freeze it.
- **Refraction** at the edge of the glass uses an SVG displacement map.
- **Quality** goes down automatically when frames arrive late.
- **Readability** comes first: the brightness of very light covers is limited behind text.

## Sound

Local files go through a Web Audio chain: preamp, ten-band equalizer, bass, stereo width, virtual speakers, reverb and limiter. Volume levelling uses the ReplayGain value in the file or, if there is none, a measurement made the first time the song is played.

The rhythm of other apps is obtained by listening to the system's audio output in memory. Nothing is recorded.

## Data

Everything is stored in `%APPDATA%\AVYON` as JSON files, plus a folder of covers. Your music files are only read, never written.

## Quality checks

- Logic tests cover lyrics parsing, colours, queue, playlists and playback state.
- Application tests drive the real program: controls, an external app that hangs on purpose, library, sound, window, scenes, reactive background, lyrics button, video and data migration. They also ask Windows which element is under each button.

Tests are run on one development computer with Windows 11. Other hardware and Windows 10 have not been verified yet.
