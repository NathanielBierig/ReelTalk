# Reel Talk

### 🎬 [**Play now →**](https://reeltalk.netanelbie.workers.dev)

No account, no install, no setup. Open the link on a TV or laptop, scan the QR code with your phone, play.

---

<p align="center">
  <img src="docs/hero.jpg" alt="Reel Talk: your friends' reels are the cards" width="100%">
</p>

<p align="center">
  <img alt="Cloudflare Workers" src="https://img.shields.io/badge/Cloudflare%20Workers-Durable%20Objects-C2185B?labelColor=1B0A24">
  <img alt="React + TypeScript" src="https://img.shields.io/badge/React%20%2B%20TypeScript-Vite-7B2AB0?labelColor=1B0A24">
  <img alt="3 to 12 players" src="https://img.shields.io/badge/players-3%20to%2012-FA7E1E?labelColor=1B0A24">
</p>

**Reel Talk** is a party game: Cards Against Humanity meets Jackbox, and the black card is a friend's Instagram reel. A reel plays, everyone writes the funniest take on it, and **the person who sent the reel judges**. The crowd votes for a bonus point. Most points after the last reel wins.

No app, no account. Open the link, scan the QR code with your phone, play. You need **3 to 12 players**.

## How a round works

1. **Drop your reels.** Everyone adds a few reels that make them laugh (paste the link).
2. **A reel plays.** Everyone except its sender writes a take: type it, or add a photo.
3. **The sender judges.** They pick their favorite take. Everyone else votes at the same time, and the judge can't see the votes.
4. **Reveal.** Points land, the next reel starts, and the next person judges.

<p align="center">
  <img src="docs/phones.jpg" alt="Phone screens: home, writing a take, voting, the reveal" width="100%">
</p>

## Get your reels ready

The game is only as good as the reels. A few minutes of prep before the party makes it:

- **Saved:** bookmark reels you love in the days before. When it's time, open your Saved tab and pick from there.
- **DMs:** scroll your group chats for the reels your friends sent you. Those are usually the best ones.
- **Copy the link:** in Instagram tap **Share**, then **Copy link**, then come back and hit **Paste**.
- **Public accounts only**, and no duplicates: private or repeated reels are rejected.
- **Original audio plays best.** Reels with a licensed song may not play on the TV, but everyone can still tap **Watch the reel** to open it in Instagram.

Stuck? The home screen, the join screen, the TV lobby and every phone screen have a **?** button with these rules.

## Ways to play

| Mode | What you need | How it works |
|---|---|---|
| **Party** | A TV or laptop, plus phones | The big screen plays the reel and shows the reveals. Phones scan a QR code and act as controllers. |
| **Bus** | Phones only (bring headphones) | No screen. Each phone opens the reel in Instagram, then comes back to answer. |
| **Solo test** | One laptop | `/solo` shows the TV and 3 or 4 phones in one window, so one person can play every seat. Any tab can also take a seat with `?seat=p1`. |

<p align="center">
  <img src="docs/tv-reveal.jpg" alt="The TV reveal: the judge's pick and the crowd favorite" width="80%">
</p>

## Scoring

| Award | Points |
|---|---|
| Judge's pick | +1 |
| Crowd favorite (the take with the most votes, **4 or more players**; ties share it) | +1 |

A take can win both for +2. With 3 players only the judge's pick scores.

### Good to know

- **Your own reel:** you judge it, so you can't answer or vote on it. Nobody can vote for their own take.
- **Someone leaves:** their remaining reels are skipped. If the judge drops, the crowd favorite wins the round.
- **Host settings (in the lobby):** 1 to 5 reels each, 30 to 90 seconds to write, 20 to 45 seconds to judge.

## Under the hood

Built on Cloudflare Workers, React and TypeScript. Want to run it locally or contribute? See [DEVELOPMENT.md](DEVELOPMENT.md). What is next: [ROADMAP.md](ROADMAP.md).

---

<sub>Reel Talk is an independent project. It is not affiliated with, endorsed by or sponsored by Instagram or Meta. Reels belong to their creators and are only embedded or linked, never downloaded or re-hosted.</sub>
