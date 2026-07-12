# Codex — landing page

Single-file static landing page for **Codex**, an AI chatbot integration service.
Plain HTML, CSS and JavaScript — no build step, no dependencies, no backend.

## Files

- `index.html` — the entire site (markup, styles and scripts are all inline)

## Live site

Hosted on GitHub Pages: `https://<your-username>.github.io/<repo-name>/`
(or `https://<your-username>.github.io/` if this repo is named exactly `<your-username>.github.io`)

## Editing

Edit `index.html` directly and push to `main`. GitHub Pages rebuilds automatically,
usually within a minute or two — no extra steps needed.

## Notes

- The demo video is embedded via the YouTube IFrame Player API, which requests the
  highest available playback quality.
- Fonts (Shippori Mincho, Zen Maru Gothic, IBM Plex Mono) load from Google Fonts at
  runtime, so a live internet connection is required when viewing the page — this
  also means the video embed only works once the page is served over `http(s)`
  (e.g. GitHub Pages), not when opened as a local `file://` page.
- There is currently no contact section — add one back in when real contact details
  (email, WhatsApp, form, etc.) are ready.
