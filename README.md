# Smart Tourist Safety Monitoring & Incident Response (Prototype)

Frontend prototype demonstrating a tourist safety monitoring and incident-response dashboard built with vanilla HTML, CSS, and JavaScript.

## Overview

This static web application simulates tourist safety workflows, emergency/incident UI controls, and browser-based geolocation lookup (`Live Location` requests GPS permission only when explicitly clicked).

## Tech Stack

- HTML5
- CSS3
- Vanilla JavaScript

## Folder Structure

```text
tourist-safety/
├── index.html   # Main application page
├── style.css    # Application styles
└── app.js       # Client-side state, demo accounts, and GPS interaction
```

## Running Locally

Open `index.html` through any local HTTP server (for example, the VS Code **Live Server** extension or Python):

```bash
python -m http.server 8000
```

Then visit `http://localhost:8000`.

## Limitations & Security Notes

- **Frontend-only prototype:** There is no backend server, real database, or production authentication.
- Demo user accounts in `app.js` are hardcoded client-side placeholders for UI testing only (not real user credentials).
- Geolocation features require HTTPS or `localhost` and user browser permission.
- No automated tests are configured yet.

## Future Improvements

- Add a real backend API with proper authentication (hashed passwords + sessions/JWT) and persistent storage.
- Remove hardcoded demo account records from client source code.
- Separate incident, map, and UI logic into modular JS files.
