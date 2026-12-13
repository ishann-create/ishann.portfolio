<div align="center">

<img src="docs/banner.svg" alt="Ishan Mondal: Portfolio: frontend, UI/UX and data" width="100%">

<img src="https://img.shields.io/badge/HTML-14100e?style=for-the-badge&labelColor=14100e&color=f472b6" alt="HTML"> <img src="https://img.shields.io/badge/Tailwind-14100e?style=for-the-badge&labelColor=14100e&color=f472b6" alt="Tailwind"> <img src="https://img.shields.io/badge/JavaScript-14100e?style=for-the-badge&labelColor=14100e&color=f472b6" alt="JavaScript">

</div>

![Ishan Mondal screenshot](docs/screenshot.png)

---

Personal portfolio for Ishan Mondal (frontend, UI/UX and data for D2C brands). Dark retro-future visual style, inspired by the design of ohsh.in.

## Run locally

```bash
python server.py     # opens on http://localhost:3000
```

## Edit your content

- `index_data.json` — hero, bio paragraphs, Spotify playlists, books, social links (home page)
- `work_data.json` — projects, reach-out channels, tech stack, experience, social links (work page)
- `profile.png` — replace with your photo (portrait, ~900x1100)

After editing a JSON file, also paste the same JSON into the `window.__remixContext = ...` line of the matching HTML (`index.html` / `work.html`, and `work/index.html`), or the page will render the old data first.

## Static hosting

`assets/static-loader-shim.js` is loaded first in `index.html`, `work.html` and `work/index.html`. It answers Remix's `?_data=routes/...` loader requests from `index_data.json` / `work_data.json`, so client-side navigation (e.g. `/work` -> `/#about`) works on static hosts that have no `server.py`. Keep it before the Remix entry script.
