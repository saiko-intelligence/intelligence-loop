# /intel extract

Extract insights from an operation outcome.

## Usage

```
/intel extract "Deployed new checkout flow. Conversion rate went from 2.1% to 3.4% over 48 hours."
/intel extract "API endpoint /search failed 47 times today, all between 2-4 PM UTC. Normal volume is ~3 failures/day."
/intel extract "User onboarding completion dropped 12% after we moved the profile step from step 2 to step 4."
```

## Instructions

$ARGUMENTS contains the description of what happened.

1. Parse the description to identify:
   - Domain (e.g., "checkout", "api_reliability", "onboarding")
   - Operation type
   - Outcome (success/failure/metric change)
   - Any contextual variables (time, segment, configuration)

2. Delegate to the `insight-extractor` agent with the parsed information.

3. The agent will:
   - Read existing intelligence for the domain
   - Extract a new insight or update existing ones
   - Check for cross-domain patterns
   - Write results back

4. Show a summary of what was extracted.
