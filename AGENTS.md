# xplex Homebrew tap: instructions for agents

The formula and the cask of xplex. See [README.md](README.md).

## Writing rules

- Documents, comments and commit messages are in English.
- Never put the owner's personal data or personal context in any document: where they live,
  their career, their personal servers or services, companies' private details. Describe
  infrastructure by role ("the non-dedicated development host", "the owner"). The documents
  are read by agents and teams, and may be published.
- Never write secret values in the repository.
- Commit messages follow Conventional Commits: `type(scope): subject`, one type per commit
  ([ADR 0041](https://github.com/xplex-ai/xplex/blob/main/docs/adr/0041-repositories-and-ci.md),
  item 5).
- Product decisions live in the ADRs of `xplex` ([docs/adr](https://github.com/xplex-ai/xplex/blob/main/docs/adr)). Prefer them over any
  other note, memory or assumption.

## Autonomy

The release pipeline updates the formula and the cask. Do not edit them by hand outside a
release ([ADR 0039](https://github.com/xplex-ai/xplex/blob/main/docs/adr/0039-distribution.md)).
