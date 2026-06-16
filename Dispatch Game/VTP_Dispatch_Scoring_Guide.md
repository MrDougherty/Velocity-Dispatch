# VTP Dispatch — Scoring & Logic Reference

A complete breakdown of how the game models **technicians**, **call grading**, and **points**, with every constant exposed so you can tune them. This reflects the current build (after the bottom-tech mismatch fix).

---

## 1. Technicians (the Batting Order)

Each game randomly draws **6 techs** from a pool of 10 names. Every tech gets randomized stats, so the lineup is different each shift.

| Stat | How it's set | Range |
|---|---|---|
| Average Ticket | random | **$280 – $920** |
| Closing Rate | random | **38% – 86%** |
| Zone | random | North / South / East / West / Central |

**Batting Order rank** is computed from those two stats, normalized across the 6 techs (min–max), then weighted:

```
boScore = 0.90 × normalized(Average Ticket) + 0.10 × normalized(Closing Rate)
rank 1 = highest boScore
```

So Average Ticket drives 90% of the order and Closing Rate the last 10% — and because it's normalized within the current 6, the order reshuffles every game.

### Strength tiers (used for matching)
With 6 techs, `tierTop = round(6/3) = 2`:

| Tier | Ranks |
|---|---|
| **top** | 1–2 |
| **mid** | 3–4 |
| **low** | 5–6 |

### Closing Power (how much a tech books on a job)
Stronger techs close **more dollars on any call**:

```
closePower = 0.60 + 0.40 × ( (N − rank) / (N − 1) )        // rank 1 = 1.00 ... rank 6 = 0.60
cp         = closePower × ( 0.85 + 0.15 × closingRate/100 )
booked     = round( callValue × cp )
```

Example on the same $1,000 call: rank 1 books ≈ **$955**, rank 6 books ≈ **$573**. This is what makes "feed your top guys" pay off even on low-value work.

---

## 2. Call Grading (from the VTP Call Grader)

Every call is graded from four intake answers. Each answer carries points; they sum, get floored at 1, and run through a fixed curve to a **grade of 2–10**.

### Inputs & point values

**Home age**
| Answer | Pts |
|---|---|
| 1–10 yrs | 0 |
| 11–20 yrs | 1 |
| 21–30 yrs | 2 |
| 31–40 yrs | 3 |
| 40+ yrs | 4 |

**Authorization:** Authorized **+2** · Remote OK **+1** · Not authorized **−1**

**Customer:** New Residential **+2** · Existing Residential **+1** · Commercial **−1** · Landlord/Tenant **−2**

**Problem / issue (grader weight `pts`, call category, baseline ticket `rev`)**
| Problem | pts | Category | rev ($) | Pinned level |
|---|---|---|---|---|
| Mainline Clog – Multiple Drains | 3 | drain | 1,650 | **L1 (always)** |
| Hydro-Jetting – Grease/Roots | 3 | drain | 1,500 | — |
| Sewer Camera & Locate | 2 | drain | 560 | — |
| Toilet Stoppage / Pulled Toilet | 2 | drain | 480 | — |
| Kitchen Clog | 2 | drain | 460 | — |
| Laundry / Floor Drain Backup | 2 | drain | 520 | — |
| Secondary / Single Drain Clog | 2 | drain | 430 | — |
| Active Leak / Low Water Pressure | 2 | plumb | 1,450 | **L1 (always)** |
| Water Heater / No Hot Water | 1 | plumb | 1,900 | — |
| RO System / Water Softener | 1 | plumb | 1,500 | — |
| Gas Line | −1 | plumb | 520 | **L3 (always)** |
| Fixture / Faucet | 0 | plumb | 340 | **L3 (always)** |
| Health & Safety Inspection | 0 | plumb | 200 | **L3 (always)** |
| Estimate ONLY / No Issue | 0 | plumb | 150 | **L3 (always)** |

Call mix is biased **~60% drain / 40% plumbing** (`DRAIN_SHARE = 0.6`).

### Grade curve & level bands
```
total  = homeAge + auth + problem + customer
grade  = ADJUST_MAP[ max(1, total) ]
ADJUST_MAP = {1:2, 2:3, 3:4, 4:5, 5:6, 6:7, 7:8, 8:8, 9:9, 10:10, 11:10}
```
| Grade | Level | Priority | Dispatch guidance |
|---|---|---|---|
| 7–10 | **Level 1** | Urgent | Top techs only |
| 4–6 | **Level 2** | Medium | Proven mid-tier |
| 2–3 | **Level 3** | Standard | Newest / developing |

### Pinned levels (override the curve)
- **Mainline Clog** and **Active Leak** → always **Level 1** (grade forced to 8–10).
- **Gas Line, Fixture/Faucet, Health & Safety, Estimate Only** → always **Level 3** (grade forced to 2–3).
- All other calls follow the computed grade.

