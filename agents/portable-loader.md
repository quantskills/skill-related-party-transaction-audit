Copy this repository to `.cursor/skills/related-party-transaction-audit`, then follow root SKILL.md.

## Runtime entrypoints

Keep the whole repository together. Read [SKILL.md](../SKILL.md) first and use [skill.yml](../skill.yml) for the CLI paths. Run commands from the repository root unless a step explicitly changes directories.

- Codex uses the root declaration and [OpenAI metadata](openai.yaml).
- Claude Code can load the root declaration and follow the development instructions in [开发产物/SKILL.md](../开发产物/SKILL.md).
- Cursor can load the [Cursor rule](cursor-rule.mdc) with the root declaration.
- For Hermes and OpenClaw, register the repository directory as a skill and use the root declaration. Keep all relative paths intact.

Use only authorized data. Keep credentials outside the repository and request explicit approval before making external calls.
