---
description: Find influencer/creator candidates from Instagram and TikTok. Use when user wants to source creators, find influencers, search for UGC creators, or provides a brand brief.
---

# Source Influencers

Find creator candidates from Instagram and TikTok based on a niche search.

## Prerequisites

Environment variables required:
- `APIFY_TOKEN` — Apify API key for scraping

## Instructions

Parse the user's request for these parameters (use defaults if not specified):
- **niche** (required): Keywords like "clean beauty", "fitness", "pet food"
- **platform**: instagram, tiktok, or both (default: both)
- **min-followers**: Minimum follower count (default: 10000)
- **max-followers**: Maximum follower count (default: 250000)
- **min-engagement**: Minimum engagement rate % (default: 2.0)
- **max-results**: How many creators to find (default: 20)

Run the sourcing script from the plugin's scripts directory:

```bash
python "$PLUGIN_DIR/scripts/source_creators.py" \
  --niche "$ARGUMENTS" \
  --platform both \
  --min-followers 10000 \
  --max-followers 250000 \
  --min-engagement 2.0 \
  --max-results 20
```

Adjust the flags based on what the user specified.

The script outputs `output/raw_creators.json` in the current working directory.

After sourcing completes, display a summary table of the results showing handle, platform, followers, and engagement rate. Then suggest running `/influencer-sourcing:score-creators` to score them against a brand brief.

If results are fewer than requested, suggest broadening the search (wider follower range, lower engagement minimum, or more general keywords).
