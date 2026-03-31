# Google Ads Agent Skill

**File:** `.gemini/skills/google-ads-agent/skill.md`

A domain-knowledge skill that Gemini CLI loads automatically when working in this project. It activates for any advertising-related question without requiring a slash command — just ask naturally about Google Ads.

---

## Capabilities

| Area | What It Knows |
|------|--------------|
| **Campaign Analysis** | Interpret campaign data, identify trends, flag underperformers |
| **Budget Optimization** | Recommend allocations based on ROAS/CPA goals |
| **Keyword Strategy** | Search term analysis, negative keyword suggestions, match type recommendations |
| **Ad Copy** | Responsive search ad copy following Google best practices |
| **Performance Max** | Asset group guidance, signals, and performance analysis |
| **Account Auditing** | Structure, targeting, bidding, and creative audits |
| **GAQL Queries** | Google Ads Query Language syntax, common patterns, joins |
| **Write Safety** | Always presents proposed changes before execution, requires confirmation |

## API Knowledge

| Detail | Value |
|--------|-------|
| Google Ads API Version | **v22** (current) |
| Query Language | **GAQL** (Google Ads Query Language) |
| Authentication | OAuth 2.0 with refresh tokens |
| Rate Limits | Basic Access: 15K operations/day, 4 requests/second |
| Cost Format | Micros (1,000,000 micros = $1.00) — auto-converts to `$1,234.56` |

## Key GAQL Patterns the Skill Knows

### Campaign Performance

```sql
SELECT campaign.id, campaign.name, campaign.status,
       metrics.cost_micros, metrics.conversions, metrics.clicks,
       metrics.impressions, metrics.ctr, metrics.average_cpc
FROM campaign
WHERE segments.date DURING LAST_30_DAYS
  AND campaign.status = 'ENABLED'
ORDER BY metrics.cost_micros DESC
```

### Search Terms Analysis

```sql
SELECT search_term_view.search_term,
       metrics.impressions, metrics.clicks, metrics.conversions,
       metrics.cost_micros
FROM search_term_view
WHERE segments.date DURING LAST_30_DAYS
ORDER BY metrics.cost_micros DESC
LIMIT 100
```

### Ad Group Performance

```sql
SELECT ad_group.id, ad_group.name, campaign.name,
       metrics.cost_micros, metrics.conversions,
       metrics.cost_per_conversion
FROM ad_group
WHERE segments.date DURING LAST_30_DAYS
ORDER BY metrics.cost_micros DESC
```

## Write Safety Protocol

The skill enforces strict safety:

- **Never** makes API write calls without explicit user confirmation
- **Always** checks account access before attempting operations
- **Always** presents data in tables for clarity
- **Flags anomalies** automatically: CPA spikes >20%, zero conversions >24h, budget depletion

## Using in Other Projects

Copy the skill to any project and Gemini CLI auto-loads it:

```bash
cp -r .gemini/skills/google-ads-agent/ your-project/.gemini/skills/
cd your-project && gemini
```

The skill activates for any advertising query — no slash command needed. Just ask about campaigns, budgets, keywords, or ads naturally.
