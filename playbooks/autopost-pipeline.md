# Auto-Post Pipeline Playbook
> trend-radar → X-Studio → X (Twitter)
> Part of SRV-HTZNR-EU-SWS · rev.03 · 2026-05-03

## Overview

Fully automated daily content pipeline. Runs on cron, produces 3–5
ready-to-post X threads per day from 12 aggregated AI/agent/OSS sources.
Human review gate before publish.

## Pipeline Stages

```
[cron 06:00 UTC]
      │
      ▼
01  SCRAPE — trend-radar fetches 12 RSS/API sources
      │      HN · r/MachineLearning · GitHub trending · ArXiv cs.AI
      │      X search · Product Hunt · DEV.to · Lobsters
      │      Semantic Scholar · Papers With Code · Ben's Bites · TLDR AI
      ▼
02  DEDUPE — embeddings similarity (cosine > 0.85 → skip)
      │      stored in postgres.trend_radar.signals
      ▼
03  SCORE  — LLM ranks by: novelty · relevance · engagement potential
      │      top N items forwarded (N configurable, default 10)
      ▼
04  DRAFT  — X-Studio generates post variants per item
      │      formats: thread · single · quote-tweet
      │      tone: technical · accessible · provocative
      ▼
05  REVIEW — admin queue at /admin/drafts
      │      approve / edit / reject per draft
      │      bulk-approve available for trusted sources
      ▼
06  SCHEDULE — approved posts queued with optimal send-time
      │         default windows: 09:00, 13:00, 17:00 UTC
      ▼
07  POST   — X API v2 (OAuth 1.0a)
             receipt stored in postgres.trend_radar.posts
```

## Configuration

| Variable | Default | Description |
|---|---|---|
| `SCRAPE_SOURCES` | 12 (all) | Comma-sep list to enable/disable sources |
| `SCORE_TOP_N` | 10 | Max items forwarded to draft stage |
| `DRAFT_VARIANTS` | 2 | Variants generated per item |
| `REVIEW_REQUIRED` | true | Set false to fully automate (high risk) |
| `SCHEDULE_WINDOWS` | 09,13,17 | UTC hours for scheduled posts |
| `TWITTER_MAX_PER_DAY` | 5 | Hard cap on posts per 24h |

## Cron Schedule

```cron
# In docker-compose: trend-radar container runs next.js cron routes
# /api/cron/scrape     — 06:00 UTC daily
# /api/cron/score      — 07:00 UTC daily
# /api/cron/draft      — 07:30 UTC daily
# /api/cron/post       — runs every 30 min, publishes scheduled items
```

## Monitoring

- Grafana dashboard: `SRV — Trend Radar Pipeline`
- Alerts fire to `#ops` Matrix room on:
  - scrape failure (>3 sources down)
  - draft generation error
  - post API failure
  - daily pipeline skipped (no items scored)

## Manual Trigger

```bash
# Force a scrape + draft cycle immediately
curl -X POST https://radar.hexsec.dev/api/admin/pipeline/run \
  -H "Authorization: Bearer $ADMIN_TOKEN"
```
