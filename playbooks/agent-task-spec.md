# Agent Task Spec: X-Studio Content Generation
> Delegating X-Studio drafts to autoagent
> Part of SRV-HTZNR-EU-SWS · rev.03 · 2026-05-03

## Purpose

When trend-radar's built-in LLM drafting is insufficient (complex topics,
thread research, real-time fact-checking), delegate to autoagent for
a multi-turn autonomous research + write session.

## Task Invocation

POST to autoagent API:

```json
{
  "task": "draft_x_content",
  "payload": {
    "topic": "<trend item title>",
    "source_url": "<original article URL>",
    "context": "<2-3 sentence summary>",
    "format": "thread",
    "tone": "technical",
    "max_tweets": 6,
    "include_code": false,
    "target_audience": "AI engineers and founders"
  },
  "webhook_url": "https://radar.hexsec.dev/api/webhooks/autoagent"
}
```

## Agent Instructions (system prompt addendum)

```
You are a technical content writer for an AI-focused X account.
Given a topic, research it thoroughly, then produce a thread optimized
for engagement among AI engineers and founders.

Rules:
- Tweet 1: hook — specific, surprising, or contrarian opener
- Tweets 2–N: meat — technical detail, benchmarks, code if relevant
- Final tweet: CTA or opinion
- No filler phrases ("I'm excited to...", "Let's dive in")
- Max 280 chars per tweet including spaces
- Use numbers and concrete facts over vague claims
- Output as JSON: {"tweets": ["tweet1", "tweet2", ...]}
```

## Response Handling

The webhook endpoint at `/api/webhooks/autoagent` receives the draft,
parses the JSON tweet array, and inserts into the admin review queue
identically to auto-generated drafts — same approval flow applies.

## Cost Estimate

~$0.02–0.08 per draft (Claude Haiku, 10–30 turns depending on topic complexity).
