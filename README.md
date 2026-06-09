# Wilson Consulting — Portfolio

Live at [riccowilson.com](https://riccowilson.com).

Personal consulting portfolio for Ricco Wilson — AI automation for retail supply chain operations.

## Stack
- Next.js 16 (App Router)
- Tailwind CSS v4
- Geist Sans (geist npm package)
- lucide-react icons
- @vercel/analytics
- @next/mdx (scaffold only — no /blog route in v1)
- Vercel (hosting, CDN, analytics, free Hobby tier)

## Local Development
```bash
npm install
npm run dev
# → http://localhost:3000
```

## Deploy
Pushes to `main` deploy to production on Vercel automatically.
Pull requests get preview deploys.

## Pages
- `/` — Home (hero, logo strip, services teaser, case studies teaser, technical leaders section)
- `/services` — One primary service: AI automation for retail supply chain
- `/portfolio` — Case study index (Eileen Fisher, Spanx, Home Depot, Royal Oaks)
- `/portfolio/[slug]` — Per-case-study detail pages
- `/about` — About Ricco

## Contact
Book a call: [calendly.com/ricco-wilson](https://calendly.com/ricco-wilson)
