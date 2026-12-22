# F1 x PepsiCo Türkiye – demos

Static site (GitHub Pages) with four clickable prototypes for the Turkish GP 2027 brief.

| Folder | What |
|---|---|
| `kimi/` | Meet Kimi: face-scan trigger + AI chat with Kimi Antonelli (uses twin-factor's face models; chat needs the Worker URL in `CONFIG.API_URL`, otherwise offline demo answers) |
| `twin-factor/` | Twin Factor driver look-alike (face-api, in-browser) |
| `f1-buddy/` | Find Your F1 Buddy fan-match prototype |
| `pit-lane-walk/` | Pit Lane Walk route + Fan Village games |

All prototypes are single HTML files with sample data. The only backend is the optional chat Worker for `kimi/` (kept outside this repo; never put an API key here).
