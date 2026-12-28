# Betty Goh — Portfolio

Static portfolio site. No build step: plain HTML, one stylesheet, a few small vanilla JS files.

## Structure

```
index.html                  Home
work.html                   All work
about.html                  About
side-quests.html            Side quests / abide.clo
readsg-challenge.html       Case study — ReadSG Challenge, Season 1.0
readsg-season-2.html        Case study — ReadSG Season 2.0 (password-protected)
personality-quiz.html       Case study — CrowdTaskSG personality quiz feature
bulk-image-download.html    Case study — agency image downloads
app-store-previews.html     Case study — ADDX app store previews
product-discovery.html      Case study — ADDX product discovery
design-system.html          Case study — ADDX Design System 2.0

portfolio.css               Shared styles
theme-toggle.js             Light / dark / system switch
project-carousel.js         "More projects" carousel injected into case studies
project-gate.js             Password gate for protected case studies

assets/                     Images, prototypes embedded as iframes, CV, deck
assets/addx/                ADDX case study images
assets/abide/               abide.clo Instagram grid and avatar
prototypes/                 Embedded interactive prototypes
```

## Notes

- **Password gate**: `project-gate.js` holds the gated pages and their passwords in `GATED`. It runs in the browser only, so it is casual privacy, not security: anything in this repo can be read by anyone who opens it on GitHub. Unlock persists in `localStorage`.
- **Instagram feed**: `side-quests.html` tries a Behold JSON feed for @abide.clo. If that does not load, it shows the six photos in `assets/abide/`.
- **Fonts**: loaded from Google Fonts.

## Deploy

Any static host. For GitHub Pages: push to `main`, then Settings → Pages → Deploy from branch → `main` / root.
