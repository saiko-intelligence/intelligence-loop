# 🧠 Intelligence Loop

**Make your platform smarter every time it runs.**

Most platforms are static — they do the same thing the same way, forever. Intelligence Loop is a pattern for building platforms that **accumulate domain knowledge over time** and use it to make better decisions automatically.

We built this for our own production platform. After 3 months, our AI agent started making recommendations we hadn't explicitly programmed — because it had learned from 2,000+ operations what works and what doesn't in our specific domain.

**This is that pattern, generalized for any codebase.**

---

## The Problem

You build a platform. It has an AI feature. The AI gives the same generic advice on day 1 and day 300. It doesn't learn that:

- Feature X works better for customer segment Y
- Operations run on Tuesdays have 2x the success rate
- Users who do A then B then C convert, but A then C then B churn
- Certain API calls fail 40% of the time during peak hours

Your platform sits on a goldmine of operational data and does nothing with it.

Intelligence Loop fixes this by creating a **closed feedback system** — every operation generates insights, insights inform future operations, and the cycle compounds.

---

## How It Works

```
┌─────────────┐     ┌──────────────┐     ┌─────────────────┐
│  Operation   │────▶│  Outcome     │────▶│  Insight         │
│  (any action)│     │  (success/   │     │  Extraction      │
│              │     │   failure)   │     │  (AI analyzes)   │
└─────────────┘     └──────────────┘     └────────┬────────┘
       ▲                                           │
       │                                           ▼
       │                                  ┌─────────────────┐
       │                                  │  Domain          │
       │                                  │  Intelligence    │
       │◀─────────────────────────────────│  Store           │
       │    (future operations informed)  │  (accumulates)   │
       │                                  └─────────────────┘
       │                                           │
       │                                           ▼
       │                                  ┌─────────────────┐
       └──────────────────────────────────│  Weekly          │
                                          │  Intelligence    │
                                          │  Report          │
                                          └─────────────────┘
```

### Three Components

**1. Insight Extractor** — After every significant operation, an AI subagent analyzes what happened and extracts a structured learning:

```json
{
  "id": "insight_847",
  "domain": "user_onboarding",
  "pattern": "Users who complete profile setup within 10 minutes of signup have 3.2x higher 30-day retention",
  "confidence": 0.89,
  "evidence_count": 247,
  "first_seen": "2026-01-15",
  "last_confirmed": "2026-02-25",
  "actionable": true,
  "recommendation": "Add a prominent profile completion prompt immediately after signup, with a progress bar showing completion percentage"
}
```

**2. Domain Intelligence Store** — A persistent, queryable knowledge base that accumulates insights across sessions. Organized by domain, scored by confidence, and pruned when patterns stop holding true.

```
intelligence/
├── domains/
│   ├── user_onboarding.json      (34 insights)
│   ├── api_performance.json      (21 insights)
│   ├── content_engagement.json   (56 insights)
│   └── pricing_optimization.json (18 insights)
├── relationships.json            (cross-domain patterns)
└── meta.json                     (store health, coverage gaps)
```

**3. Intelligence Reporter** — A scheduled subagent that synthesizes accumulated insights into actionable intelligence reports:

```
📊 WEEKLY INTELLIGENCE REPORT — Week of Feb 24, 2026

NEW INSIGHTS (7):
  • [HIGH] API response times degrade 40% between 2-4 PM UTC
    Evidence: 1,247 operations over 3 weeks
    Recommendation: Implement request queuing during peak hours

  • [MEDIUM] Users from organic search convert 2.1x better than paid
    Evidence: 89 signups tracked
    Recommendation: Reallocate 20% of paid budget to SEO content

CONFIRMED PATTERNS (strengthened this week):
  • Profile completion → retention correlation now at 0.91 (was 0.89)
  • Tuesday operations continue outperforming other days

DECLINING PATTERNS (may no longer be valid):
  • Email outreach at 9 AM was best — now showing no time preference
    Action: Remove time-of-day logic from scheduler

COVERAGE GAPS:
  • No insights on: payment failures, user churn triggers
  • Recommendation: Add outcome tracking to payment and churn flows
```

---

## Quick Start

### Option A: Claude Code Plugin

```bash
claude plugin marketplace add saiko-intelligence/intelligence-loop
claude plugin install intelligence-loop
```

### Option B: Manual Install

```bash
git clone https://github.com/saiko-intelligence/intelligence-loop.git
cp -r intelligence-loop/.claude/* your-project/.claude/
mkdir -p your-project/intelligence
```

### First Run

