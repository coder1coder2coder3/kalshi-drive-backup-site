# Repository instructions

## Shared coding-agent defaults

- For parallel changes, use a separate checkout/worktree and branch per task. Use per-session ports and scratch data, never shared writable production state. Verify the actual revision and tests; keep deployment approval separate.
- Prefer squash merge when a PR is ready and authorized. Honor required checks and the configured merge queue; do not bypass them. If squash is unavailable, ask before changing methods.
- Tag tested source releases with a new annotated version tag. Do not move published tags or treat a tag as proof of rollout. Keep agent account preferences, credentials, permission overrides, and synchronization jobs outside repository configuration.

GitHub Pages publishes this site from the configured branch. The dated Git tag labels the published site source; it does not deploy or change the backup job.
