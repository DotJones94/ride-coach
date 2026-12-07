# Ride Coach

A mobile-first, installable snowboard coaching app for tracking rides and reflecting on progression.

## Current prototype
- Coach-style conversation notes
- Ride logging and ride history
- Progress categories and riding goals
- Rider profile
- Coach hand-off prompt to use with ChatGPT
- JSON export/import backup
- PWA manifest and service worker for home-screen installation

## Run locally
Open `index.html` in a browser. For PWA testing, serve the folder over localhost or deploy to HTTPS.

## Deploy with Netlify
1. In Netlify, choose **Add new site → Import an existing project**.
2. Connect GitHub and select `DotJones94/ride-coach`.
3. Leave build command and publish directory blank (or use `.` as the publish directory).
4. Deploy. Future commits to `main` will trigger a new deploy.
5. Open the HTTPS site on your phone and add it to your home screen.

## Important notes
- This is an early prototype. Ride history, profile, goals and chat notes are stored in browser localStorage on that device only.
- Export a JSON backup before clearing browser data or changing devices.
- Chat notes are not an AI connection. Use **Prepare coach update** to copy your riding context into your Ride Coach ChatGPT conversation.
- No database, user accounts, cloud sync, video storage or live mountain/weather integration is connected yet.
