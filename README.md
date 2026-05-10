# Schedule I — Mobile

A pocket-sized hustle sim playable in any modern iOS browser (Safari, Chrome,
Google app) and on Android / desktop. It's a mobile-web take on the
Schedule I gameplay loop: **grow → bag → mix → deal → upgrade**, with a
heat/raid system to keep you honest.

Everything is a single static page — no backend, no build step. Saves are
stored locally in the browser via `localStorage`.

> Parody / fictional simulation. No real substances. For entertainment only.

## Files

| File | Purpose |
|---|---|
| `index.html` | The whole game (HTML + CSS + JS). |
| `manifest.webmanifest` | PWA metadata for "Add to Home Screen". |
| `icon.svg` | App icon. |
| `sw.js` | Offline service worker (cache-first shell). |

## Play it on iPhone

You have three options:

### 1. Host it (recommended)

Any static host works (GitHub Pages, Netlify, Vercel, Cloudflare Pages, your
own server). Once hosted, open the URL in **Safari**, **Chrome iOS**, or the
**Google app**.

For the best feel, in Safari tap the **Share** button → **Add to Home Screen**.
This launches it full-screen, hides the URL bar, and respects the iPhone
safe-area (notch / home indicator).

A quick local host from this folder:

```bash
# Python 3
python3 -m http.server 8080

# or Node
npx serve .
```

Then visit `http://<your-mac-or-pc-ip>:8080` from your iPhone (same Wi-Fi).

### 2. GitHub Pages (zero-config)

Push this repo, enable Pages, point it at the branch root, and visit
`https://<user>.github.io/<repo>/` from mobile Safari.

### 3. Open from Files (limited)

You can drop `index.html` into the iCloud Drive / Files app and tap it. iOS
will open it in Safari. Game state still saves locally, but the service worker
won't register from a `file://` URL — that's fine, the game still works.

## Browser support

- iOS 15+ Safari ✅
- Chrome / Google app on iOS (uses WKWebView) ✅
- Android Chrome ✅
- Desktop Chrome / Safari / Firefox ✅

The layout is portrait-first and uses `env(safe-area-inset-*)` so it sits
correctly under the notch and above the home bar.

## How to play

1. **Grow** — Tap a pot, plant a seed. Wait for it to glow ✨ and tap to harvest.
2. **Bag** — Convert raw buds into bags from the Grow tab.
3. **Lab** — Load a bag, then tap additives. Each effect multiplies the bag's
   sale value.
4. **Deals** — Customers want certain effects. Match them all for the biggest
   tips and rep.
5. **Heat** — Every sale raises heat. Hit 100% and you get raided.
6. **Shop** — Buy more pots, faster grows, bigger stash, and crew that
   automate growing / bagging / dealing.

Saves auto-save every few seconds and on day-roll. Use the **Stats** tab to
save manually, sleep until morning (resets some heat), or fully reset.

## Tweaking the game

All balance knobs live near the top of the script in `index.html`:

- `STRAINS` — seed cost, grow time, base value, base effect
- `ADDITIVES` — cost & effect granted
- `EFFECTS` — price multiplier per effect
- `UPGRADES` / `CREW` — costs, scaling, and caps

Refresh the page after editing to apply.
