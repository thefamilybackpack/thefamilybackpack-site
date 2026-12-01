SITE-WIDE SEO FOUNDATION (head tags only - NO body content changed)
 
What changed: every page's <head> now has:
  - <meta name="robots" content="max-image-preview:large, ...">   (unlocks Google Discover)
  - Open Graph tags (og:title / og:description / og:url / og:type / og:site_name)
  - og:image + twitter:image pointing to each page's existing hero image (89 pages)
  - Twitter Card tags (summary_large_image where an image exists)
 
These are invisible SEO/social tags. No text, products, prices, or titles were changed.
 
HOW TO UPLOAD: this mirrors the repo structure. Drop all folders into the repo
root (overwriting the existing index.html files), keep folders, commit, push.
 
NOTE: 26 pages have no hero image yet, so they got OG text tags but no og:image
(all gear pages + a few like midwest-family-vacations). Those need a hero image
added next to fully work in Discover/Pinterest.

ALSO INCLUDED: sitemap.xml (all lastmod bumped to 2026-12-01 to prompt Google recrawl).
