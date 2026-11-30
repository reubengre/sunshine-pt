# Sunshine Talk

A lightweight, JW Library-themed Progressive Web App (PWA) for coordinating congregation public talk assignments and speaker RSVPs, hosted on GitHub Pages.

## Features
- **One-Tap Speaker RSVP:** Brothers open their personal link to view talk details, **Accept** or **Decline**, add the talk to their calendar (`.ics`), and get directions in Google Maps.
- **Multi-Talk Device Storage:** Opened talk invitations are saved locally on the speaker's device without duplicates so they can view and update responses anytime.
- **Outgoing Talks Schedule:** Speakers can enable **Show All Outgoing Talks** in **Settings** (`⋮` menu) to view upcoming congregation outgoing talks.
- **Coordinator Portal (`⋮` → Coordinator Login):**
  - Paste Deckhand invitation emails to auto-fill talk details.
  - Save brothers and mobile numbers for quick one-tap **Text (SMS)** or **WhatsApp** sending.
  - Sync talk statuses across devices via `talks.json` using a fine-grained GitHub token.
  - Receive instant push notifications on Accept/Decline via `ntfy.sh/sunshine-pt`.
- **Installable PWA:** Installable on Android, Samsung, iPhone/iPad, and desktop with custom home-screen icons.

## Repository Files
- `index.html` — Main application
- `manifest.webmanifest` — PWA manifest
- `sw.js` — Service worker for PWA installation
- `talks.json` — Centralized talk schedule and RSVP status store
- `icon-192.png`, `icon-512.png`, `apple-touch-icon.png` — App icons
