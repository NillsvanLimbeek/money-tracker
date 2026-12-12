# One Worker serves both the API and the frontend

The built frontend is served as static assets by the same Worker that handles `/api/*`, rather than from Cloudflare Pages on a separate origin. Sharing one origin keeps the better-auth session cookie first-party, which iOS Safari requires for it to be sent at all, and removes the need for CORS.

## Considered Options

- **Pages for the frontend, a Worker for the API**: the original plan. The cross-origin cookie was blocked by iOS Safari, and the main way the app is used is in the browser on a phone.
