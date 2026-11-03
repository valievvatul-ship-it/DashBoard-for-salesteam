# Codex project guide: Sales Team Dashboard

The default branch currently contains only a README, not a functioning dashboard source tree.
- Do not assume the full dashboard application has been migrated.
- Before implementation, recover the latest source code, data definitions, calculations, and report requirements from the owner's backups or approved sources.
- Do not fabricate sales metrics, customer data, or historical results.
- Preserve original reporting definitions and source lineage when source files become available.

## Working rules
- Treat this Git repository as the source of truth for tracked files. Review existing documentation before edits.
- Make the smallest changes needed; preserve existing functionality and data.
- Do not commit credentials, API keys, production .env files, or personal data.
- Run relevant tests/builds when supported by the environment; report exact commands and failures.
- Do not change production infrastructure, publish releases, or deploy without an explicit request.
- Commit or propose changes only after reviewing the diff.
- Some local-only files, runtime data, and Claude Code chat history may not be present in GitHub.
