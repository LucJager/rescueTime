# RescueTime Dashboard

A personal dashboard built on the RescueTime API, to read productivity data faster than in the official UI.

## What it shows

- **Overview:** productivity pulse gauge and trend, hourly heatmap, time by category, stat cards with sparklines, streak badge
- **Daily:** one row per day with a timeline of the day
- **Activities:** time per activity

## How it works

- Next.js 16 (App Router), React 19, Tailwind CSS 4, TypeScript
- The RescueTime API key never reaches the browser: the client calls a Next.js route (`/api/rescuetime/[...path]`) that proxies requests server-side
- The whole app sits behind a password. Login sets an HMAC-signed cookie that the middleware checks on every request

## Run locally

```bash
pnpm install
pnpm dev
```

Environment variables:

| Variable | Purpose |
|---|---|
| `RESCUETIME_API_KEY` | Your RescueTime API key |
| `AUTH_PASSWORD` | Password asked on the login page |
| `AUTH_SECRET` | Secret used to sign the session cookie |

## Related

[rescuetime-daily-report](https://github.com/LucJager/rescuetime-daily-report) sends the same data as a daily email.
