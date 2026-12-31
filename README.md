# Rekha Bhore — Flow Air (3D Liquid Glass Writer Website)

A self-contained, single-file literary website for **Rekha Bhore**, automatically powered by her Blogger journal at **https://flow-words.blogspot.com/**.

## What it does

- **Automatic Blogger sync**: Reads the public Blogger JSON feed (`https://flow-words.blogspot.com/feeds/posts/default?alt=json-in-script&callback=...`) using JSONP, so it works from any domain without CORS or API keys.
- **Auto-arranged posts**: Whenever you publish, edit, or label a post on Blogger, the site automatically:
  - sorts posts newest-first (with Newest / Oldest / A–Z controls),
  - highlights the newest post as the Featured Story,
  - generates category filter chips from your Blogger labels with counts,
  - extracts the first image, reading time, date, and excerpt,
  - detects Devanagari/Marathi text and switches to an appropriate serif typeface,
  - opens every post in a glass reader overlay for distraction-free reading.
- **Offline-safe**: An inline snapshot of the feed is embedded in `index.html`, so the site renders immediately and never appears empty if the network is unavailable. It upgrades to the live feed as soon as it connects, refreshes every 10 minutes, and retries when back online.
- **Apple "Liquid Glass" styling**: Frosted translucent panels with backdrop blur/saturation, animated specular sheen that follows the pointer, luminous rim highlights, and ambient aurora orbs behind the glass to refract.
- **3D effects**: Interactive 3D hero stage (rotating glass lens, orbital rings, floating quote cards, perspective cover tile) with cursor-driven rotation, 3D tilt + depth on every post card, scroll parallax, and 3D entrance reveals. Respects `prefers-reduced-motion`.

## Files

- `index.html` — the complete website (HTML + CSS + JS + offline feed snapshot). No build step, no dependencies.
- `feed-raw.json` — raw Blogger feed snapshot used to generate the inline fallback.

## How to publish

1. **Static hosting (recommended)**: Upload `index.html` to Netlify, Vercel, GitHub Pages, Cloudflare Pages, or any web host as `index.html`.
2. **As a Blogger Page**: In Blogger → Pages → New Page → switch to **HTML view**, paste the contents of `index.html`, and publish. (Blogger's HTML editor occasionally reformats inline scripts; static hosting is more reliable.)
3. **Custom domain**: Point your domain to the host, and keep `https://flow-words.blogspot.com/` as the source blog.

## Updating the offline snapshot

The live feed is fetched automatically; you only need to refresh the snapshot if you want to change the built-in offline fallback:

```bash
curl -s 'https://flow-words.blogspot.com/feeds/posts/default?alt=json&max-results=150' -o feed-raw.json
python3 - <<'PY'
import json
snap = 'window.BLOGGER_FEED_SNAPSHOT = ' + json.dumps(json.load(open('feed-raw.json')), ensure_ascii=False, separators=(',', ':')) + ';'
html = open('index.html', encoding='utf-8').read()
start = html.index('window.BLOGGER_FEED_SNAPSHOT = ')
end = html.index(';\n', start) + 1
open('index.html', 'w', encoding='utf-8').write(html[:start] + snap + html[end:])
PY
```

## Local preview

```bash
python3 -m http.server 8000 --bind 0.0.0.0
# open http://localhost:8000
```
