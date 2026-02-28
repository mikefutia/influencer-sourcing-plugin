---
description: Score sourced creators against a brand brief using AI. Generates niche fit scores and personalized outreach DMs. Use after sourcing influencers.
---

# Score Creators

Score previously sourced creators against a brand brief using Gemini AI.

## Prerequisites

- `GEMINI_API_KEY` — Google Gemini API key
- Must have run `/influencer-sourcing:source-influencers` first (needs `output/raw_creators.json`)

## Instructions

Parse the user's input for brand context. If `$ARGUMENTS` contains brand details, use them. Otherwise ask for:
- **Brand name** — The brand running the campaign
- **Brand context** — Description, target audience, positioning, aesthetic
- **Campaign goal** — What the campaign aims to achieve

Run the scoring script:

```bash
python "$PLUGIN_DIR/scripts/score_creators.py" \
  --input output/raw_creators.json \
  --brand-name "Brand Name" \
  --brand-context "Full brand description and target audience" \
  --campaign-goal "Campaign objective"
```

The script outputs `output/scored_creators.json` with each creator scored 1-10 for niche fit, with reasoning and a personalized outreach DM.

After scoring completes, display a ranked table:

| Rank | Handle | Platform | Followers | Engagement | Niche Fit | Reasoning |
|------|--------|----------|-----------|------------|-----------|-----------|

Show the top 10 with their outreach DMs. Then suggest `/influencer-sourcing:export-csv` to export.
