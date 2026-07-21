# Milano — Premium Gaming Center Platform

A full-stack-ready reservation platform for the Milano gamenet: premium dark UI
(glassmorphism + neumorphism + minimalism), authentication, user dashboard and a
complete PC / PlayStation reservation engine with a midnight-crossing booking cycle.

## Stack

- **Next.js 14** (App Router) + React 18
- **Tailwind CSS 3** — custom design system (glass, neo shadows, glows)
- **Framer Motion** — page/section/card animations
- **lucide-react** — icon set
- Static export (`output: "export"`) → deployable on **any** host

## Pages

| Route        | Description                                                        |
| ------------ | ------------------------------------------------------------------ |
| `/`          | Home — hero, about, features, station preview, hours, testimonials, location, rules, FAQ |
| `/auth`      | Login / Signup — glass panel, validation, password toggle           |
| `/reserve`   | 6-step reservation wizard (type → date → category → stations → time → review) |
| `/dashboard` | Profile, Hourben balance, upcoming reservations + live countdown, history, stats, preferences |

## Booking logic (lib/time.js, lib/store.js)

- Cycle runs **08:00 → 04:00 next day** (crosses midnight)
- Only **today + tomorrow** bookable; slots always move forward, past hours hidden
- Hourly slots, duration up to cycle close, per-station conflict checking
- **PC**: multi-station selection (PC-N1..8, PC-V1..8, PC-C1..2)
- **PlayStation**: single-station only (PS-N1..4, PS-V1..2)
- Price = hourly rate × hours × stations

### Pricing (Toman / hour)

| Station            | Specs                        | Price    | Count |
| ------------------ | ---------------------------- | -------- | ----- |
| Normal PC          | RTX 4060 · 200Hz             | 70,000   | 8     |
| VIP PC             | RTX 4070 Super · 260/360Hz   | 110,000  | 8     |
| CIP PC             | RTX 5070 · 360Hz 2K          | 150,000  | 2     |
| Normal PlayStation | PS5 · 4K TV                  | 80,000   | 4     |
| VIP PlayStation    | PS5 Pro · 4K 120Hz OLED      | 150,000  | 2     |

## Run locally

```bash
npm install
npm run dev        # development on :3000
```

## Deploy to a real host

```bash
npm run build      # outputs a static site to ./out
```

Upload the **`out/`** folder to any static host — Apache/Nginx (`out/` as docroot),
cPanel (`public_html`), Netlify, Vercel, GitHub Pages, or serve via `npx serve out`.

Or run the Node server instead (needs a Node host):

```bash
npm run build && npm start   # next start on :3000
```

## Backend integration points

The demo persists users/reservations in `localStorage` so everything works
end-to-end on a static host. Production hooks are documented inline:

- `lib/store.js` — every function maps 1:1 to a REST endpoint
  (`POST /api/auth/signup`, `POST /api/reservations`, …) and includes the
  intended SQL schema for User / Station / Reservation / Payment.
- `lib/reminder.js` — SMS reminder placeholder. Implement `sendSms()` with your
  provider (Kavenegar / Twilio / …) and run a scheduler that fires
  `dispatchReminder()` 30 minutes before each reservation. The exact message
  format is already built by `reminderMessage()`.
"# milano" 
