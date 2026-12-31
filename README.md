# boc-site

Support and privacy pages for the **boc** apps, served by GitHub Pages:

https://wholesomebocaj.github.io/boc-site/

Plain HTML and one stylesheet (`assets/style.css`). No build step, no
JavaScript, no analytics.

```
index.html              home: list of boc apps
assets/                 style.css, favicon, app icons (256 px)
vinyl/index.html        boc-vinyl: about + support   → /boc-site/vinyl/
vinyl/privacy/          boc-vinyl privacy policy      → /boc-site/vinyl/privacy/
widgets/                boc-widgets: about + support  → /boc-site/widgets/
widgets/privacy/        boc-widgets privacy policy    → /boc-site/widgets/privacy/
_template/              copy this for a new app (not linked from anywhere)
```

## Adding an app (e.g. boc-widgets, boc-money)

1. Copy `_template/` to a new folder named after the app, e.g. `widgets/`.
2. In both files, replace `APP-NAME`, the description, the feature list, the
   support questions and the privacy details. Update "Last updated".
3. Add its icon: `sips -Z 256 <path to AppIcon.png> --out assets/<app>-icon.png`.
4. In `index.html`, copy the boc-vinyl entry in the app list and point it at the
   new folder and icon.
5. Commit and push. The pages are live at `/boc-site/<folder>/` and
   `/boc-site/<folder>/privacy/` a minute or two later.

Links are relative, so pages work at any address and can be opened from disk.
