# Competitive Analysis Prompt

## Purpose
Discover ALL features that exist in successful platforms to avoid missing critical functionality.

## When to Use
- Day 1-2 of research phase
- After domain expert consultation
- When validating feature completeness

## Prompt Template

```
Analyze these [PLATFORM_TYPE] platforms and list EVERY feature visible
to users:
- [COMPETITOR_1]
- [COMPETITOR_2]
- [COMPETITOR_3]
- [COMPETITOR_4]

Categorize by:
- [CATEGORY_1] features
- [CATEGORY_2] features
- [CATEGORY_3] features
- [CATEGORY_4] features
- [CATEGORY_5] features
- Admin features (what you can infer)

I need this to ensure I don't miss critical features.
```

## Example Usage

### Crypto Exchange
```
Analyze these crypto exchanges and list EVERY feature visible
to users:
- Binance
- Coinbase
- Kraken
- KuCoin

Categorize by:
- Trading features
- Account features
- Security features
- Support features
- Admin features (what you can infer)

I need this to ensure I don't miss critical features.
```

### Social Media Platform
```
Analyze these social media platforms and list EVERY feature visible
to users:
- Twitter/X
- Instagram
- LinkedIn
- Threads

Categorize by:
- Content creation features
- Engagement features
- Discovery features
- Privacy/security features
- Monetization features
- Admin/moderation features (what you can infer)

I need this to ensure I don't miss critical features.
```

## Expected Output
- Feature comparison matrix
- Categorized feature lists
- Unique features per platform
- Common patterns across platforms

## What to Do with Results
1. Save to `docs/research/competitive-analysis.md`
2. Create feature matrix spreadsheet
3. Prioritize features (MVP vs Future)
4. Identify differentiating features
5. Update PLATFORM_MAP with findings

## Follow-up Prompts
- "Which features are table-stakes (must-have) vs nice-to-have?"
- "What features do premium users expect?"
- "What hidden features might power users need?"
- "What admin features are these platforms likely using behind the scenes?"
