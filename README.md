# Chetna Jajotar — Art Portfolio

A small static artist portfolio with a private studio page for managing the work.

- `index.html` — public portfolio
- `admin.html` — private studio login and content manager

## Local preview

```bash
python3 -m http.server 8000
# open http://localhost:8000
```

Opening `index.html` directly from disk also works in most browsers.

## Editing content

Sign in through `admin.html` to:

- upload, edit, publish, and delete artworks
- add artwork details as consistent tags: category, year, dimensions, and any extra tags (a suggested size is filled from the photo shape)
- choose the gallery look: a frame that hugs each artwork, or a borderless layout
- set the landing background photo and the About-section photo separately
- edit the landing-page text, about section, and contact details

Landing-page text is saved to the site's Supabase storage and is read by the public page on load.
The same file also stores the gallery-look preference. Append `?gallery=plain` to the public
site URL to preview the borderless layout without changing the saved setting.

On both desktop and mobile the top of the public page shows the artist name over a translucent
photo, which fades as you scroll. Recent pieces also lean into the hero (a horizontal strip on
small screens) so real work is visible without scrolling; click any of them to open it. Use
**Landing Background Photo** in Studio to choose that image; if it is empty, the About-section
photo is used instead.

Artwork images display a diagonal Instagram watermark based on the Instagram URL in the
landing-page settings. The watermark is an overlay, so the uploaded files stay clean.

## Deployment

The folder is ready for static hosting (GitHub Pages, Netlify, Vercel, Cloudflare Pages, S3, etc.).
No build step is required.

## Browser support

Modern evergreen browsers. Image conversion uses `createImageBitmap` + canvas WebP encoding
(Safari 15+, Chrome, Firefox, Edge).
