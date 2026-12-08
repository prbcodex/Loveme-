# Loveme Java + HTML web app

This folder contains the Java server, the HTML experience, and the original Python renderer.

## What is included

- `public/index.html`: responsive opening screen, exact-animation video player, replay/pause controls, and optional local background-music selection.
- `heart_ascii.py`: the original Python renderer, preserved unchanged.
- `src/main/java/HeartAsciiServer.java`: dependency-free Java 17+ HTTP server with byte-range support for video playback and seeking.
- `requirements.txt`: Python packages used only when rendering the original animation.
- `.github/workflows/render-and-deploy.yml` (at repository root): renders the exact MP4 from the Python source and publishes the static HTML site to GitHub Pages.

## Run locally

Requirements: JDK 17+, Python 3, FFmpeg, and the DejaVu Sans Mono / DejaVu Sans fonts.

From this folder:

```bash
python -m pip install -r requirements.txt
mkdir -p public/assets
python heart_ascii.py public/assets/heart.mp4
./run.sh
```

On Windows, use `run.bat` instead of `./run.sh`.

Then open <http://localhost:8080>.

The Python renderer outputs the original 720 × 704 animation at 60 FPS for 23.8 seconds. The website plays that rendered file; it does not approximate the animation with a new drawing.

## Publish with GitHub Pages

The Actions workflow regenerates `public/assets/heart.mp4` from `heart_ascii.py` on every push to `main`, then deploys `public/` to GitHub Pages. The generated MP4 is part of the deployed site artifact rather than a binary committed to the source branch.

Before the first deployment, open **Settings → Pages** in this repository and set **Build and deployment → Source** to **GitHub Actions**. Then check the **Actions** tab for the render-and-deploy run. After it succeeds, the page is available at:

<https://prbcodex.github.io/Loveme-/>

## Background music

No music track is bundled. Visitors can select an audio file from their own device on the opening screen. Audio begins only after the visitor taps to open, which satisfies browser autoplay restrictions. The selected audio stays in that browser session and is not uploaded.

For bundled music, place a track you own or have permission to use at `public/assets/music.mp3` and configure the audio element in `public/index.html`.
