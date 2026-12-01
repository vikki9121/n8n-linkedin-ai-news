# n8n LinkedIn AI-News Automation

A self-hosted n8n pipeline that finds AI and data-engineering news, checks that it is true, drafts a LinkedIn post with Gemini, renders a branded image card, and posts it to my profile **only after I approve it** in a Google Sheet.

Built and run on my laptop with Docker. Posts go out at most 3 times a week, at most once a day, between 09:00 and 21:00 IST.

![Architecture](docs/architecture.svg)

## How it works

```
RSS + Google News ──► Normalise ──► Freshness / dedupe / truth check ──► Gemini relevance score
        │                                                                     │
        ▼                                                                     ▼
   Seen + Log tabs ◄── drops ◄── quality check + 1 redraft ◄── Gemini draft ◄── fetch article
                                        │
                                        ▼
                     Edit Image card ──► Drive ──► Drafts tab (Status = Pending)
                                                          │   I approve on my phone
                                                          ▼
                     Publish Approved (every 15 min) ──► LinkedIn post ──► Status = Posted
```

| Workflow | File | What it does |
|---|---|---|
| Collect & Draft | `workflows/collect-and-draft.json` | Runs once a day (laptop start + hourly check). Pulls feeds, verifies each story (Microsoft tier-1 source, 2 trusted sources, or 1 trusted non-rumour source), scores relevance, drafts and quality-checks posts, renders a 1200×1200 card, and adds Pending rows to the Sheet. |
| Publish Approved | `workflows/publish-approved.json` | Every 15 minutes: picks one Approved row inside the posting window, blocks duplicates, and posts text + card to LinkedIn. Has a `DRY_RUN` switch. `PostNow = yes` posts right away. |
| Housekeeping & Alerts | `workflows/housekeeping-and-alerts.json` | Error workflow that logs any failure to the Sheet; daily LinkedIn-token expiry warning; deletes Seen rows older than 60 days. |

## Truth and quality guards

- Only stories from the last 48 hours; title clustering (Jaccard ≥ 0.6) to merge duplicates and skip repeats from the past 30 days.
- Rumour words ("reportedly", "leaked", …) need at least 2 trusted sources.
- Gemini scores every draft for accuracy against the article, topic, clarity and "not cringe"; anything under 7 is redrafted once, then dropped.
- Code checks: 70–230 words, banned hype words, source link always added by code.
- Nothing is posted without a human approval in the Sheet.

## Stack

n8n (Docker) · Google Sheets & Drive · Gemini Flash (free tier) · LinkedIn Share API · Edit Image node with Space Grotesk / Inter

## Setup (short)

1. `docker compose up -d` with a fonts folder mounted at `/usr/share/fonts/custom`.
2. Create credentials in n8n: Google Sheets OAuth2, Google Drive OAuth2, Google Gemini (PaLM) API, LinkedIn OAuth2.
3. Import the three workflows, pick the credentials on each node, and change the Sheet / Drive IDs in each **Config** node to your own.
4. Keep `DRY_RUN: true` in Publish Approved until you have checked a few drafts.

The exported workflows contain no credentials or API keys.
