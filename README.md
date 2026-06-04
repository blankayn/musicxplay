# musicxplay

Aesthetic web music player with a 3D turntable, ambient background lyrics, and full-track streaming.

## Features
- 3D turntable (Spline) with reactive audio visualizer
- Full-track streaming via Audius
- Ambient background lyrics that scroll behind the turntable (real timestamped sync)
- Lyrics panel, queue, favorites, history
- Dark / light / auto theme
- Shuffle, repeat (off / all / one)
- Keyboard shortcuts: `Space` play, `←` `→` skip, `F` fullscreen, `L` lyrics

## Run locally
Just open `index.html` in a browser, or serve it:
```bash
python -m http.server 8000
```
Then visit `http://localhost:8000`.

## Stack
Pure HTML/CSS/JS — no build step. Single file.
