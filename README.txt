Tikdrop – installable web app (PWA)

Files: index.html, manifest.webmanifest, sw.js, icons/

IMPORTANT: installing needs HTTPS (or localhost). Double-clicking index.html will run the
app, but the "Install" option only appears once it is served over HTTPS.

Free hosting (pick one, ~2 minutes):
 - Netlify Drop: go to app.netlify.com/drop and drag this whole folder in.
 - GitHub Pages / Cloudflare Pages / Vercel: upload the folder, open the https link.

Install:
 - Android (Chrome): open the link, tap "Install app" (or menu > Install app).
 - iPhone (Safari): Share > Add to Home Screen.
 - Desktop (Chrome/Edge): click the install icon in the address bar, or the "Install app" button.

Local test: in this folder run  python3 -m http.server 8000  then open http://localhost:8000
