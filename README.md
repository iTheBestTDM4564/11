# Vertis Works LTD – Website (Vite + React + Tailwind)

## Quick start
```bash
npm install
npm run dev
```

## Build
```bash
npm run build
```

## Deploy to Netlify
1. Create a new site on Netlify and link this repo.
2. Build command: `npm run build` ; Publish directory: `dist`.
3. After deploy, set up your custom domain.
4. DNS at EuroDNS:
   - CNAME: `www` → your-site-name.netlify.app
   - A (root apex `vertis.com.mt`): 75.2.60.5 and 99.83.190.102
   - (Or use Netlify DNS to avoid A records)

## Images
All uploaded images are under `public/images`. Update gallery entries in `src/App.jsx` if you want to add/remove photos.

## Editing content
- Edit text and contacts inside `src/App.jsx` (the BRAND object and copy).
- Optional: Netlify CMS files are under `/admin` (requires GitHub backend + Netlify Identity, see Netlify docs).
