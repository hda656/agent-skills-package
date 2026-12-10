# Prompt Platforms — sizes, ratios, channel specs

For social, web, and print assets. Supply the ratio in the prompt; exact pixel size
is set by the tool, not the prompt.

## Social

| Channel / post             | Ratio | Notes                                  |
|----------------------------|-------|----------------------------------------|
| Instagram feed             | 1:1   | or 4:5 for feed-friendly portrait      |
| Instagram story / Reels    | 9:16  | full-bleed vertical                    |
| Facebook / IG landscape post | 4:5 / 1.91:1 |                                    |
| X (Twitter) post           | 16:9  | 1200×675 clean                        |
| LinkedIn post              | 1.91:1| or 4:3 / 1:1                          |
| TikTok cover               | 9:16  |                                         |
| Pinterest                  | 2:3   | tall                                  |

## Web / Ads (IAB sizes)

| Channel       | Size             |
|---------------|------------------|
| Leaderboard   | 728×90  (could be wide banner) |
| MPU / Half-page | 300×250 / 300×600 |
| Portraits (IAB) | 300×1050        |
| Mobile interstitial | 320×480  / full-screen tall |
| Hero / OG image | 1200×630 (1.91:1) |

For prompts, describe as `wide banner` / `web leaderboard` and set ratio ~10:1 or
give the target ratio; exact pixels applied at export.

## Print / POD

| Item            | Notes                       |
|-----------------|-----------------------------|
| A4 / Letter     | portrait 1:1.414            |
| A3 / A2         | bigger poster               |
| Apparel (POD)   | obey the platform's print-safe area, keep art off the crop |

## Key rule

Always end image-gen prompts with an explicit aspect ratio so the canvas is correct
before content is laid out. Copy space matters for ads — state it.