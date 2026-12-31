# Skills

Public agent skills. Each one is a folder in `skills/`, named after the skill.

- Treat everything here as public: no secrets, private hostnames, server paths, account IDs or personal setup. Those belong in the user's own `AGENTS.md`.
- The maintainer's agents load these folders directly, so an edit here is live for them straight away.
- Adding a skill → add a row to the table in `README.md`.
- No version tags: the installer takes the latest `main`.
- Keep working notes in a git-ignored `notes/` folder.
