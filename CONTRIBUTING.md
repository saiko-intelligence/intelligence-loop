# Contributing to Intelligence Loop

Thanks for helping platforms get smarter.

## Quick Contributions

**Domain templates**: Pre-built insight schemas for common use cases (e-commerce, SaaS, APIs, content platforms). Add to `templates/domains/`.

**Integration examples**: Show how to plug Intelligence Loop into your framework. Add to `examples/integrations/`.

**Share anonymized insights**: If you've accumulated interesting domain intelligence, anonymize it and share in `examples/`. Helps others bootstrap faster.

## Bigger Contributions

**Storage adapters**: SQLite, PostgreSQL, or vector DB backends instead of JSON files.

**Visualization**: Dashboard or CLI tool for exploring intelligence stores.

**Automated extraction hooks**: PostToolUse hooks that auto-extract insights from operations.

## Rules

1. Keep the core pattern simple. Advanced features go in adapters/plugins.
2. No external dependencies in the core agents.
3. Examples should be realistic, not toy data.
4. Insights should always include numbers — quantify everything.

## License

By contributing, you agree your contributions are MIT licensed.
