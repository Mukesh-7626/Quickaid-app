# QuickAid — SOS & Emergency Companion

A fast, offline-first emergency web app (PWA) designed to help during critical moments with zero login required.

## Features

- **Emergency SOS Command Center** — One-tap SOS with 7 emergency types, slide-to-confirm, cancelable 3-second safety countdown, direct `108` / `112` dialers, and live status indicators.
- **Exact Location System** — Fresh high-accuracy GPS (`maximumAge: 0`), continuous live tracking (`watchPosition`), automatic street address lookup (OpenStreetMap Nominatim), accuracy badges, and a manual street/pincode search & coordinate picker.
- **Multi-Channel Family Alerts** — Send pre-filled emergency messages (address, coordinates, Google Maps link, and optional blood group/allergies) via **WhatsApp**, **SMS** (mobile), **Email**, **Copy/Share**, or an optional custom **Webhook URL**, with a per-contact **Mark sent** tracker.
- **Offline First-Aid Guides + 110 BPM CPR Metronome** — 9 searchable emergency guides (CPR, Choking, Severe Bleeding, Heart Attack, Stroke FAST, Burns, Seizure, Snake Bite, Fainting) with interactive checklists, voice read-aloud, and live audio/visual CPR rhythm metronome.
- **Nearby Hospitals Finder** — Guest-unlocked interactive **Offline Radar Map** + toggleable **Live OpenStreetMap** embed, auto-fetching real hospitals via OpenStreetMap Overpass API with offline sample fallback, search, capability & radius filters, and Google Maps directions.
- **Ambulance Assistance** — Direct `108` / `112` call cards, nearby Google Maps search, and a clearly labeled demo dispatch tracker.
- **Medical ICE Card & Backup** — Printable/copyable In Case of Emergency (ICE) card with blood group, allergies, conditions, medications, doctor, primary contact, and insurance policy, plus **Export / Import JSON backup**.
- **Emergency Toolkit** — Audible Web Audio siren, full-screen strobe signal (respects Reduce Motion), and quick copy SOS text.
- **Accessibility & Multi-Language** — **English (`EN`)**, **Tamil (`தமிழ்`)**, and **Hindi (`हिंदी`)**, **Dark Mode**, Larger Text, High Contrast, Reduce Motion, Spoken Guidance, Voice Commands, and keyboard shortcuts (`Alt+S` SOS, `Alt+A` Alert Family, `Alt+L` Location, `Alt+D` Dark Mode, `Ctrl/Cmd+K` Quick Actions).
- **Emergency History** — Event stats, search, filter pills, and CSV export.

## Run Locally

No build step or Node.js required:

```bash
python -m http.server 8765
```

Then open `http://127.0.0.1:8765/`.

## Publish to GitHub Pages (Free HTTPS Hosting)

> HTTPS is required on mobile phones for live GPS, Service Worker offline caching, and Web Share API.

### Option A — GitHub Web UI (No install needed)
1. Sign in at [github.com](https://github.com) and click **New repository** (e.g., `quickaid-emergency-companion`, Public).
2. Click **uploading an existing file** and drag all files/folders from this project (`index.html`, `styles.css`, `manifest.json`, `sw.js`, `README.md`, `.nojekyll`, `js/`, `.github/`).
3. Commit to the `main` branch.
4. Go to **Settings → Pages → Build and deployment → Source → GitHub Actions** (or **Deploy from a branch → `main` / `/ (root)`**).
5. Your app will be live at `https://<your-username>.github.io/quickaid-emergency-companion/`.

### Option B — Git CLI (After installing Git)
```bash
git init
git add .
git commit -m "Initial commit: QuickAid v6"
git branch -M main
git remote add origin https://github.com/<your-username>/quickaid-emergency-companion.git
git push -u origin main
```

## Notes & Safety Disclaimer

- Browsers cannot silently auto-send carrier SMS without a backend gateway. Use **WhatsApp**, **SMS** (on mobile), **Email**, or configure an optional **Auto-Alert Webhook URL** in **Profile**.
- QuickAid cannot verify real-time hospital bed, ICU, or doctor availability. Always call **`108`** or **`112`** in life-threatening emergencies.
- All user data (contacts, medical profile, history) is stored locally in your browser's `localStorage` and never sent to any QuickAid server.
