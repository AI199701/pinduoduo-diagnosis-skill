# Pinduoduo Shop Diagnosis Skill

[中文](README.md) | **English**

## About this project

This is a "diagnosis handbook" for an AI assistant. No coding, no technical skills needed. Hand these files plus your shop's numbers to any AI assistant, and following the rules in this handbook it will tell you what is wrong with your Pinduoduo shop, what to fix first, by how much, how long to observe, and when to stop — like an operator with eight years of experience reviewing your shop, except every piece of advice can be traced back to its source.

**Source:** All 536 videos by Douyin creator "宗泽PDD实战" (Zongze PDD Practical Operations), 2018–2026 including 3 pinned videos, distilled one by one into executable decision rules. Every rule can be traced back to its source video link (see `sources.md`).

**Questions it helps you answer:**

- My shop has no traffic, or traffic is dropping — where exactly is the problem?
- Ads are burning money with no orders (empty burn) — raise the bid, lower the ROI target, or stop?
- A new listing is stuck in cold start — how much should I raise the bid, and how many days apart?
- ROI won't hold the breakeven line — push through, adjust, or cut losses?
- Should I join this promotion event? Volume dropped — what do I check first? Are smart coupons squeezing my ad traffic?

**What it cannot do:** It is not an official Pinduoduo tool. It cannot log into your seller backend, change prices, or run ads for you — every action is yours to take in the backend. It cannot guarantee profit; platform rules keep changing and the current seller-backend pages always win. When data is too thin it will refuse to conclude (by design — see "Important notes").

## How to use it (just follow along)

### Step 1: Give the handbook to an AI (pick one)

**Option A: Download the files (recommended, works with any AI)**

1. At the top right of this repository page, click the green **Code** button;
2. In the menu that pops up, click **Download ZIP** to save the archive to your computer or phone;
3. Unzip it — you get a folder;
4. Open the AI assistant you normally use and send it the whole folder (or the files inside);
5. Then copy-paste this prompt to it:

> Please diagnose my Pinduoduo shop using this Skill: first read SKILL.md and knowledge-base-536.md, first confirm whether my shop is black-label or not and whether my ads run in stable-cost or whole-shop-managed mode, then ask me for data using the checklist in diagnosis-template.md, then output a diagnosis and action plan. Do not invent rules that aren't in the handbook; if data is insufficient, say exactly what's missing.

**Option B: No download — send the link**

If your AI assistant can open web links, send it this repository's URL plus the prompt above and let it read the files itself. If it can't read links, use Option A.

### Step 2: Give the AI your shop data

The fuller the data, the sharper the diagnosis. At minimum (write "unknown" where you don't know — don't guess):

| Category | What to provide |
|---|---|
| Shop | Category, what you sell, average order value, how long the shop has been open |
| Black label | Black-label or not; shop type (ordinary / franchise / authorized / flagship) |
| Product | Main listing's price, sales volume, review count, DSR rating |
| Traffic | Visitors in the last 7 days, conversion rate (share of visitors who order), main traffic source (search vs. recommendation, separately) |
| Ads | Which mode (stable-cost / whole-shop-managed), daily cap, bid or target ROI, click-through rate, actual ROI, changes over the last 7 days |
| Costs | Selling price, purchase cost, packaging, shipping, return-loss allowance (to compute breakeven ROI) |
| Recent changes | Which of title / main image / price / SKUs / ad settings you changed in the last 7 days |

### Step 3: Read the diagnosis report

The AI outputs in a fixed format, roughly like this (example; numbers are made up for illustration):

> **Diagnosis**: Actual ROI 1.28 vs. breakeven 1.47, below breakeven for 5 straight days with ad exposure share falling. First check whether smart-coupon share is squeezing ad traffic (basis: Card 30 user rule + Card 17).
> **Do today**: Check the last 7 days' smart-coupon share trend; pause bid increases.
> **Test within 3 days**: If coupon share is 10+ percentage points above its own 7-day average, reduce coupon intensity and observe 2–3 days.
> **Stop-loss**: If actual ROI falls below 80% of breakeven with no improvement in 7 days, stop ads and rebuild the listing.
> **Basis**: rule sources + source video links; each rule labelled as the creator's words or a user rule.

### Step 4: Execute and review

Follow the report's time bands (today / test in 3 days / observe 7–14 days). When an observation window ends, feed the new numbers back to the AI for review. Don't change five things a day — every change needs an observation window, or you can't tell which change did what.

### Install it into your AI (pick the one you use)

Whichever AI you use, give it at least these three files: `SKILL.md`, `knowledge-base-536.md`, and `diagnosis-template.md` (upload the whole folder if you can). Then copy-paste the prompt from Step 1 — that's the installation done. Pick your platform below. Platform interfaces change often, so button names may differ slightly from what's written here; go by what you actually see, and if you can't find a button, look for "upload files" inside the "new project / new assistant" flow.

