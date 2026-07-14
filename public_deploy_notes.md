# Public deploy notes (Vite React)

## Current state
- Build output is created in: `dist/`
- `dist/index.html` references bundled assets in `dist/assets/`.

## To deploy publicly
You must host the `dist/` folder with a static hosting provider that supports SPA routing.

### Option A: Firebase Hosting (recommended if you already use Firebase)
1. Install Firebase CLI:
   - `npm i -g firebase-tools`
2. Login:
   - `firebase login`
3. Initialize hosting (if not already):
   - `firebase init hosting`
4. Configure `public` to point to `dist`.
5. Deploy:
   - `firebase deploy --only hosting`

### Option B: GitHub Pages
- Works best for apps without custom Firebase config requiring server-side secrets.
- Steps:
  1. Build: `npm run build`
  2. Deploy `dist/` to `gh-pages`.

### Option C: Vercel / Netlify
1. Build: `npm run build`
2. Set output directory to `dist`
3. Deploy.

## SPA routing
If you use client-side routes (React Router / history API), ensure the host rewrites all routes to `index.html`.

## Note on Firebase credentials
- Never commit secrets.
- Put env values in your host provider’s environment variables (or use Firebase config expected by the app). 

