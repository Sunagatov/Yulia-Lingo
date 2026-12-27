# AI coding principles

Before implementing, refactoring or reviewing code, read and apply the
[AI coding principles](docs/coding-principles.md).
Keep changes focused, preserve concurrent edits and verify the result with
the relevant project checks.

## Public repository safety

- Never write secrets or real users' private data to this repository, even
  temporarily. This includes passwords, tokens, private keys, connection
  strings with credentials, chat IDs, messages, contact details and dumps.
  Keep them out of logs, screenshots, build artifacts and GitHub discussions.
- Use secret references and inject credentials at runtime. Keep server secrets
  out of client bundles. Use clearly fake placeholders and synthetic data in
  examples, tests, fixtures and migrations.
- Before committing, check staged changes and new files. Before pushing, check
  every outgoing commit. Run the project's secret scanner if available. If in
  doubt, stop the commit or push and report privately without quoting values.
  Flag exposed credentials for immediate revocation and rotation.