**Universal method (works with any AI — use this if unsure)**

1. Download and unzip the ZIP as in Step 1, Option A;
2. Open your AI, start a new chat, and send it the three files above (or the whole folder);
3. Copy-paste the Step 1 prompt, then provide your data as in Step 2.

**ChatGPT**

1. In the left sidebar, find "Projects" and create a new project (any name, e.g. "Pinduoduo diagnosis"); or create a custom GPT under "Explore GPTs / My GPTs";
2. In the project (or custom GPT) settings, look for "Add files / Knowledge / Upload" and upload the three files;
3. Paste the Step 1 prompt into the project instructions (or the GPT's instructions box) and save;
4. From then on, just start chats inside that project (or GPT) and give it your data — no need to re-upload.
   No paid plan or no Projects feature? Use the universal method above; it works just as well.

**Claude**

1. In the left sidebar, find "Projects" and create a new project;
2. In the project's knowledge area (Project knowledge), click add/upload and upload the three files;
3. Paste the Step 1 prompt into the project instructions;
4. After that, chat inside this project and give it your data. If creating a project feels like too much, simply upload the files in a regular chat and send the prompt.

**Gemini**

1. Find the "Gems" (custom assistants) entry and create a new Gem;
2. Paste the Step 1 prompt into the Gem's instructions box; if file upload is available, add the three files as its knowledge files;
3. Save, then chat with this Gem and give it your data. Can't find Gems? Upload the files in a regular chat and send the prompt instead.

**Doubao / DeepSeek / Kimi / Tongyi and other Chinese AI apps**

1. Start a new chat and check for an "upload file / attachment" button next to the input box (usually a paperclip or plus icon);
2. If there is one, upload the three files, then copy-paste the Step 1 prompt;
3. If there's no upload option or the upload fails: open `SKILL.md` in a text editor, select all, copy, and paste its contents into the chat, then send the prompt;
4. Then provide your shop data as in Step 2. Note: the handbook does not carry over to a new chat, so re-send the files (or paste the contents again) each time you start fresh.

**Muse / other agents that support Skills**

1. Download and unzip the ZIP to get the whole folder;
2. Put the whole folder into your agent's skills directory (check its own docs for the exact location; with `SKILL.md` at the folder root it will be recognized);
3. Then just tell it "diagnose my shop with the Pinduoduo diagnosis Skill" and give it your data.

## Who this is for, and when to use it

- Pinduoduo sellers / operators whose shop has problems like: no traffic, traffic dropping, traffic but no orders, ad spend burning money with no return, a new listing stuck in cold start, ROI (see glossary below) below breakeven, deciding whether to join a promotion event, or volume dropping for unknown reasons.
- Anyone who wants decisions based on traceable, checkable rules instead of gut-feel price and bid changes.
- As an "operations brain" for an AI assistant: the AI does the rule-based math and prioritization; you provide real data and make the final call.

## What this is NOT for

- It is not an official Pinduoduo tool. It cannot log into your seller backend, change prices, or run ads for you. Every action is yours to take in the backend.
- It cannot guarantee profit. The rules are distilled from one creator's eight years of experience; platform rules keep changing, and the current seller-backend pages always win.
- When data is too thin it will refuse to conclude (by design — see "Important notes"). It is not for people who just want to hear "just change the price."
- It does not cover sourcing/supply, shipping and after-sales, or violation appeals — topics this handbook doesn't address.

## Glossary (look up unfamiliar terms here)

- **ROI (return on ad spend)**: how much sales revenue 1 yuan of ad spend buys back. ROI 2 means 100 yuan of ads produced 200 yuan of sales.
- **Breakeven ROI**: the ROI at which you exactly break even. Below it, ads lose money on every sale. Formula: selling price ÷ (selling price − all-in cost).
- **Bid**: what you're willing to pay per click (or per conversion).
- **Daily cap**: the maximum an ad plan may spend per day.
- **Cold start**: the early stage of a new listing when the system doesn't know it yet and there's no data history.
- **Empty burn**: ads are spending money but producing no (or almost no) orders.
- **Ad loss (车损)**: losses caused by advertising. A moderate early loss to buy data is acceptable; beyond a limit you must cut losses.
- **Black label (黑标)**: a platform certification mark for quality sellers (visible on the shop homepage). Black-label and ordinary shops play by different tactics, so diagnosis starts by telling them apart.
- **多多招财 (Duoduo Zhaocai)**: the current name of the ad entry in the seller backend, with two modes: "stable-cost promotion" and "whole-shop托管 (managed)". Older videos say "商品推广" / "托管" — the mapping is in `promotion-mode-mapping.md`.

## Core rules at a glance (the five-sentence main line)

Eight years and 536 videos form one stable main line:

1. **Pricing first** — get price and margin structure right first; ad bids only compensate for pricing shortcomings.
2. **Raising ROI = filtering the track** — demanding a higher ROI is really screening for a more precise audience and niche.
3. **Precision before scale** — earn a precise-traffic model first, then scale up; never reverse the order.
4. **Do the net math, hold the line** — every judgment starts from the breakeven line; protect it before chasing growth.
5. **Events are lubricant** — steady everyday sales are the foundation; promotion events are icing, not a lifeline.

There are 31 scenario cards (see the card-deck file): new-listing three-stage flow, price testing, cold-start bidding, empty-burn triage, ad-loss control, "double-high" checks, volume-drop diagnosis, event decisions, and more — each with trigger conditions, actions, numbers, and sources.

## Important notes (please read)

1. **Separate black-label from non-black-label first.** The two shop types use different tactics. If unknown, say so; the AI will diagnose conservatively and list what you need to confirm.
2. **Every rule is labelled by source — four categories, don't mix them up:**
   - **Creator's words**: explicitly stated in the 536 videos, traceable to source links.
   - **User rules**: numbers the creator never gave, filled in by the user. For example "empty burn: raise bid +15% in one move" and "cold start: raise bid +15%–30% at a time" (the "Option D" chosen 2026-12-22) were pieced together from his nearby numbers and are **not his words**; the files label them as such.
   - **Translation layer**: mappings from old terminology to today's backend entry. The creator never mentioned "black label" or "多多招财" in all 536 videos; the black-label branch and old-to-new ad-mode mapping were added later as a translation layer. Always verify field names against the current seller backend before acting.
   - **Third-party**: public platform material, industry reporting, etc. The backend still wins.
3. **Insufficient data → refusal to conclude.** This is deliberate: better to ask you for more data than to invent a plausible-sounding plan. When asked, supply the missing items and ask again.
4. **Evidence is tiered.** Strong-evidence rules can be used with confidence; medium-evidence rules carry conditions; items supported only by a title or a single video, and translation-layer items, should be discounted and verified. See the triple-verification file for tiers.
5. **Numbers come as ranges with conditions, not unconditional orders.** A bid increase depends on click-through rate, margin, and stage; copying a number without its conditions is how accounts blow up.
6. **Platform rules change.** Event thresholds, ad entries, and field names can all move; check the seller backend before you act.
7. **Never give your shop account password or keys to any AI or write them into files.** Diagnosis needs operating data only, never login credentials.

## File structure

```
pinduoduo-diagnosis-skill/
├── README.md                    ← Chinese guide (start here)
├── README.en.md                 ← this English guide
├── SKILL.md                     ← master handbook: workflow, black-label branch, user-rule additions, honesty boundaries
├── knowledge-base-536.md        ← the 536-video distillation (the rule base itself)
├── diagnosis-template.md        ← intake data checklist + report output template
├── promotion-mode-mapping.md    ← old ad terminology → 多多招财 mapping (translation layer)
├── sources.md                   ← all 536 source video links
├── references/                  ← per-batch distillation originals (53 batches + supplement), knowledge base, update log
└── docs/                        ← card deck, triple verification, whole-corpus analysis, direct-train diagnosis, etc.
```

## Version & changelog

- **v7-536** (current): all 536 videos distilled (completed 2026-12-21; 536 unique links, zero overlap); on 2026-12-22 the Gap 2–3 "Option D" and user-rule additions were written in, version name kept, revision logged in `references/update-log.md`.
- Earlier versions v1-50 → v6-400 were staged merge packages, superseded by v7-536 and no longer maintained.

## Blind-test result (2026-12-22)

Isolated blind test: **8/8 passed**. Method: 8 shop cases were written (empty burn, cold-start bid raise, smart-coupon squeeze, double-high, ad-loss stop-loss, traffic interception drop, black-label distinction, insufficient data) with answer keys sealed; an executor who took no part in the distillation answered using only the Skill files and the cases, then answers were scored case by case. All 8 matched the rules on numbers, actions, and source labelling (user rule / translation layer), and the insufficient-data case correctly refused to invent a conclusion.

Honest limitations: these were synthetic cases under procedural isolation (the executor was constrained by instruction to read only designated files, not physically isolated). This proves the Skill text is sufficient for someone who didn't do the distillation to reach rule-consistent diagnoses on these 8 case types — it is not a validation of real-shop business results. The test also surfaced 7 wording-clarity improvements (calculation basis of some criteria, priority hand-offs, etc.), which were revised and applied on 2026-12-22; they don't affect the main rules' execution.

## Disclaimer

A personal study distillation from public videos; source links in `sources.md`. No affiliation with 宗泽PDD实战 or Pinduoduo. Business decisions and risks are the user's own.
