# Study Logger

A static, offline-first study logger with optional private cross-device cloud sync on Vercel.

## Deploy to Vercel

1. Import this folder into a Vercel project (Framework Preset: **Other**; no build command or output directory).
2. Create a Vercel KV / Marketplace Redis store and connect it to the project.
3. Confirm these environment variables are present in the Vercel project:
   - `KV_REST_API_URL`
   - `KV_REST_API_TOKEN`
4. Redeploy after adding the environment variables.

The `/api/sync` serverless function stores each user's encrypted-in-transit sync vault in KV. Each vault is addressed by a random 128-bit ID and protected by a separate 256-bit secret. The secret is never sent in the URL and is checked server-side before data is returned or changed.

## Enable sync and link devices

1. Open the deployed app and tap the small status pill in the top-right corner.
2. Choose **Enable cloud sync**. Your current local study data is uploaded.
3. On another device, open the same Vercel URL, tap the status pill, paste the sync key, and choose **Import / link device**.
4. Keep the sync key private. Anyone who has it can access that vault. Use **Copy this device's sync key** to transfer it securely.

Sync runs automatically after local changes, when the app returns online, and when the page is backgrounded. The app continues to work locally if the network or cloud store is unavailable. Sessions are merged by ID (with a timestamp fallback) to reduce accidental overwrites when devices edit offline.

## Offline / PWA

Open the Vercel URL in Safari and use Share → Add to Home Screen. The service worker caches the app shell for offline use. After changing `index.html`, bump `CACHE` in `sw.js` so installed copies fetch the new app shell.

## Data and security notes

- Existing browser-local data is retained; cloud sync is opt-in.
- Sync data is sent over HTTPS and stored in your connected KV store. It is not end-to-end encrypted by this implementation; Vercel/KV operators with storage access can technically access it.
- The sync key is a bearer credential. Do not post it publicly or include it in screenshots.
- The API currently accepts snapshots up to 2 MB. Keep your Vercel KV plan's storage and request limits in mind.
- For a production app with multiple users, add account authentication and a formal conflict-resolution strategy before exposing sync keys to untrusted users.
