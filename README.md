# Sanad — Car Breakdown Assistance System (CBAS) website

A working front-end for the CBAS team project (System Analysis and Design, DAI 311).
Plain static site: **no build step, no server, no API keys**. Open `index.html` and it runs.

Brand: **Sanad (سند)** — "roadside rescue". Navy and white with one amber accent.

---

## What is in the box

```
index.html              the only page (hash router: #/home, #/request, #/track, #/pay, #/provider, #/admin)
assets/
  app.css               all styles (mobile-first, RTL-aware)
  i18n.js               every visible string in English and Arabic
  store.js              demo data, localStorage state, distance/price helpers
  views.js              home + request screens
  views2.js             tracking + payment/receipt/rating screens
  views3.js             provider dashboard + admin dashboard
  app.js                router, role switcher, language switch, map, interactions
  logo.svg              brand mark
  vendor/               Leaflet 1.9.4 (map library, bundled so the site works offline)
screenshots/            screenshots of every main screen, EN and AR, desktop and mobile
```

## How to run it

**On your laptop:** double-click `index.html`. Everything works except the map tiles
(they need internet) and browser geolocation (browsers block it on `file://`; the manual
area picker still works).

**Better, locally:** in the project folder run

```
python -m http.server 8000
```

then open <http://localhost:8000>. Geolocation and the map both work there.

## Publish on GitHub Pages (5 steps)

1. Create a new **public** repository on GitHub, e.g. `cbas-sanad`.
2. Upload everything **inside** this folder (not the folder itself): `index.html` and the
   `assets` folder. Drag-and-drop on the repo page works, or use
   `git add . && git commit -m "CBAS site" && git push`.
3. In the repo: **Settings → Pages**.
4. Under *Build and deployment* choose **Deploy from a branch**, branch **main**, folder **/ (root)**. Save.
5. Wait about a minute. The site appears at `https://<your-username>.github.io/cbas-sanad/`.

Notes:
- Keep the file names and the `assets/` path exactly as they are; the page loads them by relative path.
- GitHub Pages serves over HTTPS, so the browser location button works there.
- `README.md` and the `screenshots/` folder are optional on the site; leave them out of the repo if you prefer a clean upload.

## Demo accounts and roles

Use the **role switcher** in the top bar (or the menu on a phone) to move between the
three users. No passwords: this is a front-end prototype.

| Role | Demo account | What you can do |
| --- | --- | --- |
| Driver | Mohamed Yousef | Request help, pick a problem, share location or area, compare nearby providers, call, track, pay, rate |
| Service provider | Karim Adel (Karim Adel Garage) | See incoming jobs near you, accept one, move it through *on the way → arrived → working → done* |
| Admin | Mona Sherif | Users, providers, requests, reports with charts, reset the demo data |

Every screen is translated. The **EN / ع** switch in the top bar flips language and
layout direction (Arabic is full RTL).

## The flow the report needs

1. **Request help** — choose flat tyre / dead battery / engine / towing.
2. **Location** — "Use my location" (browser geolocation) or pick an area + type a landmark.
3. **Nearest providers** — sorted by real distance (haversine), with rating, phone and a `tel:` call button.
4. **Request** — creates the request; the driver lands on tracking.
5. **Provider** — switch role, accept the job, then advance the status four times.
6. **Tracking** — timeline updates, Leaflet map (OpenStreetMap tiles) shows the provider moving toward the car.
7. **Payment** — online (mock) or cash, then a receipt.
8. **Rating** — 1–5 stars, saved with the request.
9. **Admin** — the requests table and the reports chart update with the new job.

## Data

- All data lives in `localStorage` under the key `sanad.cbas.v1`. Nothing is sent anywhere.
- **Admin → Reset demo data** restores the seeded data (9 past requests, 8 providers, 6 users).
- Prices are per problem type: service fee + call-out fee (flat tyre 120 + 40, battery 150 + 40,
  engine 260 + 50, towing 400 + 60 EGP).
- The map uses OpenStreetMap tiles (free, no key) through Leaflet; Leaflet itself is bundled in `assets/vendor`.

## Browser support

Chrome, Edge, Firefox, Safari (current versions). Mobile-first: tested at 390 px and 1280 px,
English and Arabic.
