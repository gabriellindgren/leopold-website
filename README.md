# Leopold website

Static website for Leopold Budget, a budget app for iPhone, at https://leopoldbudget.com.

- `index.html`, `privacy.html` and `contact.html` are the pages; `styles.css` is shared.
- The look follows the app: its light pink header (`#FEE8F4`), wine titles (`#86234F`), rounded system type and the
  rose gradient of the Left to spend card. Light and dark mode use the app's own colours.
- `images/app/` holds app screenshots inside Apple's iPhone 17 Pro Max Silver bezel, as AVIF with PNG fallbacks. They
  show made-up demo data. `images/art/` holds the app's leopard illustrations. `images/og.jpg` is the link preview.
- `licenses/` holds the Apple Design Resources licence that covers the bezels.
- No JavaScript, cookies, analytics or web fonts.
- Served by GitHub Pages from `main`; `CNAME` sets the domain.

## Run locally

Open `index.html`, or serve the folder:

```sh
python3 -m http.server 8000
```

## Regenerating app images

`tools/frame-screenshot.swift` masks a raw 1320 × 2868 capture to the bezel's display opening and draws the untouched
bezel on top. It writes a PNG and an AVIF without copying metadata:

```sh
swift tools/frame-screenshot.swift 1-overview.png iphone-bezel.png 640 1306 images/app/overview
```

Download the bezel from [Apple Design Resources](https://developer.apple.com/design/resources/). It is not in this
repository on purpose: Apple's licence allows pictures of app mock-ups, not sharing the artwork by itself.

## When the app is released

Replace "Coming soon to the App Store" in `index.html` (hero, closing section and description) and `contact.html` with
Apple's official App Store badge and a link to the app's page.

When the app handles data in a new way, update `privacy.html` and its "Last updated" date.
