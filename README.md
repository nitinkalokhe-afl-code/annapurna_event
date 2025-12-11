# Annapurna Event 2025 Landing Page

A lightweight single-page HTML used as the SMS landing URL for Annapurna Event 2025. It opens the Annapurna Pay app via deep link and falls back to the respective app store if the app is not installed.

## Update URLs
- Registration URL: In `index.html`, update `registrationUrl` (currently `https://example.com/register`).
- iOS App Store URL: In `index.html`, replace `YOUR_IOS_APP_STORE_URL_HERE` with the final App Store path.

## Deploy to GitHub Pages
1. Create a public GitHub repository (e.g., `annapurna-event-2025-landing`).
2. Add `index.html` and this `README.md` to the repo root and push to `main`.
3. In GitHub → Repository Settings → Pages: set Source to `main` and folder to `/ (root)`, then save.
4. Wait for the Pages URL (e.g., `https://<username>.github.io/annapurna-event-2025-landing/`) and use that as the SMS landing link.

## Runtime Flow
SMS link → browser opens landing page → JavaScript attempts the `annapurnapay://event/annapurna_event_2025?...` deep link → if the app is installed it opens; otherwise the user is redirected to the appropriate app store.
