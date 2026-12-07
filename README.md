# Sample Cafe: one-page website template for Bangkok cafes and shops

[![Tests](https://github.com/SUDARSUN-24/sample-cafe/actions/workflows/tests.yml/badge.svg)](https://github.com/SUDARSUN-24/sample-cafe/actions/workflows/tests.yml)

A fast, bilingual (Thai first, English second) one-page site for a small shop. It is built to turn a
first-time visitor on a phone into a customer: **Directions**, **LINE**, **Call** or walking in.

- Plain HTML, CSS and JavaScript. **No build step, no frameworks, no trackers, no CDN.**
- **Everything shop-specific is in one file: [`site/config.js`](site/config.js).**
- Drag the `site` folder onto Netlify, or deploy it with the Vercel CLI, and it's live.
- **Live demo:** https://sample-cafe-demo.netlify.app

All content is fictional demo content for "Sample Cafe". Put a real shop's details in only with the
owner's permission.

| | |
| --- | --- |
| **What it is** | A one-page website template for small Bangkok cafes and shops, in Thai and English, shown with a made-up cafe |
| **Live demo** | https://sample-cafe-demo.netlify.app |
| **Stack** | HTML, CSS and JavaScript with no build step and no framework. Optional booking and voice concierge on Netlify Functions |
| **Run it** | `node tools/serve.mjs`, then open http://localhost:8080. See [Preview it on your computer](#preview-it-on-your-computer) |
| **Tests** | `npm test` (26 tests). They run on GitHub Actions for every push. More browser checks are listed in [Testing](#testing) |
| **What I built** | I built all of it myself: the design, the one-file config for each shop, the image tools and the tests |

```
sample-cafe/
├── site/                  ← THE WEBSITE (what visitors download).
│   ├── config.js          ← edit this for each shop
│   ├── index.html         ← page skeleton (filled from config by the bake step)
│   ├── 404.html           ← "page not found" (generated)
│   ├── vercel.json        ← the same headers (Vercel)
│   ├── css/  js/  assets/ ← styles, scripts, fonts, photos
│   └── robots.txt, sitemap.xml, site.webmanifest, icons (generated)
├── images-src/            ← original photos (NOT uploaded; tools/images.py makes web versions)
├── tools/
│   ├── images.py          ← resize photos, make AVIF/WebP, placeholders, favicons, OG image
│   ├── bake.mjs           ← copy config.js content into the HTML (for Google + link previews)
│   ├── serve.mjs          ← local test server that behaves like Netlify
│   └── tests/             ← screenshots, click-through tests, Lighthouse + accessibility
├── README.md              ← you are here
├── HOW_IT_WORKS.md        ← every file explained, for learning
└── CREDITS.md             ← photo, font and code credits
```

**You need:** [Node.js](https://nodejs.org) 22+ and, only for new photos, Python 3.10+ with
`pip install pillow` (Pillow 11.3 or newer, for AVIF).

---

**On my portfolio:** https://sudasun.vercel.app/#sample-cafe

![Sample Cafe home page on desktop](docs/screenshots/home.webp)

## Preview it on your computer

```bash
node tools/serve.mjs
```

Then open http://localhost:8080. Double-clicking `site/index.html` also works, but the map preview
and "copy address" are limited there. Use the server for real testing.

---

## Rebrand for a new shop in under 30 minutes

| Time | Step |
| --- | --- |
| 5 min | **Collect** the shop name (Thai and English), address, map pin, hours, phone, LINE link, Instagram, menu with prices, 10–15 photos, and the owner's OK. |
| 10 min | **Edit `site/config.js`** from top to bottom. Every place that needs changing is marked `CHANGE-ME`. |
| 5 min | **Photos:** put them in `images-src/` with the names used in `config.photos`, then run `python tools/images.py`. |
| 1 min | **Bake:** `node tools/bake.mjs`. Read the "Please check" list it prints. |
| 4 min | **Check** at http://localhost:8080 on desktop *and* on your phone (same Wi-Fi: `http://<your-PC-IP>:8080`). |
| 5 min | **Deploy** (see below), then test the live link on a phone. |

**Change the colors:** set `theme:` in config.js to `"warmClassic"`, `"modernMinimal"` or
`"freshGreen"`. Or copy one of the themes, rename it, change the hex colors, then run
`node tools/tests/contrast.mjs` to confirm text stays readable (4.5:1).

**Where do I get the map pin?** In Google Maps, right-click the shop and click the numbers at the
top of the menu (e.g. `13.70536, 100.60143`) to copy them.

**LINE link:** in LINE Official Account Manager, use the "Add friend" URL
(`https://line.me/R/ti/p/@yourid`). The QR code on the page is generated from this link.

---

## CHANGE-ME checklist

Tick every line before showing a client.

**config.js**
- [ ] `site.url`: the real address (e.g. `https://somchai-coffee.netlify.app`, no `/` at the end)
- [ ] `site.demoNotice: false`: removes the "demo website" note in the footer
- [ ] `business.name` (th + en), `monogram`, `tagline`, `eyebrow`, `schemaType`
- [ ] `theme`
- [ ] `contact.phone` (`+66…` format) and `phoneDisplay`
- [ ] `contact.line.id` and `contact.line.url`: **scan the QR on the page with your phone to test it**
- [ ] `contact.instagram`
- [ ] `location.address`, `street`, `locality`, `postalCode`, **`geo`** (check the pin on the map!)
- [ ] `location.steps`: walk the route yourself or ask the owner; name things a first-timer can see
- [ ] `location.transit` and `parking`
- [ ] `hours.weekly`, `closedDates`, `note`
- [ ] `photos`: one entry per photo with **alt text in both languages** that describes the photo
- [ ] `signature.items` and `menu.categories`: names, prices, badges
- [ ] `story`: 2–3 true sentences from the owner
- [ ] `reviews`: **real reviews only** (see below). Set `isSample: false` only when they are real,
      or delete the items to hide the section.
- [ ] `seo.title` (about 60 characters) and `seo.description` (about 150)

**Files**
- [ ] Old demo photos removed from `images-src/` and replaced with the shop's photos
- [ ] `python tools/images.py` then `node tools/bake.mjs` run, with no warnings left
- [ ] `frame-src` in `netlify.toml` / `vercel.json` matches `location.embed` (OSM or Google)
- [ ] After deploy: link preview tested by sending the URL to yourself in LINE

### About reviews

Never invent testimonials. That's misleading to customers and against consumer protection rules.
Use reviews the shop really received, with the reviewer's permission, or clearly attributed (for
example "Google review, March 2026"). Put the platform in `source`. While `isSample` is `true`, the
page shows a visible "sample text" label. Reviews are never added to Google structured data, because
Google doesn't allow a business to mark up reviews of itself.

---

## Image prep guide

**Never hotlink photos from other websites.** Use the shop's own photos, or photos the shop has
the rights to.

| Photo | Used for | Shoot / crop as | Minimum source size |
| --- | --- | --- | --- |
| `hero` | Full-screen top photo | Landscape 3:2, subject a little right of centre, calm dark area at the bottom for text | **3000 × 2000** |
| Signature items | 4 menu highlight cards | Square-ish or portrait, the dish fills the frame | 1600 px wide |
| `story-*` | Arch-shaped photo in "Our story" | Portrait 4:5 works best | 1600 px wide |
| Gallery `g-*` | Grid + full-screen viewer | Mix of landscape and 1–2 portrait (`size: "tall"`) | 1920 px wide |
| Find-us step photo | e.g. the entrance or the sign | Landscape 3:2, taken from where customers arrive | 1280 px wide |

**Tips that make a shop look expensive:**
- Shoot in daylight near a window. Turn off the yellow ceiling lights. No flash.
- Keep the phone level, step back, and show one thing per photo.
- Take the hero photo with nothing important in the bottom third (the name goes there).
- Use the same time of day for all photos so the colors match. `images.py` also applies one gentle,
  consistent color grade to every photo.

**Then:**
1. Save as JPEG (or PNG/WebP) in `images-src/`, named exactly like the key in `config.photos`
   (e.g. `images-src/latte.jpg` → `"latte"`). Use lowercase with dashes.
2. Add alt text for each photo in `config.photos` (what a blind visitor needs to know, in one sentence).
3. If a crop cuts off the important part, set `focus: "x% y%"` (e.g. `"30% 60%"` = left and lower).
4. Run `python tools/images.py`, then `node tools/bake.mjs`.

What `images.py` makes for each photo: AVIF + WebP at up to 6 widths (400–1920 px; up to 2560 px
for the hero) for responsive `srcset`, two JPEG fallbacks, a tall 9:16 crop of the hero for phones,
a tiny blurred placeholder, and content-hashed file names so long browser caching is safe. It also
makes the 1200×630 link-preview image and the favicons. Typical result: the phone hero is about
33 KB on a typical phone and about 200 KB on the sharpest screens, instead of a multi-megabyte
original.

---

## Deploy to Netlify (website + booking backend)

The booking system needs Netlify's functions, so deploy with Netlify's command-line tool from the
**project folder** (not by dragging the `site` folder: that publishes the pages without the backend).

```bash
npm install                                   # once: the one backend package
npx netlify-cli login                         # once, opens the browser
npx netlify-cli sites:create --name <shop-name>     # once per shop (or: npx netlify-cli link)
npx netlify-cli env:set ADMIN_KEY "<a long secret>" # once: the staff key for /admin.html
node tools/bake.mjs
npx netlify-cli deploy --prod
```

1. `netlify.toml` (in the project folder) tells Netlify that `site/` is the website and
   `netlify/functions/` is the backend, and sets the security headers.
2. Put the address in `site.url` in `config.js`, bake, and deploy again.
3. Check it: `curl -I https://<address>` should show `content-security-policy`, and
   `https://<address>/api/health` should answer `{"ok":true,...}`.
4. Test the live site with https://pagespeed.web.dev (choose "Mobile").
5. Optional: **Domain management → Add a domain** to use the shop's own domain. HTTPS is free and
   automatic.

Updating later: edit config → `node tools/bake.mjs` → `npx netlify-cli deploy --prod`.
After changing `ADMIN_KEY`, deploy again: functions read it at deploy time.

> **Note (November 2026):** Netlify's free plan now adds a "Hosted on Netlify" badge script to
> every page. This site's security policy blocks it, so the badge doesn't show, but the browser
> console logs 2 errors and Lighthouse Best Practices drops to about 92. A paid Netlify plan can
> switch the badge off. Otherwise use Vercel (below), which adds nothing to the page.

## Deploy to Vercel (what the demo uses)

The demo is live at **https://sample-cafe-demo.netlify.app**. `site/vercel.json` holds the
same security and cache headers as `netlify.toml`. `site/.vercelignore` keeps tool files out of
the upload.

```bash
npx vercel@latest login                                    # once, opens the browser
cd site
npx vercel@latest link --yes --project <shop-name>         # once per shop
npx vercel@latest build --prod
npx vercel@latest deploy --prebuilt --prod --yes
```

1. The last command prints the live address (`Aliased https://…vercel.app`). If the name you
   wanted was taken, Vercel adds a word to it (e.g. `-peach`). For a nicer address, run
   `npx vercel@latest domains add <nice-name>.vercel.app <shop-name>` and deploy again.
2. Put that address in `site.url` in `config.js`, run `node tools/bake.mjs`, and repeat the last
   two commands.
3. Check the headers: `curl -I https://<address>` should show `content-security-policy`.

Vercel's free (Hobby) plan is for **non-commercial** use. That's fine for this demo and your
portfolio. A paying client's site needs Vercel Pro, or Netlify.

---

## Testing

```bash
cd tools && npm install && cd ..   # once: Playwright, Lighthouse, axe (uses your installed Chrome)
node tools/serve.mjs               # keep running in a second terminal

node --test tools/tests/hours.test.mjs   # opening-hours logic (no browser needed)
node tools/tests/contrast.mjs      # color contrast of all 3 themes
node tools/tests/interactions.mjs  # clicks every button, tab, lightbox, toggle (77 checks)
node tools/tests/screens.mjs       # screenshots at 360/390/768/1440 → ./shots
node tools/tests/audit.mjs         # Lighthouse (median of 3) + axe accessibility scan
```

Tip: keep `tools/node_modules` out of OneDrive, or pause syncing while installing.

---

## Troubleshooting

| Problem | Fix |
| --- | --- |
| Changed config but LINE/Facebook preview shows old text | Run `node tools/bake.mjs` and redeploy. Previews are cached by LINE for a while too. |
| Console says "config.js changed since the last bake" | Same: run the bake. The page still works meanwhile. |
| A photo is grey | Its name in `config.photos` doesn't match a file in `images-src/`, or `images.py` wasn't run. |
| Map preview stays blank after tapping | `frame-src` in `netlify.toml` must include the map site you chose in `location.embed`. |
| "Open now" is wrong | Check `hours.weekly` uses 24-hour `"HH:MM"`; the time zone is `Asia/Bangkok`. |
| A word (e.g. "Müller", "€", Japanese) shows in a different-looking font | The fonts include all Thai letters but only basic English letters and a few symbols, so other characters fall back to the phone's font. See "Fonts" in HOW_IT_WORKS.md to add them. |

## Booking system (free, optional)

A real backend, with no monthly cost: it runs on Netlify Functions and keeps its data in Netlify
Blobs, both included in Netlify's free plan.

- **Reserve a table** (the section after the menu): the visitor picks guests, day and time, and is
  confirmed at once with a code. Seats are limited by `booking.seats` in `config.js`; a time that is
  full cannot be chosen.
- **Pre-orders**: the voice concierge builds the order; "Place order" sends it to the cafe with a
  pickup time and returns a code. The server prices the order from the menu in `config.js`, so a
  visitor cannot send their own total. Payment is at the cafe.
- **Check or cancel**: with the code and the phone number used.
- **Staff dashboard**: `/admin.html`, with the staff key (`ADMIN_KEY`). One day at a time: bookings,
  guests, orders, order total, and buttons to seat, accept, mark ready, and so on.
- **By voice**: "จองโต๊ะ 2 คน พรุ่งนี้ 10 โมง" or "book a table for two tomorrow at 10" opens the
  form with that filled in. The visitor types the name and phone and confirms.

What you should know:

- **Personal data**: it stores a name, a phone number and an optional note for each booking or
  order, and deletes them 30 days after the date. A real shop needs to say so in its privacy
  notice, and the owner is responsible for that data.
- **The staff key is a password.** Anyone who has it can see customers' names and phone numbers.
  Keep it out of the code and out of chats; change it with `netlify env:set` if it leaks.
- **Limits**: one visitor can make 6 bookings/orders an hour, and 10 wrong staff keys an hour.
- **No payments, no notifications.** Staff see new bookings by opening the dashboard (it refreshes
  every 30 seconds). There is no email, SMS or LINE message to the shop or the customer.
- **Two people booking the very last seats in the same second** could both get through: the free
  storage has no locking. For a small cafe that is rare; the dashboard shows it if it happens.
- **Other hosts**: on Vercel (static only) the form turns into "book on LINE" by itself and
  pre-orders go to LINE as before.
- Rules live in `backend/core.mjs`; `node tools/bake.mjs` writes `backend/shop.generated.mjs`
  (prices, hours, booking settings) from `config.js`. Turn things off with `booking.enabled` and
  `orders.enabled`.

Try it on your computer: `node tools/serve.mjs` runs the same backend with the data in memory
(staff key `local-admin`). Tests: `node --test tools/tests/api.test.mjs` (the rules) and
`node tools/tests/booking.mjs` (in a browser; start the server with `node tools/serve.mjs --test`).

---

## Voice concierge (free, optional)

A "Talk to us" button: visitors speak or type in Thai or English, the
assistant answers out loud, and the page reacts while it talks: it highlights
a menu item, opens the map, switches language and builds a pre-order card
with a "Send on LINE" button. Nothing is ordered or paid automatically.

It costs nothing and needs no account, API key or server. Hearing and
speaking use the visitor's own browser; the answers come from `config.js`
(menu, prices, hours, location) plus the `concierge.faq` list, where you add
the shop's own questions and answers. It is keyword matching, not AI: it
handles questions about the shop and pre-orders, and says so when it does not
understand.

- Voice input works in Chrome, Edge and Safari. Other browsers (Firefox) get
  the same assistant as a text chat.
- Spoken replies need a voice for the language on the visitor's device. If
  there is no Thai voice, Thai replies are shown as text only.
- With voice, the browser may send audio to its own provider (Google, Apple)
  to turn it into text. The panel says so before the microphone starts. For
  a real shop, mention it in the shop's privacy notice.
- The security headers (`vercel.json`, `netlify.toml`) allow the microphone
  on this site only (`microphone=(self)`).
- Turn it off with `concierge.enabled: false`. Tests:
  `node tools/tests/concierge.mjs` (start the server with `node tools/serve.mjs --test`).
