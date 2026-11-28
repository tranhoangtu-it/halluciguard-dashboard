# halluciguard-dashboard

[![React 18](https://img.shields.io/badge/React-18-61DAFB?style=flat-square&logo=react&logoColor=black)](https://react.dev/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-CDN-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)](https://tailwindcss.com/)
[![Supabase](https://img.shields.io/badge/Supabase-Auth_&_DB-3ECF8E?style=flat-square&logo=supabase&logoColor=white)](https://supabase.com/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg?style=flat-square)](./LICENSE)

Zero-build web console for managing HalluciGuard API access, including Supabase user authentication, hashed API key lifecycle management, monthly quota tracking, and live Python code hallucination validation requests.

<p align="center">
  <img src="assets/quickstart-demo.svg" alt="HalluciGuard Dashboard Quickstart" width="820">
</p>

One-line local launch:

```bash
git clone https://github.com/tranhoangtu-it/halluciguard-dashboard.git && cd halluciguard-dashboard && npx --yes serve .
```

## Features

- **User Authentication** — Email/password sign-up and sign-in powered by `@supabase/supabase-js` v2 sessions.
- **Hashed API Key Management** — Generates `hg_live_*` tokens client-side, stores SHA-256 digests (`key_hash`) and display prefixes (`key_prefix`) in Supabase `api_keys`, reveals keys once at creation, and supports instant revocation.
- **Plan & Usage Tracking** — Reads `usage_monthly` counts against plan quotas across Free (`1,000` req/mo, `20/min`, `3` keys), Pro (`50,000` req/mo, `200/min`, `10` keys), and Enterprise (`Unlimited`, `2,000/min`, `Unlimited` keys).
- **Live Playground** — Sends test payloads to the HalluciGuard validation endpoint (`POST /api/v1/validate/code`) directly from the browser using your active or demo key.

## Architecture

```mermaid
flowchart LR
  User["Developer Browser (React 18 + Tailwind SPA)"] --> Auth["Supabase Auth & Session"]
  User --> Keys["Supabase Tables (api_keys / usage_monthly)"]
  User -->|"POST /api/v1/validate/code (X-API-Key)"| API["HalluciGuard API Backend (halluciguard-api)"]
  Vercel["Vercel Rewrites (vercel.json)"] --> User
```

## Project Structure

```text
halluciguard-dashboard/
├── index.html                  # Single-file React 18 + Tailwind + Supabase UI
├── vercel.json                 # SPA catch-all rewrite configuration
├── LICENSE
└── README.md
```

## Quick Start

### Run Locally

Because `halluciguard-dashboard` uses ESM/UMD browser dependencies without a bundler step, any static file server works:

```bash
git clone https://github.com/tranhoangtu-it/halluciguard-dashboard.git
cd halluciguard-dashboard
python -m http.server 3000
```

Then open `http://localhost:3000` in your browser. (Point `SUPABASE_URL`, `SUPABASE_ANON_KEY`, and `API_BASE` inside `index.html` to your own Supabase project and [halluciguard-api](https://github.com/tranhoangtu-it/halluciguard-api) deployment when self-hosting.)

### Deploy on Vercel

`vercel.json` is preconfigured to rewrite routes cleanly to `/index.html`:

```bash
npx vercel --prod
```

## License

See [LICENSE](./LICENSE) for details.
