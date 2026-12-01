# CLAUDE.md

Context for Claude when working in this repo. Read this first.

## What this project is

A self-hosted n8n automation that finds AI / data-engineering news, verifies it, drafts LinkedIn posts with Gemini, renders an image card, and posts to Vikki's LinkedIn profile **only after she approves the row in a Google Sheet**. Owner: Vikki (Azure / Microsoft Fabric data engineer). The posts are for her personal brand, so tone matters: practical, first person, no hype.

## Runtime

- n8n in Docker Desktop on Vikki's Windows laptop, folder `C:\Users\HP\OneDrive\Documents\n8n-linkedin`, UI at http://localhost:5678.
- Her n8n version activates workflows with a **Publish** button. Automatic (scheduled) runs use the *published* version; manual "Execute workflow" uses the saved canvas. After editing, Save **and** Publish again.
- Fonts are mounted at `/usr/share/fonts/custom` (not `/home/node/fonts`): `SpaceGrotesk-Bold.ttf`, `Inter_18pt-Regular.ttf`, `Inter_18pt-SemiBold.ttf`. The Edit Image node only finds fonts in a system font folder.
- Timezone is Asia/Kolkata (IST) everywhere.

## Files

| Path | What it is |
|---|---|
| `workflows/collect-and-draft.json` | Workflow 1. Runs once a day (n8n start + hourly check, guarded by "Ran today?" static data). |
| `workflows/publish-approved.json` | Workflow 2. Every 15 min, posts at most one Approved row. |
| `workflows/housekeeping-and-alerts.json` | Error workflow (logs failures), LinkedIn token warning, Seen cleanup. |
| `README.md` | Public portfolio description. Keep it in sync with real behaviour. |
| `index.html` | GitHub Pages privacy page (used by the LinkedIn developer app and Google OAuth). Don't delete it. |

All settings live in each workflow's **Config** (or **Settings**) Code node. Change values there, not scattered across nodes.

## The Google Sheet ("LinkedIn AI News")

- **Drafts**: ID, CreatedAt, StoryTitle, SourceURL, Publisher, VerifiedHow, RelevanceScore, QualityScore, Draft, EditedText, ImageURL, Status, ApprovedAt, PostNow, PostedAt, LinkedInPostId, Notes. Status ∈ Pending / Approved / Rejected / Posted / Error. PostNow ∈ yes / no.
- **Seen**: key, type (url | title), first_seen_at. Prevents re-drafting a story.
- **TrustedSources**: domain, name, tier, notes. Microsoft sources are tier 1.
- **Log**: timestamp, workflow, story, outcome, reason. Drops, errors and warnings go here.

Column names are matched exactly by the Sheets nodes (auto-map). Renaming a column breaks the workflows.

## Workflow 1: Collect & Draft (flow)

Config → feed list → RSS Read → Normalise → Read Seen / TrustedSources → **Filter & verify** (48 h freshness, Jaccard ≥ 0.6 title clustering, truth check: tier1 | 2 trusted sources | 1 trusted non-rumour) → queue cap (max 6 Pending, max 2 per run) → **Gemini: score** relevance (keep ≥ 7) → fetch article → **Gemini: draft** → quality check (accuracy_vs_article, on_topic, clarity, not_cringe all ≥ 7, plus code checks) → one redraft → **Final pick** → card (Edit Image) → Drive upload → append Pending row → mark Seen.

Code checks in Evaluate draft 1 / Final pick: 70–230 words, no banned words (game-changer, revolutionize, unleash, delve, "fast-paced world", "exciting news"). The source line is **added by code** (`Source: <url>` replaces whatever Gemini wrote, or goes above the hashtags) — don't make the check depend on Gemini writing `[LINK]` exactly.

Card: background `card-C-background.png` from Drive, headline Space Grotesk Bold 88 #FFFFFF at x 96, y 550, line length 20; source Inter SemiBold 28 #F3F4F6 at x 136, y 1050. Headline = article title cut to **≤ 56 characters** (longer runs into the bottom bar).

## Workflow 2: Publish Approved (rules)

- Picks one row: Status = Approved, not yet posted. Oldest ApprovedAt first.
- Only 09:00–21:00 IST, max 1 per day, max 3 per rolling 7 days. `PostNow = yes` skips window and limits.
- Same SourceURL already Posted → row set to Rejected.
- `DRY_RUN: true` in Config → writes `DRY RUN <time>: would post now` into Notes and never calls LinkedIn.
- Text = EditedText if filled, else Draft. Image = Drive file id parsed from ImageURL.
- LinkedIn nodes use "Continue (using error output)": success → Status Posted + PostedAt + LinkedInPostId; error → Status Error + message in Notes.
- Sheet updates use cellFormat RAW so timestamps stay as text (`YYYY-MM-DD HH:MM`).

## Gemini

- Called through HTTP Request nodes with the predefined credential `googlePalmApi`, POST `https://generativelanguage.googleapis.com/v1beta/models/{model}:generateContent`.
- Model `gemini-flash-latest` (fallback `gemini-flash-lite-latest` — change in Config). Free tier: requests are batched 1 at a time, 4 s apart, retries 3× / 5 s.
- Reply text = `candidates[0].content.parts`, skipping parts with `thought: true`. Strip ```json fences before JSON.parse.
- A 503 "high demand" is temporary: retry later or switch to the lite model.

## Known gotchas (learned the hard way)

- **IF nodes can import wrong.** After importing publish-approved.json, open DRY_RUN? and check the operator: it must make the *true* branch the dry run. Using a String "is equal to" `true` comparison is safest.
- Code nodes in "Run Once for Each Item" mode can't return `[]` — use "Run Once for All Items" when filtering.
- Importing a workflow onto a non-empty canvas duplicates nodes (names ending in "1"). Clear the canvas or import into a new workflow.
- The Fabric community blog often doesn't return article text to n8n; drafts then use the RSS snippet and Notes says "check link". The link itself is correct.
- `$getWorkflowStaticData` ("Ran today?") only persists for published runs, not manual ones.
- Drive files created by n8n can't be moved or trashed through Claude's Drive connector — ask Vikki to do it.

## Credentials and safety

- Credentials (Google Sheets/Drive OAuth2, Gemini API key, LinkedIn OAuth2) live only inside n8n. **Never** put keys, client secrets or tokens in this repo or in chat. Vikki enters secrets herself.
- Workflow exports contain credential names/ids only — safe to commit. Check before committing anything new.
- LinkedIn tokens expire after ~60 days. Housekeeping warns from day 50 via `linkedinConnectedOn` in its Settings node; after reconnecting, update that date.
- Google OAuth app is "In production", so Google sign-ins don't expire weekly.

## Working with Vikki

- Explain steps as numbered n8n UI actions (which node, which field, what to paste). She tests by running the workflow and sending a screenshot.
- When changing a Code node, give the **whole node code** to paste (partial replacements caused syntax errors before).
- Keep DRY_RUN on for any change to the publishing logic; never post publicly without her explicit OK.
- After changes, update the matching JSON in `workflows/` and this file if a rule changed.
