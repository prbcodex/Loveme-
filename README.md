# Loveme ❤️

A romantic, mobile-friendly ASCII heart experience.

## Open locally
Open `index.html` in a modern browser, or serve this folder with any static web server.

## Music
Add your chosen, licensed MP3 file at:

`music/romantic.mp3`

The page starts audio after the visitor taps **Tap to open**, because mobile browsers (including iPhone Safari) require a user gesture before sound can play. The music button toggles playback.

## Original Python renderer
The supplied project also includes `heart_ascii.py`, a Python/OpenCV renderer for exporting the procedural ASCII heart animation as a video. See the script header for usage and dependencies.

## Requirements for Python renderer
```bash
pip install -r requirements.txt
python heart_ascii.py out.mp4
```

The Python renderer requires FFmpeg and the DejaVu Sans Mono / Inter (or fallback DejaVu Sans Bold) fonts available on the system.
