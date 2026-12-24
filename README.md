# QR Menu Builder

Restaurants build a menu (categories, dishes, prices, veg/non-veg), get a live print-ready preview, and share it via a link + QR code for tables. The whole menu is encoded in the link itself — no server or signup needed.

**Live demo:** https://ezsites-qr-menu-builder.vercel.app

## Features

- Add/edit/delete categories and dishes; veg 🟢 / non-veg 🔴 markers
- Live elegant menu preview as you type
- Shareable link with the menu URL-encoded in the hash; opening it shows a clean view-only menu
- QR code of the menu link (downloadable PNG) for table stands
- Print-friendly menu view
- Editable sample menu preloaded; edits auto-saved in localStorage

## Tech stack

- Single self-contained `index.html` — vanilla HTML, CSS and JavaScript (no build step)
- Google Fonts; QR code generation via the qrcodejs library (cdnjs CDN) where applicable
- `localStorage` for on-device persistence where applicable — no backend, no API keys, no tracking

## How to run

Open `index.html` in any modern browser. That's it — or serve the folder with any static host.

## Author

Built by **Pushkar Mishra · Ezsites** — freelance web developer, Patna.
Portfolio: https://pushkar-portfolio-six.vercel.app
