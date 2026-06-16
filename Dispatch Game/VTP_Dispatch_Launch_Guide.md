# VTP Dispatch — How to Launch It for Your Team

The game is a **single self-contained web page**. There is no server to install — it runs entirely inside the player's browser (Edge, Chrome, etc.). That makes it easy to share, but it also means one important thing about **scores** (read the "About scores" section first).

There are two files:
- `VTP_Dispatch_Trainer.html` — the game.
- `VTP_Dispatch_Standings.html` — the leaderboard / technician-sales page.

Keep them **together in the same folder** so the links between them work.

---

## About scores (read this first — it affects every option)

Browsers save the leaderboard in something called **local storage**, which lives **inside each person's browser on their own computer**. It is *not* a file in the shared folder, and it does **not** sync between people automatically — no matter how you host the game.

So you have two realistic models:

- **Per-person practice (zero setup):** everyone has their own scores and tech-sales history on their own machine. Great for individual training and self-competition.
- **One shared board (manual, built in):** on the **Standings page**, use **⬇ Export** to save `VTP_Dispatch_Scores.json` into the shared folder after playing, and **⬆ Import** on another machine to merge it in. This is the no-extra-tools way to keep a single team board.
- **Fully automatic shared board (needs a small backend):** see "Phase 2" at the bottom. This is the only way scores sync live across everyone, and it's an add-on we can build later.

---

## Option 1 — Shared drive (fastest, works today, zero setup)

**Best if:** you just want your team playing this week with no IT involvement.

1. Copy **both** HTML files into a folder on your shared drive (e.g., `…/Training/VTP Dispatch/`).
2. Tell the team to open the folder and **double-click `VTP_Dispatch_Trainer.html`**. It opens in their default browser and plays immediately.
3. (Optional) Have them right-click the file → **Open with → Microsoft Edge** if double-click does something unexpected, and they can pin it or bookmark it.

**Pros:** Instant. Uses what you already have. No accounts, no hosting.
**Cons:** People reach it by opening a file, not clicking a link. Scores are per-machine (use Export/Import for a shared board). Some locked-down setups warn before opening downloaded HTML — opening from a trusted network location is normally fine.

> Tip: also drop a shortcut to `VTP_Dispatch_Trainer.html` on the desktop of any shared/kiosk computer for one-click access.

---

## Option 2 — A real clickable link (recommended, ~10–15 minutes)

This gives you a normal web address (`https://…`) anyone can click from any device. Two easy routes:

### 2A. Netlify Drop — the absolute easiest
1. Put your two HTML files (and the `VTP_Dispatch_Scores.json` if you have one) into a single folder on your computer.
2. Go to **https://app.netlify.com/drop** in your browser.
3. **Drag that folder** onto the page. Wait ~20 seconds.
4. Netlify gives you a live link like `https://random-name-1234.netlify.app/VTP_Dispatch_Trainer.html`. Share it.
5. (Optional) Create a free Netlify account to rename the site to something like `vtp-dispatch.netlify.app` and to re-deploy updates by dragging a new folder.

**Pros:** Fastest "real link." No coding.
**Cons:** The link is public to anyone who has it (no login wall on the free tier). Fine for an internal training game with no sensitive data; don't post the link publicly.

### 2B. GitHub Pages — free and durable
1. Create a free account at **https://github.com**.
2. Click **New repository** → name it `vtp-dispatch` → set it to **Public** → **Create**.
3. On the repo page, **Add file → Upload files** → drag in both HTML files → **Commit changes**.
4. Go to **Settings → Pages** → under "Build and deployment," set **Source: Deploy from a branch**, **Branch: main**, folder **/(root)** → **Save**.
5. After a minute, your link appears at the top of the Pages settings: `https://YOURNAME.github.io/vtp-dispatch/VTP_Dispatch_Trainer.html`.
6. To update later, upload new files the same way (step 3).

**Pros:** Free, stable, easy to update.
**Cons:** Public repo = the files are viewable. No sensitive data here, so usually fine.

---

## Option 3 — Microsoft-native & private (Azure Static Web Apps)

**Best if:** you want it inside your Microsoft tenant and restricted to staff sign-in.

This keeps everything in Microsoft and can require an Entra (Microsoft 365) login to view.
1. Sign in to **https://portal.azure.com** with your work account (you likely already have access via M365).
2. **Create a resource → Static Web App** → choose the **Free** plan.
3. For deployment source, pick **Other** (so you don't need GitHub), create the app, then use the **"Manage deployment token"** + the free **SWA CLI** (`npm install -g @azure/static-web-apps-cli`, then `swa deploy ./folder --deployment-token <token>`) to upload your folder. (If you prefer no command line, use the GitHub option in the wizard instead and let it deploy from a repo.)
4. Once deployed you get an `https://….azurestaticapps.net` URL.
5. (Optional, recommended) In the app's **Authentication / Role management**, require Entra ID sign-in so only your organization can open it.

**Pros:** Microsoft-native, free tier, can be locked to your org.
**Cons:** A few more steps; the command-line deploy is the only fully "no-GitHub" path.

> Note about SharePoint/Teams: dropping the `.html` straight into a SharePoint library or Teams "Files" tab generally **downloads** the file instead of running it (Microsoft blocks rendering custom HTML there for security). So SharePoint is great for *storing/sharing the file* (Option 1 style), but **not** for running it as a live web page. Use Option 2 or 3 for a clickable, running link.

---

## My recommendation

- **This week:** Option 1 (shared drive). It's done in 5 minutes and your team can start training.
- **For a clean link people can bookmark:** add Option 2A (Netlify Drop) — 10 minutes, and you get `https://vtp-dispatch.netlify.app`.
- **If IT wants it private and Microsoft-hosted:** Option 3 (Azure Static Web Apps with org sign-in).

In every case, use the Standings page **Export/Import** to maintain one shared leaderboard until/unless we add automatic sync.

---

## Phase 2 (optional) — a real, automatic shared leaderboard

If you want scores to sync live across everyone with no exporting, the game needs to send each result to a tiny online "inbox" and read them back. Two good, low-effort backends:

- **Microsoft-native:** a **Power Automate** flow with an HTTP trigger that writes each score to a **SharePoint list** (or a row in an Excel file on the shared drive), plus a second flow to read them. Stays entirely in your M365 tenant.
- **Simplest overall:** a free **Google Apps Script web app** (a single URL the game posts scores to and reads from) backed by a Google Sheet.

Either is something I can wire into the game for you. You'd create the SharePoint list (or Sheet) and paste me the URL/connection details, and I'll connect the game's leaderboard to it. Just say the word and tell me which ecosystem you prefer.
