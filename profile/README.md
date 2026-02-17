# AIR — Accountability Infrastructure for AI

**Your AI agent just made a decision. Can you prove what it saw, what it decided, and why?**

We're building the flight recorder for AI systems. Open source. Apache-2.0. 15 repos. 200+ tests.

```python
from openai import OpenAI
import air

client = air.air_wrap(OpenAI())  # Every AI decision is now recorded.
```

```
Visibility (what happened)
  → Detection (something is wrong)
    → Prevention (stop it automatically)
      → Optimization (make it better)
        → Trust (prove it to regulators)
```

## The Stack

### Start Here

| Repo | Language | What It Does |
|---|---|---|
| **[air-blackbox-gateway](https://github.com/nostalgicskinco/air-blackbox-gateway)** | Go | The spine — OpenAI-compatible proxy, vault, HMAC audit chain, SOC 2 + ISO 27001 compliance |
| **[air-sdk-python](https://github.com/nostalgicskinco/air-sdk-python)** | Python | One-line integrations for OpenAI, LangChain, CrewAI |
| **[air-platform](https://github.com/nostalgicskinco/air-platform)** | Docker | Full stack in one command — gateway + MinIO + OTel + Jaeger |

### Core Infrastructure

| Repo | Language | What It Does |
|---|---|---|
| [agent-episode-store](https://github.com/nostalgicskinco/agent-episode-store) | Python | Groups AIR records into replayable task-level episodes |
| [eval-harness](https://github.com/nostalgicskinco/eval-harness) | Python | Replays episodes, scores results, detects regressions |
| [agent-policy-engine](https://github.com/nostalgicskinco/agent-policy-engine) | Python | Risk-tiered autonomy, kill switches, runtime policy enforcement |

### OTel Collector Pipeline

| Repo | Language | What It Does |
|---|---|---|
| [genai-semantic-normalizer](https://github.com/nostalgicskinco/genai-semantic-normalizer) | Go | Normalizes vendor attributes to `gen_ai.*` semantic conventions |
| [prompt-vault-processor](https://github.com/nostalgicskinco/prompt-vault-processor) | Go | Offloads prompts/responses to encrypted storage, leaves references in traces |
| [opentelemetry-collector-processor-genai](https://github.com/nostalgicskinco/opentelemetry-collector-processor-genai) | Go | PII redaction, token/cost metrics, runaway loop detection |

### Replay + Regression Testing

| Repo | Language | What It Does |
|---|---|---|
| [agent-vcr](https://github.com/nostalgicskinco/agent-vcr) | Python | Record/replay/diff agent runs — portable cassettes for CI regression testing |
| [trace-regression-harness](https://github.com/nostalgicskinco/trace-regression-harness) | Python | Policy-as-code assertions over OTel traces — tool guards, token budgets, PII checks |

### Governance

| Repo | Language | What It Does |
|---|---|---|
| [mcp-policy-gateway](https://github.com/nostalgicskinco/mcp-policy-gateway) | Python | Firewall for agent tool access — auth, rate limits, allowlists, audit logs |
| [mcp-security-scanner](https://github.com/nostalgicskinco/mcp-security-scanner) | Python | Security scanning for MCP servers — SARIF output for GitHub code scanning |
| [agent-tool-sandbox](https://github.com/nostalgicskinco/agent-tool-sandbox) | Python | Sandboxed execution for untrusted tool calls — network/FS isolation |
| [aibom-policy-engine](https://github.com/nostalgicskinco/aibom-policy-engine) | Python | AI Bill of Materials — enforce model pinning, provider restrictions, EU AI Act risk |
| [runtime-aibom-emitter](https://github.com/nostalgicskinco/runtime-aibom-emitter) | Python | Generate AIBOMs from runtime traces — what models and tools actually ran |

## Quick Start

```bash
git clone https://github.com/nostalgicskinco/air-blackbox-gateway
cd air-blackbox-gateway
cp .env.example .env   # add your OPENAI_API_KEY
docker compose up --build
```

Five minutes to a flight recorder for AI.

## Why?

Langfuse, Helicone, and Datadog tell you how AI is performing. AIR tells you **what happened and proves it** — to your team, your auditor, or a regulator. Tamper-evident HMAC chains, vault-backed content, 22 SOC 2 + ISO 27001 controls auto-evaluated, signed evidence packages.

Nobody else ships this as open source.

---

Apache-2.0 · Built by [@jasonjshotwell](https://github.com/jasonjshotwell)
