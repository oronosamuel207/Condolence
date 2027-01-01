# Condolence List Maker

An installable web app for recording condolence contributions (UGX) and turning them into ready-to-share WhatsApp messages.

## Features

- Multiple condolence lists, each with its own title, date, members and payment numbers
- WhatsApp message generator with copy and "Open in WhatsApp" buttons
- Paste an existing numbered list to import its members
- Dashboard with total collected, saved lists, unique members and average contribution
- Each person is counted once per list
- Member history across lists, with suggestions for similar names
- Backup and restore
- Light and dark mode, offline support, installable as a PWA

## Files

| File | Purpose |
|---|---|
| `index.html` | The whole app (HTML, CSS and JavaScript) |
| `manifest.webmanifest` | PWA name, colours and icons |
| `sw.js` | Service worker for offline use |
| `icon-180.png` | Apple touch icon |
| `icon-192.png`, `icon-512.png` | App icons |
| `icon-maskable.png` | Maskable icon for Android |

There is no build step and there are no dependencies.

## Run locally

```bash
python3 -m http.server 8000
```

Open `http://localhost:8000`.

## Deploy

Upload the files to the root of the repository and import it into Vercel as a static site (framework preset: **Other**). Installation needs HTTPS, which Vercel provides.

## Install

Open the site in Chrome, tap the **⋮** menu, then choose **Install app** or **Add to Home screen**.

## Usage

1. Tap **New list** and fill in the title.
2. Add members and amounts, or paste an existing list.
3. Enter the payment numbers and registered name.
4. Copy the message or open it in WhatsApp.

## Data and privacy

Data is stored only in the browser on your device and is not sent to a server by the app. Opening a message in WhatsApp passes its text to WhatsApp. Clearing browser data deletes your lists, so use **Copy backup** regularly.

Do not commit backups, member names or phone numbers to this repository.

## Author

Built by **Orono Sam**.
