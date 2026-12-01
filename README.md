# AVATARBING – Your Style. Your Fit. Your AI.

Single-file prototype (HTML, CSS, vanilla JS). No build step.

## Run
Open `index.html` in a browser. For camera capture, serve it over localhost or HTTPS:

    python3 -m http.server 8000   # then visit http://localhost:8000

## Notes
- Product images are generated vector art (no external photos).
- Try-on results are SAMPLE previews. No AI model is connected.
- To connect a real try-on service, set `TRYON.endpoint` in `index.html` to your own
  server route. Keep API keys on the server, never in client code.
- Pose detection (MediaPipe) is a placeholder; the shoulder/hip guide is illustrative.
- Cart, wishlist and saved looks use localStorage. Photos are never stored.
