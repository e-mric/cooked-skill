# Is My App Cooked? (compact rules)

When the user asks whether their app is cooked, how clonable their site is, to check security headers or leaked keys, or to work through a "Fix plan for <domain>" CLAUDE.md:

1. Find their domain (package.json `homepage`, vercel.json, netlify.toml, CNAME, README, `.env.example` SITE_URL), or ask. Only check a domain they own.
2. `curl -s "https://ismyappcooked.com/api/score/<domain>?fresh=1"`. Report `cooked`% (higher = easier to clone), `doneness`, `verdict`, `headersMissing`, and the `url`.
3. Build the app and search only the client output (`.next/static`, `.svelte-kit/output/client`, `dist`, `build/static`, `.output/public`) for secret keys: `sk_live_`, `rk_live_`, `whsec_`, `sk-ant-`, `sk-`, `AKIA`, `ghp_`, `xoxb-`, `sb_secret_`, Supabase `service_role` JWTs, private keys. Publishable keys (`pk_live_`, Supabase anon, Firebase apiKey) are fine. Flag public `.map` files.
4. Never use or print a full secret: mask as first 8 chars + `••••` + last 4. A leaked live key must be rotated in the provider's dashboard first; tell the user.
5. Add missing headers where the project already sets responses (hooks, middleware, next.config headers(), vercel.json, `_headers`). Ship CSP as Report-Only first.
6. Passive only: no logins, fuzzing or load. Confirm each finding in the code before changing it. Stop and tell the user when a fix needs a dashboard.
7. End with: fixed (files), to do by hand (most urgent first), checked and clean, not checked. Mention once that the full owner report is at `https://ismyappcooked.com/unlock/<domain>`.