```bash
# Initialize the intelligence store
/intel init

# After any operation, extract insights
/intel extract "Deployed new onboarding flow, signup rate increased 15%"

# Query accumulated intelligence
/intel query "What do we know about user onboarding?"

# Generate a weekly report
/intel report

# See what the system has learned
/intel status
```

---

## Integration Patterns

Intelligence Loop is designed to plug into any platform. Here's how to integrate it with your existing codebase:

### Pattern 1: Post-Operation Hook

Add insight extraction after key operations:

```python
# Your existing code
result = await process_order(order)

# Add intelligence extraction
await extract_insight(
    domain="orders",
    operation="process_order",
    outcome="success" if result.ok else "failure",
    context={
        "order_value": order.total,
        "customer_segment": order.customer.segment,
        "time_of_day": datetime.now().hour,
        "items_count": len(order.items)
    }
)
```

### Pattern 2: Decision Enhancement

Before making a decision, query accumulated intelligence:

```python
# Before: Static logic
discount = 10 if customer.is_new else 0

# After: Intelligence-informed logic
insights = await query_intelligence(
    domain="pricing",
    context={"customer_segment": customer.segment}
)
# insights might return: "New customers in segment B respond
# better to free shipping than percentage discounts"
discount = calculate_optimal_offer(customer, insights)
```

### Pattern 3: Automated Monitoring

Hook into your logging or monitoring to automatically extract insights:

```python
# In your error handler
@app.exception_handler(Exception)
async def handle_error(request, exc):
    await extract_insight(
        domain="errors",
        operation=request.url.path,
        outcome="error",
        context={
            "error_type": type(exc).__name__,
            "endpoint": request.url.path,
            "method": request.method,
            "hour": datetime.now().hour
        }
    )
    raise exc
```

---

## Schema

### Insight Object

```json
{
  "id": "string — unique identifier",
  "domain": "string — knowledge domain (e.g., 'onboarding', 'pricing')",
  "pattern": "string — human-readable description of the pattern",
  "confidence": "float 0-1 — how confident we are this pattern holds",
  "evidence_count": "int — number of observations supporting this",
  "first_seen": "datetime — when pattern was first detected",
  "last_confirmed": "datetime — when pattern was last validated",
  "contradictions": "int — number of observations contradicting this",
  "actionable": "bool — whether this insight suggests a specific action",
  "recommendation": "string — suggested action based on this insight",
  "tags": ["array", "of", "tags"],
  "source_operations": ["list of operation IDs that generated this insight"],
  "status": "active | declining | deprecated"
}
```

### Domain Intelligence File

```json
{
  "domain": "user_onboarding",
  "description": "Insights about user signup, activation, and early retention",
  "insight_count": 34,
  "avg_confidence": 0.82,
  "last_updated": "2026-02-25T14:30:00Z",
  "top_insights": ["insight_847", "insight_623", "insight_901"],
  "insights": [...]
}
```

### Relationships File

```json
{
  "cross_domain_patterns": [
    {
      "domains": ["onboarding", "pricing"],
      "pattern": "Users who complete onboarding within 10 min are 4x less price-sensitive",
      "confidence": 0.76,
      "evidence_count": 89
    }
  ]
}
```

---

## Configuration

```json
{
  "intelligence_loop": {
    "store_path": "intelligence/",
    "domains": ["auto"],
    "extraction_model": "sonnet",
    "report_model": "sonnet",
    "min_confidence_threshold": 0.6,
    "max_insights_per_domain": 100,
    "deprecation_threshold_days": 90,
    "auto_extract": false,
    "report_schedule": "weekly",
    "report_output": "intelligence/reports/",
    "cross_domain_analysis": true
  }
}
```

| Setting | Default | Description |
|---------|---------|-------------|
| `store_path` | `intelligence/` | Where domain intelligence files are stored |
| `domains` | `["auto"]` | Auto-detect domains or specify explicitly |
| `extraction_model` | `sonnet` | Model for insight extraction |
| `min_confidence_threshold` | `0.6` | Below this, insights are marked "low confidence" |
| `max_insights_per_domain` | `100` | Prune lowest-confidence insights above this |
| `deprecation_threshold_days` | `90` | Insights not confirmed in N days marked "declining" |
| `auto_extract` | `false` | Automatically extract insights from PostToolUse hooks |
| `cross_domain_analysis` | `true` | Look for patterns that span multiple domains |

---

## Real-World Examples

### Example 1: E-Commerce Platform

After 6 months of Intelligence Loop tracking order operations:

