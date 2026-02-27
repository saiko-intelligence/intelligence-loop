# /intel status

Show the health and coverage of the intelligence store.

## Usage

```
/intel status
```

## Instructions

Read `intelligence/meta.json` and all domain files, then display:

```
🧠 INTELLIGENCE LOOP STATUS

Store: intelligence/
Initialized: {date}
Last report: {date}

Domains:
  📊 user_onboarding    — 34 insights (avg confidence: 0.82) ✅ healthy
  📊 api_reliability     — 21 insights (avg confidence: 0.79) ✅ healthy
  📊 pricing             — 18 insights (avg confidence: 0.71) ⚠️ low evidence
  📊 content_engagement  — 56 insights (avg confidence: 0.85) ✅ healthy

Totals:
  Insights: 129 active | 8 declining | 3 deprecated
  Cross-domain patterns: 7
  Total extractions: 2,341
  Reports generated: 12

Health:
  ✅ All domains updated within last 7 days
  ⚠️ 'pricing' domain has low average confidence — needs more data
  ❌ No insights for: error_handling, security

Next: Run /intel report to generate this week's intelligence report.
```

If the intelligence store doesn't exist, show:
```
Intelligence Loop not initialized. Run /intel init to get started.
```
