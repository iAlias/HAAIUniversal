# HA AI Universal

**One API to rule all AIs — a multi-LLM bridge for Home Assistant.**

[![HACS Validation](https://github.com/iAlias/HA-AI-Universal/actions/workflows/hacs.yaml/badge.svg)](https://github.com/iAlias/HA-AI-Universal/actions/workflows/hacs.yaml)
[![Hassfest Validation](https://github.com/iAlias/HA-AI-Universal/actions/workflows/hassfest.yaml/badge.svg)](https://github.com/iAlias/HA-AI-Universal/actions/workflows/hassfest.yaml)
[![Python](https://img.shields.io/badge/Python-3.9%2B-3776ab)](https://www.python.org/)
[![Home Assistant](https://img.shields.io/badge/Home%20Assistant-2024.1%2B-41bdf5)](https://www.home-assistant.io/)
[![License](https://img.shields.io/badge/license-MIT-green)](LICENSE)

🇮🇹 [Leggi in italiano](README.it.md)

HA AI Universal is a [Home Assistant](https://www.home-assistant.io/) custom integration that wraps several AI providers behind **one unified API**. Instead of wiring your automations, conversation agent or AI Tasks to a single vendor, you talk to `ha_ai_universal`, and it talks to whichever provider is configured — with automatic fallback to the next one if a request fails.

The same logic is also published as a standalone Python package, **`universal-ai`**, so it can be used outside of Home Assistant in any script or service.

---

## Contents

- [Features](#features)
- [Supported providers](#supported-providers)
- [Installation](#installation)
- [Configuration](#configuration)
- [Using it as a conversation agent](#using-it-as-a-conversation-agent)
- [AI Task examples](#ai-task-examples)
- [Python library usage](#python-library-usage)
- [Architecture](#architecture)
- [Debugging](#debugging)
- [Development environment](#development-environment)
- [Requirements](#requirements)
- [License](#license)

---

## Features

- **Unified interface** — a single `ask()` / `stream()` call regardless of which provider answers
- **Automatic fallback** — if the active provider fails, the router walks through the others in order (`ChatGPT → Gemini → Claude → Perplexity → Copilot`) until one succeeds
- **Home Assistant Conversation platform** — usable as the conversation agent behind a Voice Assistant
- **Home Assistant AI Task platform** — usable as the entity behind `ai_task.generate_data` actions
- **Runtime provider switching** — change the active provider without restarting
- **Streaming responses** — token-by-token output where the provider supports it

## Supported providers

| Provider       | Module        | API key environment variable |
| -------------- | ------------- | ----------------------------- |
| ChatGPT        | `openai.py`     | `OPENAI_API_KEY`     |
| Gemini         | `gemini.py`     | `GEMINI_API_KEY`     |
| Claude         | `claude.py`     | `ANTHROPIC_API_KEY`  |
| Perplexity AI  | `perplexity.py` | `PERPLEXITY_API_KEY` |
| GitHub Copilot | `copilot.py`    | `COPILOT_API_KEY`    |

Each provider implements a common `BaseProvider` interface (`generate()`, `stream()`, `healthcheck()`), so adding a new one only means adding a new adapter — see [Architecture](#architecture).

---

## Installation

The integration can be installed manually or through [HACS](https://hacs.xyz/).

### Via HACS

[![Open your Home Assistant instance and open a repository inside the Home Assistant Community Store.](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=iAlias&repository=HA-AI-Universal&category=integration)

### Manual installation

1. Download the `custom_components/ha_ai_universal` folder from this repository.
2. Copy it into your Home Assistant `config/custom_components/` directory.
3. Restart Home Assistant.

---

## Configuration

Set the API key(s) for the provider(s) you want to use as environment variables **before** starting Home Assistant:

| Variable              | Provider                              | Where to get a key                                                 |
| --------------------- | -------------------------------------- | ------------------------------------------------------------------- |
| `OPENAI_API_KEY`      | ChatGPT                                | [OpenAI API keys](https://platform.openai.com/api-keys)             |
| `GEMINI_API_KEY`      | Gemini                                  | [Google AI Studio](https://aistudio.google.com/app/apikey)          |
| `ANTHROPIC_API_KEY`   | Claude                                  | [Anthropic Console](https://console.anthropic.com/settings/keys)    |
| `PERPLEXITY_API_KEY`  | Perplexity AI                          | [Perplexity API keys](https://www.perplexity.ai/account/api/keys)   |
| `COPILOT_API_KEY`     | GitHub Copilot                         | [GitHub Settings](https://github.com/settings/tokens)               |
| `AI_PROVIDER`         | Default active provider (`openai`)     | —                                                                    |

Only the keys for the providers you actually intend to use are required. `AI_PROVIDER` selects which one is active by default; it can also be switched at runtime (see [Python library usage](#python-library-usage)).

## Using it as a conversation agent

1. Go to **Settings → Voice assistants** in Home Assistant, or use the shortcut below.

   [![Open your Home Assistant instance and show your voice assistants.](https://my.home-assistant.io/badges/voice_assistants.svg)](https://my.home-assistant.io/redirect/voice_assistants/)

2. Select **Add assistant**.
3. Give the assistant a name and choose one of the **HA AI Universal** models as the **Conversation agent**.
4. Adjust the assistant's other settings as desired.

## AI Task examples

HA AI Universal exposes an `ai_task.ha_ai_universal` entity you can call from automations or scripts via `ai_task.generate_data`.

### Generating a short description of the weather

```yaml
action: ai_task.generate_data
data:
  task_name: Weather Description
  entity_id: ai_task.ha_ai_universal
  instructions: >-
    Based on this {{ states.weather.home }} create a short weather
    description (ONLY ONE SENTENCE).
```

### Asking for a code review

```yaml
action: ai_task.generate_data
data:
  task_name: Code Review
  entity_id: ai_task.ha_ai_universal
  instructions: >-
    Review the following code and suggest improvements.
```

---

## Python library usage

The provider-routing logic that powers the integration is also published as a standalone package.

```bash
pip install universal-ai
```

```python
from uai import ai

response = ai.ask("Write a REST API in Python")
print(response)
```

### Switching provider at runtime

```python
ai.use("gemini")
ai.ask("Hello!")
```

### API surface

```python
ai.ask(prompt)          # generate a response, with automatic fallback
ai.stream(prompt)        # stream a response
ai.use(provider_name)    # switch the active provider
```

---

## Architecture

```
User
 ↓
AI Router
 ↓
Provider Adapter
 ↓
Provider API
```

The `AIRouter` (`uai/router.py`) is the single entry point: it holds one adapter instance per provider, keeps track of the active one (read from `AI_PROVIDER`, default `openai`), and on `ask()` calls the active provider's `generate()`. If that call raises, the router logs a warning and walks the remaining providers in dictionary order until one succeeds, raising `RuntimeError("All providers failed")` only if every one of them fails. `stream()` calls the active provider directly, without fallback.

Every provider implements the same `BaseProvider` contract:

- `generate(prompt)` — return a complete text response
- `stream(prompt)` — yield a response incrementally
- `healthcheck()` — report whether the provider is currently reachable

See [`docs/architecture.md`](docs/architecture.md) and [`docs/providers.md`](docs/providers.md) for further detail.

---

## Debugging

To get verbose logs from the integration, add this to your Home Assistant `configuration.yaml`:

```yaml
logger:
  default: warning
  logs:
    custom_components.ha_ai_universal: debug
    uai: debug
```

## Development environment

```bash
git clone https://github.com/iAlias/HA-AI-Universal.git
cd HA-AI-Universal
pip install -e ".[dev]"
```

Tests live under `tests/` and run with `pytest` (`pytest-cov` is included as a dev dependency for coverage reports).

## Requirements

- Home Assistant **2024.1.0** or newer (for the custom integration)
- Python **3.9+** (for the standalone `universal-ai` library)
- At least one valid API key for a supported provider

## License

[MIT](LICENSE) © 2026 Antonio
