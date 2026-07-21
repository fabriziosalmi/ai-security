# Vendored third-party assets

## anchor.min.js

- **Library:** AnchorJS 4.1.0
- **Upstream:** https://github.com/bryanbraun/anchorjs
- **License:** MIT — Copyright (c) 2017 Bryan Braun
- **Source of this copy:** `https://cdnjs.cloudflare.com/ajax/libs/anchor-js/4.1.0/anchor.min.js`
- **SHA-256:** `lZaRhKri35AyJSypXXs4o6OPFTbTmUoltBbDCbdzegg=`

`jekyll-theme-primer` loads this file from cdnjs.cloudflare.com. That made every
visitor's browser contact a third-party CDN, disclosing their IP address and
User-Agent without consent or any other legal basis. The file is served from
this repository instead, so the site contacts no origin other than its own.

The hash above is the exact `integrity` value the theme declared for the CDN
copy, and it matches this file — the vendored copy is the same build, not a
re-minification.

To refresh it, download the same URL, check the hash still matches, and update
this file if the version changes.
