Back to the [README](README.md).

# Development

```bash
cd app && npm install
npm run build          # app + inlined assets + worker typecheck
npm run dev:worker     # http://localhost:8787 (Durable Objects run locally; runs from the repo root)
```

## Test before a playtest

```bash
cd app && npm run e2e  # Playwright: full party + bus games, refresh, leaver, late joiner
```

Screenshots of every phase land in `app/e2e-screens/`. First time on a new machine: `npx playwright install chromium`.
Reels in tests are fake (`E2Etest…` codes, only accepted when the local server runs with `E2E_FAKE_REELS=1`), so real Instagram playback still needs a human check.

## Icons

The tab icon, iOS home-screen icon, web manifest and share image all come from one logo mark. To regenerate the icons after changing it:

```bash
cd app && node scripts/make-icons.mjs
```

## Deploy

Pushing to `main` deploys automatically (Cloudflare's GitHub build runs `npx wrangler deploy` from the repo root). To deploy by hand:

```bash
cd app && npm run deploy
```

That needs a Cloudflare API token (Workers edit) and `CLOUDFLARE_ACCOUNT_ID`.

## How it's built

- **Server:** one Cloudflare Worker and one Durable Object (SQLite) per room. WebSockets with hibernation. The server owns the phase, timers and scores.
- **Client:** Vite, React, Tailwind, shadcn/ui, Motion.
- **Reels:** checked server-side with Instagram's tokenless oEmbed and embed page, then cached.
- **Assets:** the built frontend is inlined into the Worker script (`app/scripts/bundle-assets.mjs`), so one deploy ships everything.

```
app/worker/game.ts     pure game rules (phases, scoring, round-robin judging)
app/worker/index.ts    Worker routes, reel validation, Room Durable Object
app/shared/types.ts    protocol shared by server and client
app/src/screens/       phone screens; Display.tsx is the TV screen
app/src/components/    shared UI (logo, buttons, help sheet, reel card)
app/public/            icons, manifest, share image
team/                  how the AI chats and the owner hand work off (STATUS, DECISIONS, roles)
docs/                  images used in this README
```

## Project docs

- [ROADMAP.md](ROADMAP.md): what is next
- [PLAN.md](PLAN.md): MVP scope and rules
- [SPIKE.md](SPIKE.md): the reel-playback findings that shaped the design
- [team/STATUS.md](team/STATUS.md): where things stand right now
