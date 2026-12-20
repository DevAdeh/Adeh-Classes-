# Adeh Classes

A demo and pitch website for **Adeh Classes** — custom class websites built for class representatives across departments and universities. Built with HTML, CSS, and JavaScript.

## Preview
![Adeh Classes preview](./preview.png)

## Links

- Live site: [https://adeh-class.vercel.app](https://adeh-class.vercel.app)
- GitHub: [https://github.com/DevAdeh](https://github.com/DevAdeh)

## About

Adeh Classes helps class reps give their classmates a proper online home. Each class gets:

- **Member login + passcode** — outsiders cannot access vote forms, group links or class updates
- **Timetable & dates** — countdowns, online classes and resumption timeline
- **Task tracker** — assignments with saved ticks so nobody misses a deadline
- **Notice board + push notifications** — urgent alerts straight to phones
- **Installable PWA** — opens like a mobile app on Android and iPhone
- **Custom branding** — class name, colors, logo and passcode

The demo on this site is static (no backend required), so class reps can explore the experience safely before committing.

## Features

- Public pitch page with live demo access
- Demo login with hardcoded credentials (`demo@adehclasses.com` / `DEMO-2026`)
- Demo dashboard showing stats, notice board, sample timetable and WhatsApp CTA
- Protected link handling: the real class site is not exposed directly from the pitch page; a screenshot preview is shown instead
- Responsive layout with purple, plum and gold branding
- Saved demo session using `localStorage`

## How it works

- `index.html` is the public pitch page.
- `demo-login.html` validates the demo email and passcode, saves a flag in `localStorage`, and redirects to `demo-dashboard.html`.
- `demo-dashboard.html` checks the flag and redirects back to login if missing. The logout button clears the flag.
- `style.css` holds the shared purple/gold design system (`--bg`, `--purple`, `--plum`, `--gold`, etc.).

No database or Supabase connection is needed for the demo. When a client signs up, a proper backend (Supabase auth + database) is set up for their class.

## Pricing

- **Class setup:** ₦10,000 (one-time)
- **Updates / editing / announcements:** ₦2,000 per request

## Tech used

- HTML
- CSS (custom properties, grid, flexbox)
- JavaScript (`localStorage` for demo session)

## How to use

1. Clone or download this repo
2. Open `index.html` in a browser to view the pitch page
3. Click **See the live demo** or **Try demo**
4. Log in with:
   - Email: `demo@adehclasses.com`
   - Passcode: `DEMO-2026`
5. Deploy the folder to Vercel

## Project structure

```text
adeh-classes/
├── index.html
├── demo-login.html
├── demo-dashboard.html
├── style.css
├── logo.png
├── preview.png
├── preview-llb.png
└── README.md

## Customising
Replace logo.png and preview-llb.png with your own images.

Update the WhatsApp contact number in index.html and demo-dashboard.html.

Change the demo credentials in demo-login.html if needed.

Adjust colors in style.css under :root.

## Credits
Coded by Adeola Ejikunle (DevAdeh) — GitHub

Built for class reps who want a clean, secure, mobile-friendly class hub.

