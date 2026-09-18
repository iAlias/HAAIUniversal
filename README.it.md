# HA AI Universal

**Un'unica API per governarle tutte — un bridge multi-LLM per Home Assistant.**

[![HACS Validation](https://github.com/iAlias/HA-AI-Universal/actions/workflows/hacs.yaml/badge.svg)](https://github.com/iAlias/HA-AI-Universal/actions/workflows/hacs.yaml)
[![Hassfest Validation](https://github.com/iAlias/HA-AI-Universal/actions/workflows/hassfest.yaml/badge.svg)](https://github.com/iAlias/HA-AI-Universal/actions/workflows/hassfest.yaml)
[![Python](https://img.shields.io/badge/Python-3.9%2B-3776ab)](https://www.python.org/)
[![Home Assistant](https://img.shields.io/badge/Home%20Assistant-2024.1%2B-41bdf5)](https://www.home-assistant.io/)
[![Licenza](https://img.shields.io/badge/licenza-MIT-green)](LICENSE)

🇬🇧 [Read in English](README.md)

HA AI Universal è un'integrazione personalizzata per [Home Assistant](https://www.home-assistant.io/) che racchiude diversi provider di intelligenza artificiale dietro **un'unica API uniforme**. Invece di collegare le tue automazioni, l'agente di conversazione o gli AI Task a un singolo fornitore, parli con `ha_ai_universal`, che a sua volta parla con il provider configurato — con fallback automatico su quello successivo se una richiesta fallisce.

La stessa logica è pubblicata anche come pacchetto Python autonomo, **`universal-ai`**, utilizzabile al di fuori di Home Assistant in qualsiasi script o servizio.

---

## Indice

- [Funzionalità](#funzionalità)
- [Provider supportati](#provider-supportati)
- [Installazione](#installazione)
- [Configurazione](#configurazione)
- [Uso come agente di conversazione](#uso-come-agente-di-conversazione)
- [Esempi di AI Task](#esempi-di-ai-task)
- [Uso della libreria Python](#uso-della-libreria-python)
- [Architettura](#architettura)
- [Debug](#debug)
- [Ambiente di sviluppo](#ambiente-di-sviluppo)
- [Requisiti](#requisiti)
- [Licenza](#licenza)

---

## Funzionalità

- **Interfaccia unificata** — un'unica chiamata `ask()` / `stream()` indipendentemente dal provider che risponde
- **Fallback automatico** — se il provider attivo fallisce, il router prova gli altri in ordine (`ChatGPT → Gemini → Claude → Perplexity → Copilot`) finché uno non ha successo
- **Piattaforma Conversation di Home Assistant** — utilizzabile come agente di conversazione dietro un assistente vocale
- **Piattaforma AI Task di Home Assistant** — utilizzabile come entità dietro le azioni `ai_task.generate_data`
- **Cambio provider a runtime** — cambia il provider attivo senza riavviare
- **Risposte in streaming** — output token per token dove il provider lo supporta

## Provider supportati

| Provider       | Modulo          | Variabile d'ambiente per la chiave API |
| -------------- | --------------- | ---------------------------------------- |
| ChatGPT        | `openai.py`     | `OPENAI_API_KEY`     |
| Gemini         | `gemini.py`     | `GEMINI_API_KEY`     |
| Claude         | `claude.py`     | `ANTHROPIC_API_KEY`  |
| Perplexity AI  | `perplexity.py` | `PERPLEXITY_API_KEY` |
| GitHub Copilot | `copilot.py`    | `COPILOT_API_KEY`    |

Ogni provider implementa un'interfaccia comune `BaseProvider` (`generate()`, `stream()`, `healthcheck()`), quindi aggiungerne uno nuovo significa semplicemente aggiungere un nuovo adapter — vedi [Architettura](#architettura).

---

## Installazione

L'integrazione può essere installata manualmente oppure tramite [HACS](https://hacs.xyz/).

### Tramite HACS

[![Apri la tua istanza di Home Assistant e apri un repository all'interno della Home Assistant Community Store.](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=iAlias&repository=HA-AI-Universal&category=integration)

### Installazione manuale

1. Scarica la cartella `custom_components/ha_ai_universal` da questo repository.
2. Copiala nella directory `config/custom_components/` della tua installazione di Home Assistant.
3. Riavvia Home Assistant.

---

## Configurazione

Imposta la o le chiavi API del o dei provider che vuoi usare come variabili d'ambiente **prima** di avviare Home Assistant:

| Variabile             | Provider                               | Dove ottenere la chiave                                              |
| --------------------- | --------------------------------------- | ---------------------------------------------------------------------- |
| `OPENAI_API_KEY`      | ChatGPT                                 | [Chiavi API OpenAI](https://platform.openai.com/api-keys)             |
| `GEMINI_API_KEY`      | Gemini                                   | [Google AI Studio](https://aistudio.google.com/app/apikey)            |
| `ANTHROPIC_API_KEY`   | Claude                                   | [Console Anthropic](https://console.anthropic.com/settings/keys)      |
| `PERPLEXITY_API_KEY`  | Perplexity AI                           | [Chiavi API Perplexity](https://www.perplexity.ai/account/api/keys)   |
| `COPILOT_API_KEY`     | GitHub Copilot                          | [Impostazioni GitHub](https://github.com/settings/tokens)             |
| `AI_PROVIDER`         | Provider attivo predefinito (`openai`)  | —                                                                       |

Sono necessarie solo le chiavi dei provider che intendi effettivamente usare. `AI_PROVIDER` seleziona quale sia attivo di default; può anche essere cambiato a runtime (vedi [Uso della libreria Python](#uso-della-libreria-python)).

## Uso come agente di conversazione

1. Vai su **Impostazioni → Assistenti vocali** in Home Assistant, oppure usa la scorciatoia qui sotto.

   [![Apri la tua istanza di Home Assistant e mostra i tuoi assistenti vocali.](https://my.home-assistant.io/badges/voice_assistants.svg)](https://my.home-assistant.io/redirect/voice_assistants/)

2. Seleziona **Aggiungi assistente**.
3. Assegna un nome all'assistente e scegli uno dei modelli **HA AI Universal** come **Agente di conversazione**.
4. Personalizza le altre impostazioni dell'assistente come preferisci.

## Esempi di AI Task

HA AI Universal espone un'entità `ai_task.ha_ai_universal` richiamabile da automazioni o script tramite `ai_task.generate_data`.

### Generare una breve descrizione del meteo

```yaml
action: ai_task.generate_data
data:
  task_name: Weather Description
  entity_id: ai_task.ha_ai_universal
  instructions: >-
    Based on this {{ states.weather.home }} create a short weather
    description (ONLY ONE SENTENCE).
```

### Richiedere una code review

```yaml
action: ai_task.generate_data
data:
  task_name: Code Review
  entity_id: ai_task.ha_ai_universal
  instructions: >-
    Review the following code and suggest improvements.
```

---

## Uso della libreria Python

La logica di instradamento tra provider che alimenta l'integrazione è pubblicata anche come pacchetto autonomo.

```bash
pip install universal-ai
```

```python
from uai import ai

response = ai.ask("Write a REST API in Python")
print(response)
```

### Cambiare provider a runtime

```python
ai.use("gemini")
ai.ask("Hello!")
```

### Superficie dell'API

```python
ai.ask(prompt)          # genera una risposta, con fallback automatico
ai.stream(prompt)        # esegue lo streaming di una risposta
ai.use(provider_name)    # cambia il provider attivo
```

---

## Architettura

```
User
 ↓
AI Router
 ↓
Provider Adapter
 ↓
Provider API
```

L'`AIRouter` (`uai/router.py`) è il punto d'ingresso unico: mantiene un'istanza di adapter per ogni provider, tiene traccia di quello attivo (letto da `AI_PROVIDER`, default `openai`) e in `ask()` chiama il `generate()` del provider attivo. Se questa chiamata solleva un'eccezione, il router registra un avviso e prova i provider rimanenti nell'ordine del dizionario finché uno non ha successo, sollevando `RuntimeError("All providers failed")` solo se falliscono tutti. `stream()` chiama direttamente il provider attivo, senza fallback.

Ogni provider implementa lo stesso contratto `BaseProvider`:

- `generate(prompt)` — restituisce una risposta testuale completa
- `stream(prompt)` — restituisce la risposta in modo incrementale
- `healthcheck()` — segnala se il provider è al momento raggiungibile

Per maggiori dettagli vedi [`docs/architecture.md`](docs/architecture.md) e [`docs/providers.md`](docs/providers.md).

---

## Debug

Per ottenere log dettagliati dall'integrazione, aggiungi questo al file `configuration.yaml` di Home Assistant:

```yaml
logger:
  default: warning
  logs:
    custom_components.ha_ai_universal: debug
    uai: debug
```

## Ambiente di sviluppo

```bash
git clone https://github.com/iAlias/HA-AI-Universal.git
cd HA-AI-Universal
pip install -e ".[dev]"
```

I test si trovano in `tests/` e si eseguono con `pytest` (`pytest-cov` è incluso tra le dipendenze di sviluppo per i report di copertura).

## Requisiti

- Home Assistant **2024.1.0** o successivo (per l'integrazione personalizzata)
- Python **3.9+** (per la libreria autonoma `universal-ai`)
- Almeno una chiave API valida per un provider supportato

## Licenza

[MIT](LICENSE) © 2026 Antonio
