## RScreenRec - simple and compact screen recorder

Record a selected area of the screen (or the full screen) with sound to an MP4 file. A small Windows desktop app with an interface in 10 languages.
No ads, no time limits, no data collection.

## Download

**[⬇ Download RScreenRec.zip](https://raw.githubusercontent.com/Therrer/Public/refs/heads/main/RScreenRec-0.3.zip)** (latest version, Windows 10/11)

You don't need to install anything. Download the file, unpack and run it.

> Windows SmartScreen may warn about an unsigned app the first time you run it. Click **More info → Run anyway**.

## Features

- Record a selected area or the full screen to MP4 (H.264)
- Record speaker audio (WASAPI loopback) and/or the microphone
- Choose FPS and quality (high / medium / low for a small file)
- Pause and resume while recording
- Take screenshots while recording
- Draw on the screen while recording: pen color, width and transparency, undo, clear
- Compact always-on-top panel while recording, or minimize the main window
- Schedule a start time and an automatic stop after a set time
- Split long recordings into sessions (one file per session: `_01`, `_02`…, with a 2 s overlap)
- Global keyboard shortcuts (they work even when the window is not active)
- Interface in 10 languages: Polish, English, Spanish, Italian, German, French, Portuguese, Ukrainian, Chinese (Simplified), Indonesian; settings are saved when you close the app

## Keyboard shortcuts

| Shortcut | Action |
|---|---|
| `Ctrl+Shift+F9` | Record |
| `Ctrl+Shift+F10` | Pause / Resume |
| `Ctrl+Shift+F11` | Stop |
| `Ctrl+Shift+F8` | Screenshot (while recording) |

If Windows privacy settings block the microphone (*Settings → Privacy & security → Microphone*), allow desktop apps to use it.

## Licenses

RScreenRec uses open-source components (Python, Tcl/Tk, mss, NumPy, PyAudioWPatch/PortAudio, imageio-ffmpeg, FFmpeg, PyInstaller). The bundled **FFmpeg is licensed under GPL-3.0**. See THIRD_PARTY_LICENSES.md for versions, licenses and what that means when you share the .exe; the full license texts are in licenses/ and are copied next to the .exe

---

## Po polsku

Nagrywanie wybranego obszaru ekranu (lub całego ekranu) z dźwiękiem do pliku MP4.

**[⬇ Pobierz RScreenRec.zip](https://raw.githubusercontent.com/Therrer/Public/refs/heads/main/RScreenRec-0.3.zip)**. Nie wymaga instalacji: wystarczy pobrać i uruchomić. Interfejs można przełączyć na polski w ustawieniach (*Language*).

Skróty: `Ctrl+Shift+F9` nagrywaj, `Ctrl+Shift+F10` pauza, `Ctrl+Shift+F11` stop, `Ctrl+Shift+F8` zrzut ekranu.
