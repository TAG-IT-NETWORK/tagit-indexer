# Indexer review guide

Review the exact PR head against the current base in two separate passes, one for correctness and one for security. Repeat both if either revision changes.
Keep sensitive findings private under the [reporting policy](https://github.com/TAG-IT-NETWORK/.github/blob/main/SECURITY.md). Omit findings and secrets from PRs, issues, logs and artifacts.

## Code Review Rules

- Check event names, argument types and indexed fields against the corresponding ABI. Keep chain, address and starting block consistent with the intended network.
- Review entity identifiers, amount precision and relationships. Check that repeated events and separate log entries produce the intended state.

## Validation

Use synthetic logs to exercise changed mappings, missing related entities and repeated events. Verify code generation, build and tests against the current manifest and package scripts.
Use synthetic data and existing free tools only. Never sign, deploy or publish during review. Record what passed and what could not run.
