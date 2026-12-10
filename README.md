# Reel Talk

**Your friends' Instagram reels are the cards. Write the funniest take. Win the room.**

### [▶ Play now: reeltalk.netanelbie.workers.dev](https://reeltalk.netanelbie.workers.dev)

No app, no account. One person opens the link and creates a room. Everyone else scans the QR code (or types the room code) on their phone.

<p align="center">
  <img src="docs/screens/tv-lobby.webp" alt="TV lobby with QR code" width="49%">
  <img src="docs/screens/tv-verdict.webp" alt="TV verdict screen" width="49%">
</p>
<p align="center">
  <img src="docs/screens/phone-answer.webp" alt="Phone: write your take" width="24%">
  <img src="docs/screens/phone-vote.webp" alt="Phone: vote your fave" width="24%">
</p>

## How it works

1. **Add reels.** Everyone drops in 3 to 5 reels (host picks). Each link is checked on submit.
2. **Write a take.** A reel plays. Everyone except the person who sent it has 30, 45 or 60 seconds to answer with text or a photo.
3. **Judge.** The person who sent the reel picks their favorite answer. Everyone else votes at the same time (the judge cannot see the votes).
4. **Score.** Judge's pick gets **+1**. Audience favorite gets **+1** (ties all get it). Both can land on the same answer.
5. **Repeat.** Rounds go round-robin so everyone judges in turn. Most points after the last reel wins.

## Rules

- **3 players minimum.** The audience bonus only turns on at 4+.
- **Judge is out of the round.** You cannot answer or vote on your own reel.
- **No voting for yourself.**
- **Duplicate reels are rejected.** Private or unavailable reels are rejected too.
- **Someone drops?** Their remaining reels are skipped. If the judge disconnects, the audience favorite wins.

## Ways to play

- **Party mode:** a TV or laptop is the stage (QR join, reel, reveals). Phones are controllers.
- **Bus mode:** phones only. Each phone opens the reel in Instagram (use headphones), then answers.
- **Solo test:** `/solo` on a laptop shows the TV plus 3 or 4 phones in one window. Any tab can also take a seat with `?seat=p1`.

## Project docs

[ROADMAP.md](ROADMAP.md) what is next | [PLAN.md](PLAN.md) MVP scope | [SPIKE.md](SPIKE.md) playback findings

---

## Develop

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

## Deploy

```bash
cd app && npm run deploy
```

Needs a Cloudflare API token (Workers edit) and `CLOUDFLARE_ACCOUNT_ID`.

## Layout

- `app/worker/game.ts` pure game rules (phases, scoring, round-robin judging)
- `app/worker/index.ts` Worker routes, reel validation, `Room` Durable Object (WebSockets + alarms)
- `app/shared/types.ts` protocol shared by server and client
- `app/src/screens/` phone screens, `Display.tsx` is the TV screen
