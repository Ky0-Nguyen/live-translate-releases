# Live Translate — Desktop downloads

Installers for the **Live Translate** desktop app (beta). It shows live,
translated subtitles for any meeting or app on your computer (Mac, Windows, Linux): Zoom, Teams,
Google Meet, YouTube. It hears the other side of a call even with headphones on.

**Download:** <https://live-translation.asia> → *Desktop app*, or straight from
the [latest release](https://github.com/Ky0-Nguyen/live-translate-releases/releases/latest):

| Platform | File | Requirements |
|---|---|---|
| macOS — Apple Silicon | `Live-Translate-mac-arm64.dmg` | M1 or later, macOS 13+ |
| macOS — Intel | `Live-Translate-mac-x64.dmg` | Intel Mac, macOS 13+ |
| Windows | `Live-Translate-Setup-x64.exe` | Windows 10/11, 64-bit |
| Linux | `Live-Translate-linux-x86_64.AppImage` | x86-64 with PulseAudio or PipeWire |

The first launch downloads a one-time speech model (180 MB, or 550 MB for the
most accurate model on Apple Silicon). Speech recognition runs on your computer; only the recognised text is sent to be translated.

On Windows the installer is not code-signed yet. If SmartScreen warns you,
choose **More info → Run anyway**. On Linux, make the AppImage executable
(`chmod +x`) and open it.

This repository only hosts release files; it contains no source code.
Website: <https://live-translation.asia> · Chrome extension: <https://live-translation.asia/chrome>
