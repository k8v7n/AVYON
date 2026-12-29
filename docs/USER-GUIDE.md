# User guide

The interface of AVYON is in Spanish. This guide gives each name as it appears on screen, followed by its meaning.

- [Install, update and remove](#install-update-and-remove)
- [Floating player](#floating-player)
- [Main window](#main-window)
- [Your own music](#your-own-music)
- [Reactive background and video](#reactive-background-and-video)
- [Lyrics](#lyrics)
- [Settings](#settings)
- [Shortcuts](#shortcuts)
- [Troubleshooting](#troubleshooting)

## Install, update and remove

AVYON is portable: there is no installer.

| To… | Do this |
|---|---|
| Install | Download the ZIP from the [Releases page](https://github.com/k8v7n/AVYON/releases/latest), right-click it, choose **Extract all** and open `AVYON.exe` |
| Update | Quit AVYON, download the new version and replace the folder. Your data is stored elsewhere and is kept |
| Remove | Turn off **Abrir AVYON al iniciar Windows** (start with Windows), quit AVYON and delete the folder. To erase your data too, delete `%APPDATA%\AVYON` |

### Check the download

Each version comes with a `.sha256` file that contains its fingerprint. To compare it, open PowerShell in your downloads folder and run:

```powershell
Get-FileHash .\AVYON-5.1.0-windows-x64.zip
```

The result must match the one in the `.sha256` file. Capital letters make no difference.

## Floating player

| Control | Use |
|---|---|
| Name of the app, top left | Choose which app AVYON controls |
| Palette | Change design: Vinilo, Carátula, Casete, Disco, Letras, Cápsula |
| Arrows | Open the main window |
| Sliders | Open the settings |
| Line | Hide the player. The light and lyrics stay on; the icon next to the clock brings it back |
| X | Quit AVYON |

Shuffle and repeat are available when the app that is playing allows them.

## Main window

| Section | Contents |
|---|---|
| **Inicio** (Home) | Your playlists, recent songs and suggestions |
| **Biblioteca, Álbumes, Artistas, Listas** (Library, Albums, Artists, Playlists) | Your files |
| **Letras** (Lyrics) | The current song with its lyrics |
| **Visualizadores** (Visualizers) | Scenes that follow the music |
| **Efectos de audio** (Audio effects) | Equalizer, bass, space and volume levelling, for your files |
| **Estadísticas** (Statistics) | How much, when and what you listen to |
| **Configuración** (Settings) | All options |

The search box looks for songs online. A result opens in the music service you have chosen in **Sistema** (System).

## Your own music

1. Drag a folder onto the main window, or use **Añadir carpeta** (Add folder) in the library.
2. AVYON reads titles, artists, albums, covers and lyrics in the background.
3. If something is wrong, correct it from the library. The correction is stored in AVYON; the file does not change.

Supported extensions: `mp3`, `m4a`, `aac`, `flac`, `wav`, `ogg` and `opus`.

## Reactive background and video

The background uses the colours of the cover and follows what the computer is playing, from any app. **Reacción a la música** (Reaction to music), in **Configuración**, sets how strongly. The **Ritmo** (Rhythm) style brings the same background to the desktop wallpaper.

A song in your library can have its own video as background: save it in the same folder and with the same name (`Song.mp3` and `Song.mp4`), or right-click the song and choose **Elegir vídeo de fondo…** (Choose background video). MP4, M4V, WebM and MOV files work if their format is one that browsers play, such as H.264. The video plays muted and in step with the song. Songs without a video keep the reactive background.

Videos from Spotify cannot be used: Spotify does not offer them to other apps, and its developer policy forbids synchronizing its music with video.

## Lyrics

AVYON uses the lyrics inside the file if there are any, and searches LRCLIB if not. If they are early or late, adjust them with the − and + buttons on the stage. AVYON remembers the adjustment for that song.

The button with a speech bubble and a note, next to the volume, shows or hides all lyrics. When they are hidden, the cover takes their place. In **Configuración**, **Letras**, you can keep them off the desktop; the floating player then shows the line being sung.

The translate button copies the lyrics and opens Google Translate in your browser. Paste them there.

## Settings

| Group | Options |
|---|---|
| **Adaptive Glass** | Visual mode, colours, intensity, transparency, blur, light, reaction to the music |
| **Visualizadores** | Change scene with each song, use the song's video as background, strength, speed, word-by-word lyrics |
| **Reproductor flotante** (Floating player) | Design, size, always on top, song notifications, sleep timer |
| **Luz en los bordes** (Edge light) | Style, width, intensity, monitors, hide in full screen |
| **Fondo de escritorio** (Wallpaper) | Style and brightness |
| **Letras** (Lyrics) | Show or hide, desktop lyrics, position, size, timing |
| **Sistema** (System) | Music service, welcome screen and its length, start with Windows, battery saver, learning and erasing data |
| **Atajos** (Shortcuts) | Turn global shortcuts on or off |

## Shortcuts

Anywhere in Windows:

| Keys | Action |
|---|---|
| `Ctrl` `Alt` `P` | Play or pause |
| `Ctrl` `Alt` `N` / `B` | Next / previous |
| `Ctrl` `Alt` `V` | Show or hide the player |
| `Ctrl` `Alt` `L` | Turn the screen light on or off |
| `Ctrl` `Alt` `Q` | Quit AVYON |

In the main window:

| Keys | Action |
|---|---|
| `Space` | Play or pause |
| `←` `→` | Back or forward 5 seconds |
| `N` / `B` | Next / previous |
| `M` | Mute |
| `/` | Search |
| `Ctrl` `1` … `0` | Open each section in order |
| `F11` | Full screen |

## Troubleshooting

| Problem | Try this |
|---|---|
| Windows warns before opening AVYON | AVYON is not signed yet. If you downloaded it from the official Releases page and decide to trust it, choose **More info** and **Run anyway** |
| AVYON does not open, or files are missing | Extract the whole ZIP first. It does not run from inside it |
| AVYON does not see the song | Check that the song appears in the Windows volume panel. If not, that app does not share it with Windows |
| It follows the wrong app | Choose the app from the button at the top left of the player |
| A shortcut does nothing | Another program may use it. **Atajos** shows which ones are taken |
| The equalizer has no effect | It works with your own files, not with other apps |
| No lyrics appear | LRCLIB may not have that song, or there is no connection |
| The computer runs slowly | Choose the **Mínimo** (Minimal) visual mode and turn off the wallpaper and edge light |
