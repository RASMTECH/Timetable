RASM 360 installable web app package

UPLOAD ALL FILES AND FOLDERS IN THIS PACKAGE TO THE SAME DIRECTORY ON YOUR HTTPS WEBSITE HOST. Keep the structure:
- index.html (rename RASM360_Timetable_Installable_App.html to index.html if this is the site homepage)
- manifest.webmanifest
- service-worker.js
- icons/icon-192.png
- icons/icon-512.png

IMPORTANT: The install option appears only when the site is served from HTTPS (or localhost) and the browser supports PWA installation. The Install RASM 360 button is included in the page. On iPhone/iPad, users use Safari Share > Add to Home Screen.

The service worker caches the app shell for limited offline loading; Firebase sign-in and live database features still require an internet connection.
