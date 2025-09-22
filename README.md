# Lumicon — Fullscreen Video Site

This site shows **only** a full-screen, looping, muted video.

## Replace the video
Put files in `video/` and keep names:
- `video/video.mp4` (H.264) — required
- `video/video.webm` (VP9/AV1) — optional
- `video/poster.jpg` — optional poster frame

Or edit `index.html` sources.

## Deploy to Vercel
```bash
vercel --prod
```

Notes: mobile autoplay requires muted + playsinline; object-fit: cover fills the screen.
