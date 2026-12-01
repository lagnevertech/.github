# Contributing

1. Branch from `main` (`feat/…`, `fix/…`, `chore/…`).
2. Keep pull requests small and focused; describe what changed and how you tested it.
3. CI must pass before merge. Pull requests are squash-merged and the branch is deleted.
4. Never commit secrets, keys or student data. Use GitHub secrets and environment variables.
5. Student data is about minors: anonymise it in tests, logs and screenshots.

## Pull request descriptions

Use the organization PR template: explain what changed and why, show before-and-after evidence where possible, and describe merge risk and rollback. State what remains unverified. Retain any extra checks required by the repository.

When Claude Code drafts or revises a PR description, use [Matt Pocock's `pr` skill](https://github.com/mattpocock/skills/blob/main/skills/engineering/pr/SKILL.md). If the skill is unavailable, say so and use the same template. Drafting a description does not authorize a push, merge, or deployment.
