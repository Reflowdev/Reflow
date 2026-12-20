# Reflow

An island for Windows 10 and 11: music, lyrics, notifications and quick commands in one capsule at the top of your screen.

[**Download the latest version**](https://github.com/Reflowdev/Reflow/releases/latest) · [Русский](README.md) · [Privacy](PRIVACY.md) · [Telegram](https://t.me/ReflowDev)

![Player, notifications, commands and translator in the island](images/features-en.jpg)

## Features

- **Music.** Shows what is playing in Spotify, your browser and other players: cover, seeking, an equalizer in the cover's colors.
- **Lyrics** that follow the voice, with optional translation.
- **Full-screen player**, and a clock with the cover when the PC is idle.
- **Notifications, volume and battery** right in the island.
- **Clipboard history**, a pocket for files, notepad, timer, translator and color picker.
- **Card collection** made from covers, and listening stats.

Most extras are off after installation: you turn on only what you need.

| Player | Collection |
| --- | --- |
| ![Full-screen player](images/player-en.png) | ![Card collection](images/cards-en.png) |
| **Stats** | **Settings** |
| ![Listening stats](images/stats-en.png) | ![Settings window](images/settings-en.png) |

The tracks, names and messages in the pictures are made up.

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
