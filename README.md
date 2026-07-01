# KPAXX Garage for Kamil

A small static birthday website for Kamil, built around the KPAXX private language, the Breakout photos, and the Poland / Bangladesh / Malaysia friendship route.

It includes a KPAXX/English switch, live converter, interactive dictionary, yearly July 1 birthday rocket countdown, quick KPAXX matching game, Indulge/KL memory mode, and small easter eggs.

The layout is mobile-first, with a fixed phone dock for the main sections and extra bottom spacing for iPhone/Android navigation areas.

## Run locally

```bash
cd /Users/ahsan/Documents/GitHub/personal/kpaxx-kamil
python3 -m http.server 4173
```

Then open:

```text
http://127.0.0.1:4173/
```

## Files

- `index.html` - page structure
- `styles.css` - responsive visual system and animations
- `app.js` - KPAXX/English toggle, dictionary, converter, yearly birthday countdown, matching game, and easter eggs
- `assets/` - renamed photo assets used by the site

The Indulge/KL image in `assets/kamil-indulge-kl.jpg` is a resized site copy with embedded EXIF metadata stripped.
