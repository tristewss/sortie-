# Sortie

A concept fitness and readiness app for Airmen: PFRA scoring from the 17 March 2026 charts, a morning readiness check, a training plan to test day, a mock test with timers, and a live squadron view.

Unofficial concept prototype. Not affiliated with or endorsed by the U.S. Air Force or any government agency. Your official score is the one your unit records.

## Put it on your iPhone (free)

1. Open the site in **Safari** (not Chrome) on your iPhone.
2. Tap the **Share** button, then **Add to Home Screen**, then **Add**.
3. Open Sortie from its new icon. It runs full screen and works without a signal after the first load.

On Android: open the site in Chrome, tap the **⋮** menu, then **Add to Home screen** (or **Install app**).

Your workouts, tests and check-ins are stored on your phone. If you join a flight, the Squadron tab sends only your callsign and what your sharing setting allows (readiness color, points improved, sorties, miles, push-ups) to a small Supabase database. Names, scores, waist measurements and check-in answers never leave the phone. Leaving the flight deletes your entry from the server.

The Supabase key in `index.html` is a publishable key, which is meant to ship in client code. Every table is locked, and the app can only call database functions that check each phone's private token.

## Files

- `index.html` – the whole app
- `manifest.webmanifest` – app name, icon and full-screen settings
- `sw.js` – offline cache (bump the version name when files change)
- `icons/` – app icons
