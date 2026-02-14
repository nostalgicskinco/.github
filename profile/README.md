# Nostalgic Skin Co. — Open-Source AI Infrastructure

## The problem

AI agents can send emails, approve actions, move money, and change data autonomously. But when something goes wrong, most organizations cannot reconstruct what the AI saw or why it made that decision.

There is no flight recorder for AI systems. **We're building one.**

## What this is

An open-source **accountability infrastructure** for AI — a set of Go libraries, OTel processors, and tools that together form a tamper-evident audit trail for every decision an autonomous system makes.

Not dashboards. Not logging. **A system of record.**

```
┌─────────────┐       ┌──────────────────────┐       ┌─────────────┐
│  Your Agent │──────▶│  AIR Blackbox Gateway │──────▶│  LLM Provider│
└─────────────┘       └──────────┬───────────┘       └─────────────┘
                                 │
                    ┌────────────┼────────────┐
                    ▼            ▼            ▼
              ┌──────────┐ ┌──────────┐ ┌──────────┐
              │  Vault   │ │  OTel    │ │  AIR     │
              │ (content)│ │ Collector│ │ Records  │
              └──────────┘ └────┬─────┘ └──────────┘
                                │
                         ┌──────┴──────┐
                         │  Replay +   │
                         │  Regression │
                         └─────────────┘
```

## Architecture

### 🔴 The Gateway (start here)

| Repo | What it does |
|---|---|
| **[air-blackbox-gateway](https://github.com/nostalgicskinco/air-blackbox-gateway)** | OpenAI-compatible proxy — assigns `run_id`, vaults content, emits OTel spans, writes AIR audit records. **The spine.** |

### 🟡 The Recording Layer

| Repo | What it does |
|---|---|
| [genai-semantic-normalizer](https://github.com/nostalgicskinco/genai-semantic-normalizer) | OTel processor — normalizes vendor attributes to `gen_ai.*` semantic conventions |
| [prompt-vault-processor](https://github.com/nostalgicskinco/prompt-vault-processor) | OTel processor — offloads prompts/responses to encrypted storage, leaves references in traces |
| [opentelemetry-collector-processor-genai](https://github.com/nostalgicskinco/opentelemetry-collector-processor-genai) | OTel processor — PII redaction, token/cost extraction, runaway loop detection |
| [genai-cost-slo](https://github.com/nostalgicskinco/genai-cost-slo) | OTel connector — derives cost metrics, budget alerts, and SLOs from GenAI spans |

### 🟢 The Replay + Testing Layer

| Repo | What it does |
|---|---|
| [agent-vcr](https://github.com/nostalgicskinco/agent-vcr) | Record/replay/diff agent runs — portable cassette format for CI regression testing |
| [trace-regression-harness](https://github.com/nostalgicskinco/trace-regression-harness) | Policy-as-code assertions over traces — tool guards, token budgets, PII detection |

### 🔵 The Governance Layer

| Repo | What it does |
|---|---|
| [mcp-policy-gateway](https://github.com/nostalgicskinco/mcp-policy-gateway) | Reverse proxy for MCP servers — auth, rate limits, tool allowlists, audit logs |
| [mcp-security-scanner](https://github.com/nostalgicskinco/mcp-security-scanner) | Static + dynamic security scanning for MCP servers (SARIF output) |
| [agent-tool-sandbox](https://github.com/nostalgicskinco/agent-tool-sandbox) | Sandboxed execution for untrusted tool calls — network/FS isolation + OTel audit |
| [aibom-policy-engine](https://github.com/nostalgicskinco/aibom-policy-engine) | AI Bill of Materials policy engine — enforce model pinning, provider restrictions |
| [runtime-aibom-emitter](https://github.com/nostalgicskinco/runtime-aibom-emitter) | Generate AI BOMs from runtime OTel traces — what models/tools actually ran |

## Quick start

```bash
git clone https://github.com/nostalgicskinco/air-blackbox-gateway
cd air-blackbox-gateway
cp .env.example .env   # add your OPENAI_API_KEY
docker compose up --build
```

Then make a call, view traces in Jaeger, and replay the run. Five minutes to "flight recorder for AI."

## Principles

- **Pure Go** — every repo, no exceptions
- **OTel-native** — standard telemetry, no vendor lock-in
- **Privacy by default** — traces contain references, never raw content
- **Tamper-evident** — SHA-256 checksums on every vaulted artifact
- **AGPL-3.0** — open source with commercial licensing available

---

*"Show me exactly what the AI saw and why it made that decision."*
*That's the question this project answers.*