### Ticket value (the hidden $ used by the economy)
```
value = round( rev × ( 0.55 + (grade − 2)/8 × 1.15 ) × random(0.85, 1.20) / 5 ) × 5
```
- **Big-dig conversion:** a Mainline (L1) has a 40% chance to convert to a sewer-line replacement → value × **2.6–4.2** and a "SEWER?" tag.
- **Premier:** 30% of non-bigDig L1 calls flag as a premium lead (decays faster).

### Patience (time before a call expires from the queue)
| Level | Base patience |
|---|---|
| L1 | 19–26 s |
| L2 | 28–40 s |
| L3 | 36–52 s |
Modifiers: × `decayMult` (difficulty) · premier/bigDig × 0.72 · callback 16–22 s · unauthorized × 0.9.

---

## 3. The Point System

Scoring is **realized when a job starts on a tech** (not at assignment) — that's what lets you freely move or unassign a queued job before it begins.

### Step 1 — Allocation multiplier (the heart of it)
Match the call's **Level** to the tech's **strength tier** (this is the part that was just fixed — it's now absolute, not relative to the tiny live queue):

| Call | top tech | mid tech | low tech |
|---|---|---|---|
| **L1** | **1.35** | 1.05 | 0.80 |
| **L2** | 1.00 | **1.30** | 1.10 |
| **L3** | 0.85 | 1.10 | **1.30** |

Then two real-world **waivers**:
- **Feed your top guys:** a **top** tech on an L2/L3 call is only penalized (`tieup`) if a *higher-level* call is actually waiting in the queue. If it's all low work, the multiplier is lifted to **≥1.15** (feeding your closer is correct).
- **Best available:** a **non-top** tech on an **L1** is only penalized (`underuse`) if a *stronger* tech had an open slot. If every stronger tech is busy/away, it's lifted to **≥1.18** (you sent your best available).

Outcome bands: **≥1.18 = great/perfect**, **0.95–1.17 = good**, **< 0.95 = mismatch**.

### Step 2 — Other multipliers & bonuses
- **Speed** (snapshotted when you grab the call, based on remaining patience): fresh **1.2** → **1.05** → **0.9** → near-expiry **0.72**.
- **Geography** (only L2/L3 calls): same zone → small bonus `+value×0.03`; opposite zone → `−value×0.05` and speed ×0.93. Level 1 ignores the map.
- **Callback / angry customer:** to a rank 1–4 tech → **+120** flat & handled; to rank 5–6 → allocation ×0.7 (penalty).
- **Combo:** +1 per good/great dispatch (caps at **×6**), resets to ×1 on a mismatch.

### Step 3 — Final points
```
coreScore = (value / 100) × cp × allocMult × speed
flatBonus = zoneAdj/10 + callbackBonus
points    = round( coreScore × combo + flatBonus )
```
`cp` (closing power) appears in both **points** and **booked revenue**, so a stronger tech is worth more on every job — but the allocation multiplier still rewards putting the *right* tech on the *right* level.

### Booked revenue vs. score
- **Points** = the leaderboard score (formula above).
- **Booked** = `value × cp` → feeds **Win-the-Day** and the **technician sales** totals. These are separate from points.
- **Zero-dollar ticket** is flagged when `allocMult < 0.78` (a genuinely poor match).

### Job duration
```
length = round( random(7000,10500) + LEVEL_RANK × 3500 ) ms
LEVEL_RANK = { L3:0, L2:1, L1:2 }
```
≈ 7–10.5 s (L3), 10.5–14 s (L2), 14–17.5 s (L1). Stacks run top → next, **highest value first**.

---

## 4. Shift Structure

- **Length:** 3 minutes (180 s) hard cap; or **3 strikes** ends it early.
- **Strikes:** an expired **Level 1 / premier / big-dig** call, an ignored **callback**, or an **overflowing board** (queue > 8).
- **Win-the-Day:** hit the daily booked-revenue goal → **+500 + day×100** bonus, goal grows ×1.18, difficulty ramps.

### Difficulty presets
| | Spawn base→min (ms) | Decay × | Disrupt every | Flood chance | Win-the-Day base |
|---|---|---|---|---|---|
| Rookie | 4200 → 2100 | 1.55 | 24 s | 18% | $12,000 |
| Pro | 3200 → 1450 | 1.00 | 17 s | 26% | $16,000 |
| Master | 2400 → 1050 | 0.72 | 12 s | 34% | $20,000 |

### End-of-shift letter grade
```
perfectRate = perfectDispatches / dispatched
burnRate    = misallocations / dispatched
captured    = booked / (totalPotential + missedRevenue)

s = perfectRate×55 − burnRate×40 − expired×4 + captured×40 + (day−1)×6 − zeroDollar×2

A ≥ 70 · B ≥ 52 · C ≥ 36 · D ≥ 20 · F < 20
```

---

## Quick tuning map
- **Tech spread:** Average Ticket range, Closing range, and the 90/10 batting weight (Section 1).
- **What counts as Level 1/2/3:** grader point values, ADJUST_MAP, and the pinned-level list (Section 2).
- **Reward shape:** the 3×3 allocation MATRIX and the two waivers (Section 3, Step 1).
- **Pace / pressure:** patience times, job durations, and the difficulty presets (Sections 2 & 4).
