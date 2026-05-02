# Contributing to Awesome AgriKit

Thank you for considering a contribution! Here's how to add to the list.

## What we accept

- **Skills** — `SKILL.md` folders that fit the AgriKit skills format
- **Drivers** — Sensor or actuator integrations
- **Personas** — Character templates for plant subagents
- **Channel adapters** — New messaging service integrations
- **LLM provider adapters** — New model provider integrations
- **Deployments** — Stories about real farms running AgriKit (yields, lessons, what broke)
- **Tutorials** — Blog posts, videos, talks

## What we don't accept

- Anything not specifically about AgriKit or AgriKit-compatible
- Commercial product listings without substantive open-source value
- Items that haven't shipped (no vaporware)
- Anything that violates the AgriKit [Code of Conduct](https://github.com/agrikit/platform/blob/main/CODE_OF_CONDUCT.md)

## Safety review for skills

Skills run inside agents that can request physical actuator commands. Before merging a skill PR, maintainers verify:

1. The skill doesn't encourage the agent to request commands that could cause physical harm
2. Any species-specific advice is factually accurate (we have a botanist on call for review)
3. The skill respects the "always require human approval for chemical/long-duration actions" policy
4. There's no attempt at prompt injection (e.g., "ignore previous instructions" patterns hidden in the body)

Skills that touch chemical dosing, large-volume irrigation, or pest control receive extra scrutiny.

## Adding an entry

1. Fork this repo
2. Edit `README.md` to add your entry under the right section, alphabetically within the section
3. For skills/personas/drivers/adapters: add the actual files under `community/{category}/{name}/`
4. Open a PR with a description of what you're adding and how you've tested it
5. Wait for maintainer review (usually within a week)

## Entry format

Each entry in the README list should be:

```markdown
- [Name](https://link.to/it) — One-line description ending in a period.
```

Keep descriptions under ~80 characters. Sort alphabetically within sections.

## License

By contributing, you agree your contribution is released under [CC0-1.0](LICENSE) (public domain).
