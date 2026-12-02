# Hack the Cube 2026 - event website

Website for **Hack the Cube 2026**, a 24-hour hackathon organised by the CSI Student Chapter at Dr. D. Y. Patil Institute of Technology, Pimpri, Pune (event dates in the code: 4-5 October 2026). This repository is the event's site, not a hackathon entry.

**Team project.** Commits: [@ThatAnacondaGuy](https://github.com/ThatAnacondaGuy) 32, [@MohitMulik](https://github.com/MohitMulik) 6, [@HarshalAndhale9657](https://github.com/HarshalAndhale9657) 5. The registration flow and the chatbot were written mainly by ThatAnacondaGuy; Mohit Mulik worked on layout, navbar, gallery and domain graphics; Harshal Andhale contributed UI polish and speaker content.

## What the site contains

A single-page Next.js site built from section components in `src/components/blocks/`:

- Hero with an interactive 3D cube, countdown timer, and stat counters
- About, event timeline, tracks and problem statements, prize podium
- Speakers, sponsors, organising team, college leadership, venue, FAQ, gallery, trailer video
- **Registration form** (`/register`): multi-step, individual or team (max team size 4 in `site-config.ts`), submits to a Google Apps Script endpoint; it also calls `/api/send-email`, which has no route in this repository
- **Cube Concierge**: a chat widget that answers event questions with an offline, client-side intent matcher (regex and fuzzy matching over a fixed set of intents; no network call at the current tip)
- SEO files: `robots.ts`, `sitemap.ts`, a dynamic Open Graph image route (`/api/og`)

All event details (dates, FAQs, speakers, prizes, etc.) live in `src/content/*.ts`; edit those files rather than the components.

Also present: Razorpay order/verification and Google Sheets server actions in `src/app/actions/register.ts`. The registration form in the current code does not call them, so treat them as unused.

## Stack

Next.js 16 (App Router), React 19, TypeScript, Tailwind CSS 4, GSAP, Motion, Lenis (smooth scroll), Embla Carousel, Zod, `googleapis`, `razorpay`.

## Run locally

```bash
git clone https://github.com/HarshalAndhale9657/Hack-The-Cube.git
cd Hack-The-Cube
npm install
npm run dev        # http://localhost:3000 (also watches and rebuilds Tailwind CSS)
npm run build      # builds Tailwind CSS, then next build
npm start
```

### Environment variables (only for the unused payment/Sheets server actions)

| Variable | Purpose |
|---|---|
| `RAZORPAY_KEY_ID`, `RAZORPAY_KEY_SECRET` | Razorpay order creation and signature check |
| `GOOGLE_CLIENT_EMAIL`, `GOOGLE_PRIVATE_KEY`, `GOOGLE_SHEET_ID` | Google Sheets writes |

The site itself renders without any environment variables.

## Repository notes

- The repository is about 31 MB, almost all of it media in `public/` (a 14 MB trailer video, gallery photos including original `.HEIC` files). No build output is committed.
- `test*.mjs` and `scroll-*.png` in the root are Playwright scripts and screenshots from layout testing.
- `AGENTS.md` / `CLAUDE.md` are instructions for AI coding assistants.

## Licence

No licence file is included in this repository.
