# DOBERMAN

Multimodal deepfake and scam detection. DOBERMAN checks images, video, audio and text for signs of manipulation, and explains what it found, why, and how confident it is.

**Live:** https://doberman-kappa.vercel.app · **Status:** built, being upgraded · Final-year project, BSc Cyber Security

## Modules

| Module | What it does |
|---|---|
| **Eyes** | Deepfake and synthetic-media detection for images and video |
| **Voice** | Voice-clone and scam-call analysis for audio |
| **Text** and **Scam links** | AI-generated text signals and phishing-link analysis |
| **Nose** | IoT and network vulnerability intelligence from CVE data |
| **Breach** | Email breach check with hashed lookups and an action plan |
| **News** | News feed with verification and a security briefing |
| **Brain** | Security analyst chat |
| **Browser extension** | Checks media from any page (`extension/`) |

## Stack

React, TypeScript and Vite · Tailwind CSS · Three.js and GSAP · Supabase (Postgres, Auth, Edge Functions) · external detection and language-model APIs, called only from edge functions so keys never reach the browser.

```
src/pages/            one page per module, plus dashboard, history and report
supabase/functions/   13 edge functions (eyes-analyze, voice-analyze, text-analyze, scam-link-analyze, ...)
supabase/migrations/  database schema
extension/            browser extension (manifest, background and content scripts)
```

## Run locally

```bash
npm install
cp .env.example .env.local   # add VITE_SUPABASE_URL and VITE_SUPABASE_ANON_KEY
npm run dev
```

`npm run build` type-checks and builds; `npm run lint` runs ESLint.

## Security review

The deployed edge functions were reviewed against the OWASP API Top 10. Six findings were logged for live confirmation: [QA portfolio, DOBERMAN code review](https://github.com/TheApeAcademy/qa-engineering-portfolio/tree/main/products/doberman).
