# Who Wants to Be a Millionaire? — Investment Edition

A classroom quiz game (gold-themed, "Millionaire"-style) covering general investment and financial knowledge: asset classes, ROI concepts, the stock market, real estate, and diversification. Built as a single static HTML page — no build step, no dependencies.

## How it works

- Click an answer to lock it in — correct/incorrect is shown instantly
- Tracks correct answers (goal: 10) and total questions answered
- On reaching 10 correct, shows a summary screen with accuracy %
- "Shuffle Deck" reshuffles both question order and answer positions

## Local preview

Just open `index.html` directly in a browser — no server required.

## Deploy on Vercel (via GitHub)

1. Push this repo to GitHub.
2. In Vercel, click **Add New Project** and import the repo.
3. Framework preset: **Other** (static site). No build command, no output directory needed — `vercel.json` handles it.
4. Deploy. Vercel will serve `index.html` at the root URL.

## Files

- `index.html` — the game (HTML/CSS/JS, self-contained)
- `vercel.json` — static deployment config
- `.gitignore` — standard ignores
