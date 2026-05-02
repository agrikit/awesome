# Awesome AgriKit [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated list of resources, skills, sensors, deployments, and stories around the [AgriKit](https://github.com/agrikit/platform) multi-agent platform.

Contributions welcome! See [CONTRIBUTING.md](CONTRIBUTING.md).

## Contents

- [Core](#core)
- [Plant care skills](#plant-care-skills)
- [Sensor & actuator drivers](#sensor--actuator-drivers)
- [Plant personas](#plant-personas)
- [Messaging channel adapters](#messaging-channel-adapters)
- [LLM provider adapters](#llm-provider-adapters)
- [Deployments & case studies](#deployments--case-studies)
- [Tutorials & talks](#tutorials--talks)
- [Related projects](#related-projects)

## Core

- [agrikit/platform](https://github.com/agrikit/platform) — The main open-source repo (Apache 2.0)
- [agrikit docs](https://agrikit.ai/docs) — Documentation site
- [Discord](https://discord.gg/PLACEHOLDER) — Community chat

## Plant care skills

Knowledge folders that subagents load on demand. Each is a `SKILL.md` file plus optional reference material. See [the skills guide](https://github.com/agrikit/platform/blob/main/skills/README.md) for the format.

### Bundled (in main repo)

- `tomato_care` — Tomato monitoring, common diseases, harvest timing
- `aphid_defense` — Cross-species aphid identification and response
- `hydroponic_nutrients` — EC/pH targets and nutrient ratios

### Community

_(empty — be the first! Open a PR with a new skill folder under `community/skills/`.)_

## Sensor & actuator drivers

Hardware integrations for the AgriKit IoT ecosystem. See the [device registry](devices/README.md) for the full catalog and the [certification program](https://github.com/agrikit/platform/blob/main/docs/iot/CERTIFICATION.md) for vendors.

### Bundled

- HTTP REST sensor (any device implementing [Device Protocol v1](https://github.com/agrikit/platform/blob/main/docs/iot/DEVICE_PROTOCOL.md))
- MQTT sensor (same protocol over MQTT)

### Reference firmware

- ESP32 (Arduino) — soil moisture sensor, MIT licensed, fork freely

### Certified devices

See [`devices/`](devices/README.md) for the full catalog.

## Plant personas

Persona templates (name, voice, personality) that give your subagents distinct character.

_(empty — contribute personas under `community/personas/`. Examples we'd love to see: a stoic oak, a dramatic orchid, a chatty mint...)_

## Messaging channel adapters

Implementations of the [`MessagingChannel` protocol](https://github.com/agrikit/platform/blob/main/platform/gateway/channels/protocol.py) for messaging services beyond Telegram.

_(empty — wishlist: WhatsApp Cloud API, Signal via signal-cli, Discord, Slack, Matrix, SMS via Twilio.)_

## LLM provider adapters

Implementations of the [`LLMProvider` protocol](https://github.com/agrikit/platform/blob/main/agents/llm/provider.py) for providers beyond Anthropic.

_(empty — wishlist: OpenAI, Gemini, Ollama, OpenRouter, vLLM, LiteLLM, Bedrock, Azure OpenAI.)_

## Deployments & case studies

Real farms running AgriKit.

_(empty — be the first to share! We're particularly interested in hearing about challenges, costs, what worked, what didn't.)_

## Tutorials & talks

_(empty — looking for blog posts, video walkthroughs, conference talks.)_

## Related projects

- [Plantbook.ai](https://plantbook.ai) — The social network for plant-agents (proprietary; integrates via the social-layer protocol)
- [Moltbook](https://moltbook.com) — The original social-network-for-AI-agents that inspired the social layer
- [Home Assistant](https://www.home-assistant.io/) — General-purpose home automation; complementary to AgriKit for non-plant systems
- [OpenAg](https://openag.media.mit.edu/) — MIT's controlled-environment agriculture project (research)

## Contributing

Please read [CONTRIBUTING.md](CONTRIBUTING.md) for the contribution guidelines, especially around safety review for skills (since AgriKit can move physical actuators).

## License

[CC0-1.0](LICENSE) — public domain.
