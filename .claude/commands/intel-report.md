# /intel report

Generate a comprehensive intelligence report from all accumulated insights.

## Usage

```
/intel report                # Full weekly report
/intel report --domain api   # Report for a specific domain only
/intel report --brief        # Executive summary only (top 3 findings)
```

## Instructions

Delegate to the `intelligence-reporter` agent.

The agent will:
1. Read all domain intelligence files
2. Compare with the last report (if any)
3. Generate a structured report with new insights, trends, declining patterns, and recommendations
4. Write the report to `intelligence/reports/report_{date}.md`
5. Update `intelligence/meta.json` with the report date

Display the report in the terminal and confirm the file was saved.
