# Loveme ❤️

A romantic, mobile-friendly ASCII-heart experience.

## Java + HTML version

The full Java + HTML project is in [`java-web/`](java-web/README.md). It contains the original Python animation renderer, Java 17 web server, responsive HTML page, and a GitHub Actions workflow that renders the MP4 and deploys the web page to GitHub Pages.

## Local setup

See [`java-web/README.md`](java-web/README.md) for the complete instructions. In short:

```bash
cd java-web
python -m pip install -r requirements.txt
mkdir -p public/assets
python heart_ascii.py public/assets/heart.mp4
./run.sh
```

Requires Python 3, FFmpeg, and JDK 17+. Open <http://localhost:8080> after starting the Java server.

## GitHub Pages

The workflow at [`.github/workflows/render-and-deploy.yml`](.github/workflows/render-and-deploy.yml) generates the 720 × 704, 60 FPS, 23.8-second MP4 from the unchanged Python source and deploys the HTML site. Before the first deployment, set **Settings → Pages → Build and deployment → Source** to **GitHub Actions**.

## Music

No music track is bundled. Visitors can choose an audio file locally on the opening screen. The site waits for a tap before playback because mobile browsers require user interaction before sound can start.
