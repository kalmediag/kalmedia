# Kal Media

Website for Kal Media: graphic design, car photography and video by Kris.

## What's here

- `index.html`, `styles.css`, `assets/`: the live **coming soon** page. Plain HTML and CSS, no build step.
- `mockups/`: design prototypes for the full site.
  - `night-shelf.html`: the chosen direction. A night-time shelf with a Design / Photo / Video switch: car shoots are magazine issues, design work is prints in sleeves, video is tapes.
  - `shelf.html`, `records.html`, `directions.html`: earlier explorations.
  - `img/`: web-sized photos from the Akuma, Trio Supra, Tom's Cupra and Chinatown Subaru shoots.

## View it locally

Open `index.html` in a browser, or run a local server from this folder:

```bash
python3 -m http.server 8000
```

then go to http://localhost:8000.

## Publish with GitHub Pages

In the repository on GitHub: **Settings → Pages → Build and deployment → Source: Deploy from a branch**, then pick `main` and `/ (root)`. The site appears at `https://<username>.github.io/kalmedia/` within a minute or two. A custom domain such as kalmedia.uk can be added on the same page.
