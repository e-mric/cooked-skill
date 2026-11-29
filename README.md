# Is My App Cooked? for your coding agent

Ask your agent "is my app cooked?" and it:

1. scores your live site with the free [Is My App Cooked?](https://ismyappcooked.com) check: how easily AI could clone it, missing security headers, how you compare with every other site scanned;
2. builds your app and looks for secret keys leaked into the code your visitors download, plus public source maps;
3. adds the missing security headers in the right place for your stack (Next.js, SvelteKit, Vercel, Netlify, Cloudflare Pages, Express, Nuxt);
4. works through a `CLAUDE.md` fix plan downloaded from a full report, one commit per item.

Passive and read-only: it never logs in, fuzzes or load-tests, and never uses or prints a key it finds (they're masked, like `sk_live_••••4f2a`).

## Install

**Claude Code**

```text
/plugin marketplace add e-mric/cooked-skill
/plugin install cooked@ismyappcooked
```

**Any other agent** (Cursor, Codex, Windsurf, Copilot, Gemini…): copy [`AGENTS.md`](AGENTS.md) into your project, or ask your agent to install [`skills/cooked/SKILL.md`](skills/cooked/SKILL.md) as a skill.

## Use

- "Is my app cooked?"
- "Check my site's security headers and fix them."
- "Did we leak any keys in the build?"
- "Work through CLAUDE.md."

## What it can't see

The free score only reads your homepage and headers. The [full report](https://ismyappcooked.com) rebuilds your page with AI, scans every public bundle, and scores your moat and business, for verified owners only.

MIT license.
