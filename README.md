# App Store pages — Car Parking Puzzles 3D

The three public URLs App Store Connect asks for, as static pages. The sources live here,
in the project repository, so every edit is versioned and reproducible.

| Page | File | Live URL |
| --- | --- | --- |
| Technical Support URL | `support.html` | https://africamonkey.github.io/parking-puzzles-site/support.html |
| Privacy Policy URL | `privacy.html` | https://africamonkey.github.io/parking-puzzles-site/privacy.html |
| Marketing URL | `index.html` | https://africamonkey.github.io/parking-puzzles-site/ |

The pages are served by the public repository `africamonkey/parking-puzzles-site`
(GitHub Pages, branch `main`, root directory). `Tools/publish_site.sh` copies this
directory into that repository and pushes it.

## Editing

1. Change the files here.
2. Run `Tools/publish_site.sh`.
3. The live site updates within a minute or two. The pages are plain HTML with one
   shared stylesheet (`assets/site.css`), so a preview in a browser is enough.

## Facts the pages state

Keep them in sync with the code — every claim below is checked against the project:

- **Levels:** the tutorial plus 42 main levels — Easy 1–15, Medium 16–30, Hard 31–42
  (`Scripts/manager.gd`, `TIERS`). Bay sizes: 2.5 × 5.5 m, 2.35 × 5.35 m, 2.2 × 5.2 m.
- **Stars:** three per level, 126 in total.
- **Offline:** no account, no ads, no in-app purchases, no network requests
  (audited in `docs/ios/release-checklist.md`).
- **Progress:** one save file in the app sandbox; removed when the app is deleted.
- **Requirements:** iOS 15.0 or later; iPhone XS / XR or newer, or an iPad with an
  A12-class chip or newer (the mobile renderer forces the A12 performance floor).
- **Contact:** Kaiqi Wang, gzez2012@163.com.

### The app version is deliberately not on these pages

The support page used to state `1.0 (build 3)`. Every release then had to edit
the page and republish the site, and a stale build number on a live support page
is worse than none. The App Store listing and TestFlight are the single source
of truth, so the page points there instead. **Do not add a version or build
number back** — that is what makes a release a one-step process.

## The App Store link

The call to action points at the app's permanent store page:

```
https://apps.apple.com/app/id6850235373
```

The App ID was taken from the App Store Connect record for *Car Parking Puzzles 3D*.
The same URL is worth keeping in `docs/ios/app-store-metadata.md` and
`docs/ios/release-checklist.md`, so a future version does not have to look it up again.
