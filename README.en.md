# Reflow

A free Dynamic Island-style app for Windows 10 and 11: music, lyrics, a pocket for files, a timer and quick commands in one capsule at the top of your screen. No ads, no account.

[**Download the latest version**](https://github.com/Reflowdev/Reflow/releases/latest) · [Website](https://reflowdev.github.io/Reflow/en/) · [Русский](README.md) · [Privacy](PRIVACY.md) · [Telegram](https://t.me/ReflowDev)

![The island in motion: music, pocket, commands and controls](images/island-en.webp)

## Features

- **Music.** Shows what is playing in Spotify, your browser and other players: cover, seeking, an equalizer in the cover's colors.
- **Lyrics** that follow the voice, with optional translation.
- **Full-screen player** with large lyrics and a background in the cover's colors.
- **Pocket.** Drop a file into the island and take it out where you need it. Clipboard history and notes live there too.
- **Controls.** Volume, brightness, Wi-Fi, Bluetooth and device charge.
- **Timer, calculator, converter and color picker** in one click.
- **Stays out of the way.** In full-screen games and videos it shrinks to a thin strip or hides.
- **Card collection** made from covers, and listening stats.

![Commands, controls, files and timer in the island](images/features-en.jpg)

| Player | Collection |
| --- | --- |
| ![Full-screen player](images/player-en.png) | ![Card collection](images/cards-en.png) |

**Stats**

<img src="images/stats-en.png" alt="Listening stats" width="560">

The tracks, artists and files in the pictures are made up.

## Installation

1. Download `Reflow-Setup.exe` from the [releases page](https://github.com/Reflowdev/Reflow/releases/latest).
2. Run it. No administrator rights needed, .NET is included.

Requires 64-bit Windows 10 (2004 or later) or Windows 11.

**Windows may warn about an unknown publisher.** The installer does not have a paid code signing certificate yet. To check that the file is genuine, compare the SHA-256 that GitHub shows next to the file in the release with the one from PowerShell:

```powershell
Get-FileHash .\Reflow-Setup.exe -Algorithm SHA256
```

The two must match. Download Reflow only from here.

**Uninstall:** Windows Settings → Apps → Reflow.

## Privacy

No accounts, no analytics, no ads. Reflow goes online for lyrics, weather, translation, covers and updates. The full list of what is sent and where is in [PRIVACY.md](PRIVACY.md).

## Source code

Reflow is closed source. This repository holds the installers, the description and the release notes.

## Contact

Bug or idea: [open an issue](https://github.com/Reflowdev/Reflow/issues), write on [Telegram](https://t.me/ReflowDev), or use support in the app (right-click the island → Support).

Rights holders: if something in Reflow infringes your rights, please open an issue and we will sort it out.

---

Reflow is free, see the [terms of use](LICENSE.txt). It is an independent project, not affiliated with Apple, Microsoft, Spotify or any other company. Their names belong to their owners.
