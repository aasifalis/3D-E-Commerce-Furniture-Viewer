# Roomi

**See furniture in your own room before you buy it.**

## The problem

Working as a sales assistant in a furniture store, I saw returned sofas, beds and wardrobes pile up in the stockroom. Very often the reason was simple: **the colour didn't suit the room**, or the piece was bigger than expected. A returned item is usually sold at a discount, costs money to collect and handle, and takes up valuable floor space.

Roomi lets shoppers check colour and size in their real room, using their phone's camera, before they order. No app download is needed.

## Features

- **Catalogue**: eight products loaded from `data/products.json`, with room filters and colour swatches. The product photo changes to match the colour you pick.
- **3D viewer**: rotate and zoom a realistic, textured model of each product, at real-world size. Swatches recolour the model live: velvet colours, wood stains or paint finishes.
- **AR**: place the product in your room at true size, in the colour you picked.
- **Basket**: add and remove items, with a running total kept in `localStorage`. Each item links back to its 3D/AR view in the chosen colour.
- **Insights** (`insights.html`): product views, AR sessions, add-to-basket rate for shoppers who used AR versus those who didn't, and the most popular colour per product.
- **Business case** (`business-case.html`): estimates returns avoided, annual saving, net benefit and payback period from your own assumptions.
- **Mobile-first and accessible**: responsive layouts for phones, labelled buttons and swatches, alt text, keyboard focus styles and a skip link.
- **Add to Home Screen**: an app icon and web app manifest, so Roomi can be saved to an iPhone or Android home screen like an app.

## How AR works

The viewer uses Google's [`<model-viewer>`](https://modelviewer.dev), which picks the best AR mode for the device:

| Device | AR mode | What happens |
|---|---|---|
| Android (Chrome) | **WebXR** | The camera opens in the page. Move the phone to find the floor, and the product appears at real size. Falls back to Google's **Scene Viewer** if WebXR isn't available. |
| iPhone / iPad (Safari) | **Quick Look** | model-viewer converts the `.glb` model to Apple's `.usdz` format on the fly and opens it in Quick Look. |
| Desktop | None | 3D viewer only, with a note to open the page on a phone. |

`ar-scale="fixed"` stops shoppers resizing the model, so what they see is the real size. Colour changes should carry over to WebXR and Quick Look, because both use the model as currently shown (not yet tested on real devices). Scene Viewer loads the original file, so it shows the default colour.

`js/ar.js` records an `ar_opened` event when model-viewer's `ar-status` event reports `session-started` (WebXR). Quick Look and Scene Viewer run outside the page and send no `ar-status`, so for those the AR button tap is recorded instead.

## Tracking

`js/tracking.js` stores events in `localStorage`: `product_view`, `ar_opened`, `colour_changed` and `add_to_basket`, each with `productId`, `colour`, `timestamp` and a per-tab `sessionId`. The data stays in that one browser. In production these events would go to an analytics service. The Insights page has a **Load sample data** button for demos.

## Tech

- HTML, CSS and JavaScript (ES modules, no framework, no build step)
- [`<model-viewer>`](https://modelviewer.dev) 4.0 (built on Three.js) for 3D and AR
- `localStorage` for the basket and tracking
- Docker + Nginx for a containerised static server

## Run it locally

You need a local web server, because browsers block `fetch()` on `file://` pages.

```bash
npx serve . -l 8080
```

Then open http://localhost:8080. Or, with Docker:

```bash
docker compose up --build
```

### Testing AR on your phone

AR needs **HTTPS**. To try it on a phone, put the local server behind an HTTPS tunnel:

```bash
npx localtunnel --port 8080
```

Open the `https://…` address it prints on your phone.

### Deploy to GitHub Pages (free HTTPS link)

The site is static files with relative paths, so it works on GitHub Pages as-is:

1. In the repository, go to **Settings → Pages**.
2. Set **Source** to **Deploy from a branch**, choose your branch and **/ (root)**, then **Save**.
3. After a minute or two the site is live at `https://<username>.github.io/<repository>/`.

Every push to that branch redeploys it. Vercel or Netlify work too.

### What doesn't work over plain `http://` (for example `http://192.168.x.x:8080`)

`localhost` counts as secure, so everything works there on your own computer. On another device over plain HTTP:

- **AR (WebXR)** is blocked, because the browser only allows WebXR on secure pages. The AR button is hidden and the page explains why.
- **Quick Look and Scene Viewer** may not open reliably, so treat AR as HTTPS-only.
- `crypto.randomUUID()` is unavailable. `tracking.js` falls back to its own ID generator for this.
- The 3D viewer, basket, tracking, Insights and Business case pages all work.

Note that `localStorage` is stored per address, so `localhost`, your tunnel URL and your LAN IP each keep separate baskets and tracking data.

## Project structure

```
index.html            Product catalogue
viewer.html           3D viewer + AR
basket.html           Basket
insights.html         Tracking dashboard
business-case.html    ROI calculator
css/                  One stylesheet per page, plus style.css (shared)
js/
  api.js              Loads products.json
  basket.js           Basket logic
  products.js         Catalogue page
  viewer.js           Viewer page, colour changes on the model
  ar.js               Detects AR launches
  tracking.js         Event logging to localStorage
  insights.js         Insights page
  business-case.js    Business case calculations
  utils.js            Shared helpers
data/products.json    Product catalogue (API-shaped mock)
assets/models/        .glb 3D models (see CREDITS.md)
assets/models/textures/  Recoloured textures, one per wood stain or paint colour
assets/images/        Product photos, one per colour
assets/icons/         App icons (icon.svg is the source)
manifest.webmanifest  Web app manifest (Add to Home Screen)
docker/               Dockerfile and nginx.conf
```

## 3D models and photos

Every product has a realistic, textured 3D model in `assets/models/`, at real-world size. Most are CC0 models from [Poly Haven](https://polyhaven.com). The sofa is Wayfair's GlamVelvetSofa (CC BY 4.0, attribution required). Sources and changes are listed in [`assets/models/CREDITS.md`](assets/models/CREDITS.md).

Each colour swatch changes the model in one of three ways, set per colour in `data/products.json`:

- `"variant"`: a colour variant built into the model (the sofa)
- `"textures"`: swaps in a pre-made texture for that wood stain or paint colour (`"original"` restores the model's own)
- neither: tints the fabric directly (the armchair)

Product photos in `assets/images/` are studio renders of the same models in every colour (Three.js, 800 × 600), so the photo changes with the swatch. They are named `<model>-<colour>.jpg`, for example `sofa-pale-pink.jpg`.

### Adding a product

1. Put the `.glb` model in `assets/models/` and name the material that should change colour `finish` (or `fabric`).
2. Add the product to `data/products.json` with its `model`, `thumbnail`, dimensions and colours.
3. Add a photo per colour to `assets/images/`, named as above. Missing photos fall back to a placeholder.
