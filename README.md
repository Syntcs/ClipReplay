![ClipReplay – your last minutes, saved with one key](images/banner.png)

A lightweight replay buffer for Windows 10 and 11 (64-bit). ClipReplay sits in the tray, notices when you start a game and keeps the last seconds or minutes in memory. Something great just happened? Press **F9** and it is a clip.

<p align="center"><a href="https://github.com/Syntcs/ClipReplay/releases/latest/download/ClipReplay.exe"><img src="images/download.png" width="440" alt="Download ClipReplay.exe for Windows 10 and 11"></a></p>

<p align="center">🇩🇪 Lieber auf Deutsch? <a href="https://github.com/Syntcs/ClipReplay/releases/latest/download/ClipReplay_German.exe"><b>ClipReplay_German.exe</b></a> ist dasselbe Programm mit deutscher Oberfläche.</p>

![Clips page with thumbnails, a tab for every game and the storage bar](images/gallery.png)

## Setup

1. Put `ClipReplay.exe` in a folder of its own and start it. There is nothing to install and no account.
2. Windows may show a warning on first start because the file is not signed. Click "More info", then "Run anyway".
3. Start your game. A small banner tells you that it is being recorded.
4. Press **F9** to save a clip or **F10** for a screenshot. Length, keys and folder are under *Settings → Clips & buffer*.

Closing the window leaves ClipReplay running in the tray. *Settings → Overlay & startup → Autostart* starts it together with Windows.

## Features

- **Clips of 5 seconds to 10 minutes**, up to 120 FPS, in H.264, HEVC or AV1
- **Encoded on the graphics card**, so the game keeps its CPU
- **Separate audio tracks** for game, voice chat and microphone, plus a mix of everything that plays anywhere
- **Volume leveling**, so that you, your friends and the game are about equally loud
- **Finds games by itself** and sorts clips by game
- **Gallery** with thumbnails, copy for Discord with one click, delete to the recycle bin
- **Player and editor** built in
- **Buffer in memory or on the SSD**, storage limit, push-to-talk, screenshots
- **Shows its own CPU, GPU and memory use**

### Editor

Cut out the good parts, as one clip or as several. The video is copied, not encoded again, so a cut takes a moment and loses no quality. Every segment has its own switches for game, voice and microphone.

![Editor with three segments, waveforms for every audio track and the timeline](images/editor.png)

### Vertical clips

Press **H**, drag the frame over the part you want, and save a 1080 × 1920 clip for TikTok, Shorts or Reels. **S** stretches games played in 4:3 to 16:9 and removes black bars.

![Editor with a 9:16 frame over the picture](images/vertical.png)

### Player

![Player with seek bar, volume, audio track and arrows to the next clip](images/player.png)

### In-game banner

Four styles, in any corner. It is click-through, disappears after a few seconds and never shows up in your clips.

![The four banner styles on different games](images/overlay.png)

### Settings

![Settings for clips and buffer, and for the audio tracks](images/settings.png)

## Keys

| Where | Key | |
|---|---|---|
| Everywhere | F9 · F10 | save a clip · take a screenshot (both can be changed) |
| Gallery | arrows · Enter · E · Ctrl+C · Del | choose · play · edit · copy · delete |
| Player | Space · ← → · , . | pause · 5 seconds · single frames |
| | PgUp PgDn · ↑ ↓ · M · T · F · E | previous and next clip · volume · mute · audio track · full screen · editor |
| Editor | Space · ← → · Shift+← → | play · one frame · one second |
| | I · O · B · N · Del | set start · set end · split · new segment · delete |
| | H · S · Ctrl+Z · Ctrl+Y · Ctrl+E | vertical · stretch · undo · redo · save |

## How light is it?

Measured on an RTX 4070 with 20 CPU threads, recording 2560 × 1440 at 60 FPS and 20 Mbit/s:

| | CPU | Memory |
|---|---|---|
| Waiting for a game | about 0 % | about 7 MB |
| Recording, H.264, 30 seconds in memory | 0.15 % | about 95 to 170 MB |
| Recording, AV1, 30 seconds in memory | 0.13 % | about 114 MB |

70 to 80 MB of that belong to the graphics driver. The rest is the buffer itself: a longer clip length or a higher bitrate needs more, 5 minutes at 20 Mbit/s take about 750 MB. With *Replay buffer → SSD* nearly all of it goes to the disk instead.

## Games and anti-cheat

ClipReplay does not inject anything into a game, does not hook it and does not read its memory. It records the monitor through Windows (Desktop Duplication) and the sound through the Windows audio interface, and the banner is an ordinary window. Only the makers of anti-cheat software can give a guarantee, though, so please follow the rules of your game.

## Privacy

Everything stays on your PC. ClipReplay contains no code for network connections: no account, no upload, no statistics. Note that it records the whole monitor the game is on, including anything that pops up over it.

- Clips: `Videos\ClipReplay\<game>`, or the folder you choose
- Settings: `%APPDATA%\ClipReplay\settings.ini`
- Log: `%LOCALAPPDATA%\ClipReplay\clipreplay.log`

To remove ClipReplay, turn off Autostart, choose *Exit* in the tray menu and delete the file and these folders.

## Good to know

- You need a graphics card with a hardware encoder (NVIDIA NVENC, AMD AMF or Intel Quick Sync). ClipReplay has been tested on NVIDIA. If something does not work on AMD or Intel, please open an [issue](https://github.com/Syntcs/ClipReplay/issues).
- Recording only the game's sound needs Windows 11. On Windows 10 the game track contains everything you hear and the voice track stays silent.
- HDR desktops are not supported yet, and the mouse pointer is not recorded.
- In true exclusive full screen the banner cannot be seen. Recording and hotkeys still work.
- To preview HEVC clips, Windows needs the "HEVC Video Extensions" from the Microsoft Store.

## Checksums (SHA-256)

| File | |
|---|---|
| `ClipReplay.exe` | `0fa708248a35604c4ad0e7a08105ec6077c00e9cf0744a756e2ab5dcfc4775dc` |
| `ClipReplay_German.exe` | `2b06e558bf080aaf3c35dfff5a9cc49b858451e69627967e068586084d389a53` |

## Notes

- **Ask before you record voices.** Clips can contain your friends' voice chat. In Germany and many other countries you need their consent to record it, not only to upload it. If someone does not agree, turn off *Track 2 · Voice* and *Mix track* under *Settings → Audio* (on Windows 10 also *Track 1 · Game*, because it contains everything you hear there).
- Only share clips you have the rights to. Game music and other players' names can matter too.
- ClipReplay is free and comes as it is, without any warranty.
- The games in the pictures are made up.
- This is a private hobby project. It is not affiliated with Discord, TeamSpeak, TikTok, YouTube, Instagram, NVIDIA, AMD, Intel, Microsoft or any game. All names belong to their owners.

<br>

<p align="center"><a href="https://claude.com/claude-code">Made with Claude</a>&nbsp;<img src="https://cdn.simpleicons.org/claude/D97757" width="16" height="16" alt="Claude logo"></p>
