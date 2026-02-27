# /intel query

Query accumulated intelligence about a topic.

## Usage

```
/intel query "What do we know about user onboarding?"
/intel query "Why do API calls fail?"
/intel query "What's our best performing customer segment?"
/intel query "pricing"
```

## Instructions

$ARGUMENTS contains the query.

1. Read all domain intelligence files in `intelligence/domains/`
2. Read `intelligence/relationships.json` for cross-domain patterns
3. Find all insights relevant to the query (match by domain, tags, and pattern text)
4. Present results sorted by confidence:

```
🧠 INTELLIGENCE QUERY: "{query}"

Found {N} relevant insights across {M} domains:

[0.94] api_reliability: "The /search endpoint fails 3.2x more between 2-4 PM UTC"
  Evidence: 1,247 operations | Status: active
  Recommendation: Add request queuing during peak hours

[0.89] user_onboarding: "Profile completion within 10 min → 3.2x retention"
  Evidence: 247 operations | Status: active  
  Recommendation: Add prominent profile completion prompt after signup

[0.71] pricing: "Segment B responds better to free shipping than % discounts"
  Evidence: 89 operations | Status: active
  Recommendation: A/B test shipping vs discount for Segment B

Cross-domain:
[0.76] onboarding ↔ pricing: "Fast onboarders are 4x less price-sensitive"

No intelligence found for: {areas with no data}
```

If no relevant insights are found, suggest which operations to start tracking.
