# BlurMe

<p align="center">
  <img src="logo.png" alt="BlurMe" width="128" height="128"/>
</p>

A real-time screen blurring overlay for presentations, streaming, and screen
sharing. The whole screen gets a soft-focus (or grayscale) layer that you
toggle with global hotkeys. Windows, macOS, and Linux (X11). MIT.

Current release: v1.1.0 — binaries on the
[Releases page](https://github.com/HAKORADev/BlurMe/releases). Running from
source gets you the newest changes first; for version history see
[CHANGELOG.md](changelog.md).

## Quick start

From a release: grab the binary for your OS and run it, no install step.

From source:

```bash
git clone https://github.com/HAKORADev/BlurMe.git
cd BlurMe
pip install -r requirements.txt
python src/blurme.py
```

## Features

- Real-time screen blur with adjustable radius
- Grayscale mode with configurable intensity
- Overlay opacity control
- Global hotkeys for everything, mouse optional
- Optional system-audio mute while the blur is active
- Settings persist in `blur.conf`
- Low CPU use; OpenCV is used when available

## Configuration (blur.conf)

```ini
blur = colored        # or "grayscale"
blurness = 50         # blur intensity (1-100)
opacity = 255         # overlay opacity (0-255)
grayness = 128        # grayscale intensity (0-255)
sound = 0             # 0 = mute audio when blur active, 1 = keep audio
```

## Controls

| Key | Action |
|-----|--------|
| `F1` | Colored blur mode |
| `F2` | Grayscale blur mode |
| `F3` / `F4` | Decrease / increase grayscale intensity |
| `-` / `+` | Decrease / increase overlay opacity |
| `/` / `*` | Decrease / increase blur radius |
| `Ctrl+Alt+B` | Toggle the overlay |
| `Ctrl+Alt+C` | Close BlurMe |

On some keyboards `+` and `*` sit on the numeric keypad or need Shift.

## Examples

| Original | Colored Blur | Grayscale Blur |
|----------|--------------|----------------|
| ![Unblurred browser tab](assets/1-1.png) | ![Colored blur](assets/1-2.png) | – |
| ![Unblurred game](assets/2-1.png) | ![Grayscale blur](assets/2-2.png) | ![Stronger blur](assets/2-3.png) |
| ![Unblurred desktop with browser, file explorer and Kate](assets/3-1.png) | ![Colored blur](assets/3-2.png) | ![Grayscale blur](assets/3-3.png) |
| ![Unblurred screen](assets/4-1.png) | ![Colored blur](assets/4-2.png) | ![Grayscale blur](assets/4-3.png) |

## Building a binary

```bash
pip install pyinstaller
pyinstaller --onefile --windowed --icon=src/blurme.ico src/blurme.py
```

## Implementation notes

- Image processing picks the fastest available backend (OpenCV, then Pillow)
- Screen capture uses `mss`, hotkeys use `pynput`
- The overlay is a frameless, click-through, always-on-top window
- On Linux, `xprop` enforces the fullscreen/dock window properties; X11 only,
  Wayland is not supported
- On Windows, display affinity keeps the overlay on top in high-DPI setups

CPU use at 30 FPS on a 4-core machine: under 1% with blur off, 2–5% at
radius 10, 5–10% at radius 50. OpenCV roughly halves it.

## License

MIT — see [LICENSE](LICENSE).
