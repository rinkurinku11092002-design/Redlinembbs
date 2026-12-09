REDLINE MBBS PWA V2.1
Upload/replace these files in the ROOT of your existing GitHub repository (main branch):
- index.html (replace existing)
- manifest.webmanifest (new)
- sw.js (new)
- icons/ folder containing icon-192.png and icon-512.png (new)
Then wait for GitHub Pages deployment. Open the HTTPS site in Chrome, menu ⋮, choose Install app (or Add to Home screen). This creates an installable PWA, not a standalone APK. Existing localStorage data should remain because the site origin and storage key are unchanged. Back up important data before updating.
