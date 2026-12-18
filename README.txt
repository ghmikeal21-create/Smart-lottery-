SMART LOTTERY — INSTALLABLE WEB APP PACKAGE

Contents:
- index.html: Smart Lottery app
- manifest.webmanifest: install metadata
- service-worker.js: offline caching
- icon-192.png and icon-512.png: app icons

IMPORTANT:
This is a Progressive Web App (PWA) package, not a signed Android APK.
To install it on Android and laptops, publish these files to an HTTPS website.
Then open that HTTPS address in Chrome/Edge and choose "Install app" or
"Add to Home screen". After the first successful load, the app can work offline.

The current app stores lottery data in that browser's local storage. It does not
synchronize data across devices. Do not use this prototype for paid/public draws
without independent security review and audited draw controls.
