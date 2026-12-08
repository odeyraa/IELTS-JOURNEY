# IELTS Journey — starter PWA

A responsive, installable Progressive Web App starter for IELTS preparation.

## Included
- Responsive dashboard and navigation
- Informal 8-question placement check (grammar/vocabulary only; not official IELTS/CEFR)
- Four skill practice pages with lesson outlines and local practice saving
- Grammar Academy and searchable academic vocabulary list
- Local progress tracking using localStorage
- PWA manifest and service worker for install/offline shell

## Run locally
Because service workers require localhost or HTTPS, run a local server in this folder, for example:

```bash
python -m http.server 8000
```

Then open http://localhost:8000.

## Install on Android
Deploy the folder to an HTTPS static host (for example GitHub Pages or Netlify), open the deployed URL in Chrome, then use **Install app** or **Add to Home screen**.

## Important limitations
AI tutoring, automatic pronunciation analysis, speech recognition, audio-based listening tests, and IELTS band scoring are not connected in this starter. The current placement check is a short informal language-knowledge quiz only. Add a secure backend and an AI API before enabling AI feedback; never put a private API key in browser JavaScript.
