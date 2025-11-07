# Portfolio — Blue / Elegant Serif (Multi-page)

This is a lightweight, vanilla HTML & CSS portfolio template with an **elegant serif** heading style and **blue** accent color.

## Folder structure
```
/ (project root)
├─ index.html          # Home (intro + gallery placeholders)
├─ about.html          # About page (photo + bio)
├─ contact.html        # Contact (mailto form)
├─ css/
│  └─ style.css        # Main stylesheet (shared)
└─ assets/
   ├─ images/          # headshot.svg (placeholder)
   └─ icons/           # small svg icons
```

## How to run locally
1. Unzip the project folder.
2. Open `index.html` in a browser (double-click or `File → Open`).
3. No server is required for the static pages, but you can serve via a local HTTP server for nicer `mailto:` behavior:
   - `python -m http.server` (Python 3) and open `http://localhost:8000`

## How to add new project tiles (gallery)
1. Open `index.html` and find the `<div class="project-grid">`.
2. Copy a single `<article class="project-tile">...</article>` block to create a new tile.
3. Replace the title, description and links. Add image thumbnails by replacing the `.tile-media` placeholder with an `<img>` and a suitable `alt`.
4. Keep accessibility in mind: add `aria-label` to decorative regions and meaningful `alt` text to images.

## Notes & Next steps
- The contact form currently uses `mailto:`. For a production-ready contact form, connect to a backend or a service (Formspree, Netlify Forms, etc.).
- Fonts are loaded via Google Fonts — ensure network access or self-host the fonts if needed.
- To deploy: push this repo to GitHub and enable GitHub Pages, or upload to any static host (Netlify, Vercel, Surge).
