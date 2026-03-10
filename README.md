# Mentora Edutors

**Structured Home Learning for Classes 6–12**

A production-ready marketing homepage for Mentora Edutors — a personalised home tutoring platform offering school learning (Class 6–12) and competitive exam preparation (JEE, NEET, CUET).

---

## Tech Stack

- **Framework:** Next.js 14 (App Router)
- **Language:** TypeScript
- **Styling:** Global CSS with CSS custom properties
- **Fonts:** Cormorant Garamond + DM Sans (Google Fonts)
- **Deployment:** Vercel

---

## Getting Started

```bash
# Install dependencies
npm install

# Run development server
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

---

## Project Structure

```
mentora-edutors/
├── app/
│   ├── layout.tsx        # Root layout — metadata, fonts
│   ├── page.tsx          # Homepage — assembles all sections
│   └── globals.css       # Design tokens & all styles
├── components/
│   ├── Navbar.tsx        # Fixed nav with scroll & active state
│   ├── Hero.tsx          # Hero section with session card visual
│   ├── HowItWorks.tsx    # 4-step process section
│   ├── Programs.tsx      # Program cards (School / Competitive / Home)
│   ├── Trust.tsx         # Trust pillars grid
│   ├── EdutorCTA.tsx     # Edutor recruitment banner
│   └── Footer.tsx        # Footer with links
├── public/
│   └── logo.jpeg         # Mentora logo
├── .gitignore
├── vercel.json
├── next.config.js
├── tsconfig.json
└── package.json
```

---

## Deploy on Vercel

[![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new)

1. Push this repo to GitHub
2. Go to [vercel.com](https://vercel.com) → **New Project**
3. Import your GitHub repository
4. Click **Deploy** — Vercel auto-detects Next.js, no configuration needed

---

## Pages Included

- ✅ Homepage (parent-facing)

## Coming Soon

- Dashboard (parent)
- Dashboard (edutor)
- Login / Auth
- Program booking flow
