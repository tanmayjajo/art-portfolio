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
- choose the featured artwork
- update the artist portrait
- edit the landing-page text, about section, and contact details

Landing-page text is saved to the site's Supabase storage and is read by the public page on load.

## Deployment

The folder is ready for static hosting (GitHub Pages, Netlify, Vercel, Cloudflare Pages, S3, etc.).
No build step is required.

## Browser support

Modern evergreen browsers. Image conversion uses `createImageBitmap` + canvas WebP encoding
(Safari 15+, Chrome, Firefox, Edge).