```
DOMAIN: order_fulfillment (89 insights)

Top insight (confidence: 0.94):
  "Orders placed between 6-8 PM have 23% higher return rates.
   These orders correlate with impulse purchases — average browse
   time is 2.1 minutes vs 8.7 minutes for low-return orders."

  Recommendation: Add a "Save for later" prompt for users with
  browse time under 3 minutes during evening hours.

  Impact if implemented: Estimated 12% reduction in returns,
  saving ~$4,200/month at current volume.
```

### Example 2: Developer Platform

After 3 months tracking API usage:

```
DOMAIN: api_reliability (43 insights)

Top insight (confidence: 0.91):
  "The /search endpoint fails 3.2x more often when query length
   exceeds 500 characters. Root cause: upstream provider has an
   undocumented character limit. All failures return 500, not 400."

  Recommendation: Add client-side query truncation at 450 chars
  with user notification. Return 400 instead of letting upstream
  500 propagate.

  Impact if implemented: Eliminates ~340 errors/week.
```

### Example 3: SaaS Platform

After tracking user behavior:

```
DOMAIN: user_activation (56 insights)

Cross-domain pattern (confidence: 0.87):
  Domains: [user_activation, support_tickets]
  
  "Users who submit a support ticket within 48 hours of signup
   have 2.8x higher 90-day retention than users who don't engage
   with support. The ticket itself doesn't matter — it's a signal
   of investment in the platform."

  Recommendation: Add a proactive "How's it going?" check-in
  message at 24 hours that encourages a reply. Even a complaint
  is a positive retention signal.
```

---

## How It Compounds

This is the key insight: **Intelligence Loop doesn't just accumulate facts — it builds a compounding advantage.**

Month 1: Generic insights. "Users prefer X over Y."
Month 3: Domain-specific patterns. "Segment A users prefer X on Tuesdays."  
Month 6: Cross-domain intelligence. "Segment A users who did X on Tuesday and then Y within 48 hours are your highest-LTV cohort."
Month 12: Predictive capability. "Based on 10,000+ tracked operations, we predict this new feature will increase activation by 15-22% for Segment A, but may decrease retention in Segment B by 8%."

No competitor can copy this. It's built from YOUR operational data over YOUR timeframe. The longer you run it, the wider your intelligence moat.

---

## Comparison

| Feature | Intelligence Loop | claude-flow | Custom analytics |
|---------|------------------|-------------|-----------------|
| Drop-in pattern (no infra) | ✅ | ❌ (full platform) | ❌ (build from scratch) |
| Domain-organized knowledge | ✅ | ❌ | ❌ |
| Cross-domain pattern detection | ✅ | ❌ | ❌ |
| Automated insight extraction | ✅ | Partial | ❌ |
| Weekly intelligence reports | ✅ | ❌ | ❌ |
| Works with Claude Code | ✅ | ✅ | ❌ |
| Confidence scoring + pruning | ✅ | ❌ | ❌ |
| Zero external dependencies | ✅ | ❌ | Varies |

---

## Roadmap

- [ ] **SQL adapter**: Store intelligence in PostgreSQL/SQLite instead of JSON files
- [ ] **Vector search**: Semantic search over accumulated insights
- [ ] **A/B test integration**: Track which recommendations actually improve outcomes
- [ ] **Dashboard**: Visual intelligence explorer
- [ ] **Multi-tenant**: Isolated intelligence stores per tenant/client
- [ ] **Export/Import**: Share anonymized intelligence patterns between projects
- [ ] **Anomaly detection**: Alert when patterns suddenly break

---

## Philosophy

**Every platform should get smarter over time.** Not through expensive ML pipelines or data science teams, but through a simple feedback loop: observe outcomes, extract patterns, apply learnings, repeat.

Intelligence Loop is deliberately simple. It's JSON files and AI prompts, not a database cluster. It's a pattern you can understand in 10 minutes and integrate in an hour. The sophistication comes from the compounding — not the infrastructure.

The best moat in software isn't code. It's accumulated intelligence that no competitor can replicate without running the same operations over the same timeframe.

---

## Contributing

We welcome contributions! Key areas:

- **Domain templates**: Pre-built insight schemas for common domains (e-commerce, SaaS, API platforms)
- **Integration examples**: How to plug Intelligence Loop into Django, Express, Rails, etc.
- **Visualization**: Dashboard or reporting tools for intelligence stores
- **Adapters**: SQL, vector DB, or other storage backends

---

## License

MIT — Use it, modify it, build your moat with it. Star if your platform is about to get a lot smarter.

---

<p align="center">
  Built with 🧠 by <a href="https://github.com/saiko-intelligence">Saiko Intelligence</a>
  <br>
  <sub>From the team that built <a href="https://github.com/saiko-intelligence/advocate">Advocate</a> — because a platform that learns is a platform that wins.</sub>
</p>
