Poschim Monai Para Marma Jubo Somaj - Version 1.0

Files:
- index.html: Main application
- manifest.json: Installable PWA metadata
- sw.js: Offline cache / service worker

Run:
1. For quick testing, open index.html in a modern browser. Data is stored in that browser's localStorage.
2. For proper PWA installation and offline service worker support, host these files on HTTPS (e.g. GitHub Pages) or run a local web server.
3. Default Admin PIN: 1234. Change it in Settings after login.
4. Add members, set each member's PIN, create events, and record contributions.
5. Use Backup JSON / Restore JSON to move data between devices manually.

Important limitations of this starter build:
- Offline data entry and local storage work on each device.
- Automatic multi-device cloud synchronization and secure remote authentication are NOT enabled yet. Supabase project URL, public anon key, database schema, Auth, and Row Level Security policies are required before enabling this safely.
- Member PINs in this prototype are local-only and are not a substitute for production authentication.
- For real financial use, deploy over HTTPS, set up secure Supabase Auth/RLS, backups, and test restore procedures.
