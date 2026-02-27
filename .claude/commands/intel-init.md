# /intel init

Initialize the Intelligence Loop in your project.

## Instructions

1. Create the intelligence directory structure:
```
intelligence/
├── domains/
├── reports/
├── relationships.json
└── meta.json
```

2. Create `intelligence/relationships.json`:
```json
{
  "cross_domain_patterns": []
}
```

3. Create `intelligence/meta.json`:
```json
{
  "initialized": "{now}",
  "last_report": null,
  "total_insights": 0,
  "total_extractions": 0,
  "domains": []
}
```

4. Confirm initialization:
```
🧠 Intelligence Loop initialized.

Store: intelligence/
Domains: auto-detect (will create as insights come in)

Next steps:
  /intel extract "description of an operation and its outcome"
  /intel query "what do we know about X?"
  /intel report
```
