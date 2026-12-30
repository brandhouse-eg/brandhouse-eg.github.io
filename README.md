# Brand House — براند هاوس (v2 static site)

Single-page Arabic RTL site for Brand House for Real Estate Investment & Marketing (Cairo).
Static folder: no build step, no framework, no external requests.

## Files
```
index.html                    the page (markup + the styles inlined in <head> + one inline script that renders the catalogue)
assets/js/projects-data.js    THE catalogue data file — every project, price and date (loaded deferred)
assets/fonts/*.woff2          Tajawal, self-hosted (8 files, ~78 KB)
```

## Updating prices (the weekly refresh)
Everything lives in `assets/js/projects-data.js`.

1. Open it. Each project is one object with `name`, `dev`, `area`, `place`, `types`, `line`,
   `own` and a `price` block:
   ```js
   "price": { "from": 7253000, "unit": "", "per_m2": null,
              "plan": "مقدم ١.٥٪ وتقسيط ١١.٥ سنة",
              "source": "https://www.nawy.com/ar/compound/…",
              "checked": "2026-12-30", "note": "" }
   ```
2. Change `from` (or `per_m2`), set `unit` to the unit type the figure is for, keep `source`
   as the page the number came from, and set `checked` to the day you checked it.
3. Bump `"updated": "YYYY-MM-DD"` at the top of the file — that is the date shown above the grid.
4. Nothing else needs touching. Leave `from` and `per_m2` as `null` when no figure can be
   grounded; the card then shows «السعر عند الاستفسار» instead of a number.

The page shows, per card: the price, the unit type it applies to, and «آخر تحديث: <date>».

## What is on the page
Top bar, header, hero with six area chips, search card (area + type), stats, عن الشركة,
مناطق التغطية (six areas with live project counts), دليل مشروعات السوق (56 projects, filter by
area / type / text, «مشروعاتنا فقط» toggle, load-more), خدماتنا, developer strip, contact, footer,
floating WhatsApp.

Projects Refaat markets himself carry the gold «نتعامل فيه مباشرة» tag and a gold card border.

## Contact points
01005657524 (primary + WhatsApp), 01111894844, wa.me/201005657524, BRANDHOUSE2027@gmail.com

## Deliberate omissions
- No payment plans and no delivery dates.
- No «الأسعار استرشادية» line anywhere (banned).
- No project photography: card art is CSS/SVG, so nothing pretends to be a real render.

## Notes
- The catalogue renders from the data file with JavaScript. Without JS the grid is empty and a
  `<noscript>` line points to WhatsApp.
- Styles live inline in `index.html` `<head>` (no separate stylesheet request) so the first screen
  paints as soon as the HTML lands, and the data file is deferred so the hero never waits for it.
  Edit styles in `index.html`, not in a CSS file.
- Prices move fast. The figures shipped here were checked on 2026-12-30 and each one keeps its
  source URL in the data file.
