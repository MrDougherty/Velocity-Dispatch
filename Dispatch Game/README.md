# VTP Dispatch — Dispatcher Training Game

A browser-based training game that simulates a ServiceTitan-style dispatch board for **plumbing, sewer, and drain** calls. Dispatchers race a 3-minute shift to get the **right call to the right technician** and **convert the most dollars**.

There is nothing to install — every file is a self-contained web page that runs in the browser.

## Files

| File | What it is |
|---|---|
| `index.html` | Landing page (Play / Standings). This is what the site root opens. |
| `VTP_Dispatch_Trainer.html` | The game. |
| `VTP_Dispatch_Standings.html` | Leaderboard + technician sales, with Export/Import. |
| `VTP_Dispatch_Scoring_Guide.md` | How scoring, call grading, and technicians work (every value exposed). |
| `VTP_Dispatch_Launch_Guide.md` | Step-by-step hosting options. |
| `favicon.svg`, `.nojekyll` | Site icon and a flag that tells GitHub Pages to serve files as-is. |

## How to play

Open `index.html` (or the game directly). Click a call on the right, then click a technician lane on the left to stack the job. Stack up to 3 per tech; jobs that haven't started can be moved or unassigned. Send Level 1 work to your strongest available tech; feed your top techs when it's all small jobs. The shift ends at 3 minutes or 3 strikes.

## Hosting on GitHub Pages

1. Upload all files in this folder to the repository (keep them together).
2. **Settings → Pages → Source: Deploy from a branch → Branch: `main` / root → Save.**
3. Your site appears at `https://<your-username>.github.io/<repo-name>/`.
4. To update, upload changed files the same way.

Full options (shared drive, Netlify, Azure) are in `VTP_Dispatch_Launch_Guide.md`.

## Scores

Scores are saved in each player's browser (local storage), so they do **not** sync between people automatically. Use **Export / Import** on the Standings page to maintain one shared board. A fully automatic shared leaderboard (e.g., via a SharePoint list + Power Automate, or a Google Sheet) is an optional add-on.

## Brand / ownership

Internal training tool for Velocity Trade Partners and its portfolio brands.
