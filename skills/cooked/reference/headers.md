# Security headers, per stack

The score API names missing headers like this. Use these values unless the project already has its own:

| Name in `headersMissing` | Header | Value |
|---|---|---|
| Strict-Transport-Security | `Strict-Transport-Security` | `max-age=63072000; includeSubDomains` (add `; preload` only if every subdomain is HTTPS) |
| Clickjacking protection | `Content-Security-Policy` `frame-ancestors` | `frame-ancestors 'none'` (or `'self'` if the app frames itself). Older browsers: `X-Frame-Options: DENY` |
| X-Content-Type-Options | `X-Content-Type-Options` | `nosniff` |
| Referrer-Policy | `Referrer-Policy` | `strict-origin-when-cross-origin` |
| Permissions-Policy | `Permissions-Policy` | `camera=(), microphone=(), geolocation=(), payment=()` (drop any feature the app uses) |
| Content-Security-Policy | `Content-Security-Policy` | start from `default-src 'self'; img-src 'self' data: https:; object-src 'none'; base-uri 'self'; frame-ancestors 'none'` and add the origins the app really loads (analytics, Stripe, fonts) |

Ship CSP as `Content-Security-Policy-Report-Only` first, open the site, fix what the console reports, then switch to enforcing.

Plain HTTP that does not redirect to HTTPS is fixed at the host (Vercel, Netlify and Cloudflare Pages do it by default; on Cloudflare turn on "Always Use HTTPS").

## Next.js (`next.config.js` / `.ts`)

```js
const securityHeaders = [
  { key: 'Strict-Transport-Security', value: 'max-age=63072000; includeSubDomains' },
  { key: 'X-Content-Type-Options', value: 'nosniff' },
  { key: 'Referrer-Policy', value: 'strict-origin-when-cross-origin' },
  { key: 'Permissions-Policy', value: 'camera=(), microphone=(), geolocation=(), payment=()' },
  { key: 'Content-Security-Policy', value: "frame-ancestors 'none'" }
];
module.exports = {
  async headers() {
    return [{ source: '/:path*', headers: securityHeaders }];
  }
};
```

Merge into the existing config object; keep whatever `headers()` already returns.

## SvelteKit (`src/hooks.server.ts`)

```ts
import type { Handle } from '@sveltejs/kit';

export const handle: Handle = async ({ event, resolve }) => {
  const response = await resolve(event);
  response.headers.set('Strict-Transport-Security', 'max-age=63072000; includeSubDomains');
  response.headers.set('X-Content-Type-Options', 'nosniff');
  response.headers.set('Referrer-Policy', 'strict-origin-when-cross-origin');
  response.headers.set('Permissions-Policy', 'camera=(), microphone=(), geolocation=(), payment=()');
  response.headers.set('Content-Security-Policy', "frame-ancestors 'none'");
  return response;
};
```

If a `handle` already exists, add the lines inside it or combine with `sequence()`.

## Vercel, any framework (`vercel.json`)

```json
{
  "headers": [
    {
      "source": "/(.*)",
      "headers": [
        { "key": "Strict-Transport-Security", "value": "max-age=63072000; includeSubDomains" },
        { "key": "X-Content-Type-Options", "value": "nosniff" },
        { "key": "Referrer-Policy", "value": "strict-origin-when-cross-origin" },
        { "key": "Permissions-Policy", "value": "camera=(), microphone=(), geolocation=(), payment=()" },
        { "key": "Content-Security-Policy", "value": "frame-ancestors 'none'" }
      ]
    }
  ]
}
```

## Netlify and Cloudflare Pages (`_headers` in the publish folder, e.g. `public/_headers`)

```text
/*
  Strict-Transport-Security: max-age=63072000; includeSubDomains
  X-Content-Type-Options: nosniff
  Referrer-Policy: strict-origin-when-cross-origin
  Permissions-Policy: camera=(), microphone=(), geolocation=(), payment=()
  Content-Security-Policy: frame-ancestors 'none'
```

## Express (`helmet`)

```js
import helmet from 'helmet';
app.use(helmet({ contentSecurityPolicy: { directives: { frameAncestors: ["'none'"] } } }));
```

`helmet` sets the rest with sensible defaults. Check that `app.use(helmet(...))` runs before the routes.

## Nuxt (`nuxt.config.ts`)

```ts
export default defineNuxtConfig({
  routeRules: {
    '/**': {
      headers: {
        'Strict-Transport-Security': 'max-age=63072000; includeSubDomains',
        'X-Content-Type-Options': 'nosniff',
        'Referrer-Policy': 'strict-origin-when-cross-origin',
        'Permissions-Policy': 'camera=(), microphone=(), geolocation=(), payment=()',
        'Content-Security-Policy': "frame-ancestors 'none'"
      }
    }
  }
});
```

## Check it worked

```bash
curl -sI https://<domain> | grep -iE "strict-transport|content-security|x-content-type|referrer-policy|permissions-policy|x-frame"
```

Then re-run the score with `?fresh=1` (it allows one fresh scan per domain every 5 minutes).
