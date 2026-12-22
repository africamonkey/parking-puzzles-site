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

## The App Store link

The call to action points at an App Store *search* for the exact title, because the
app is not published yet:

```
https://apps.apple.com/us/search?term=Car%20Parking%20Puzzles%203D
```

The search resolves to the app as soon as it is on the store, and it never becomes a
dead link in the meantime. Once the listing is live, replace it with the permanent
`https://apps.apple.com/app/id<APP_ID>` URL in `index.html`.
