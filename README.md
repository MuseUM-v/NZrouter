<div align="center">

<img src="web/public/logo-nzrouter.png" width="110" height="110" alt="NZrouter Logo" />

# NZrouter — High-Throughput AI Router & Token Saver

**Single-binary Go + Svelte 5 AI gateway with Emerald Carbon UI, multi-tier failover (`Subscription → Cheap → Free`), and 20–40% token savings.**

[![Go](https://img.shields.io/badge/Go-1.24%2B-00ADD8?style=flat-square&logo=go&logoColor=white)](https://go.dev/)
[![Svelte 5](https://img.shields.io/badge/Svelte-5-FF3E00?style=flat-square&logo=svelte&logoColor=white)](https://svelte.dev/)
[![License: MIT](https://img.shields.io/badge/License-MIT-10b981?style=flat-square)](LICENSE)
[![GitHub Repo](https://img.shields.io/badge/GitHub-MuseUM--v%2FNZrouter-0f172a?style=flat-square&logo=github)](https://github.com/MuseUM-v/NZrouter)

[Quick Start](#quick-start) • [Why NZrouter?](#why-nzrouter) • [UI Preview & Screenshots](#ui-preview--screenshots) • [Supported Clients](#supported-ai-coding-clients) • [Architecture](#system-architecture) • [Key Features](#key-features) • [Build from Source](#build-from-source) • [CLI & Ops](#cli--operations) • [License](#license--attribution)

**394** Built-in Providers · **34** OAuth Entries · **32** Free-Tier Providers · **227** Free Models (**24** Keyless) · **20–40%** Token Savings · **1** Single Binary

</div>

---

> **What is NZrouter?**
>
> **NZrouter** is a self-hosted, single-binary LLM gateway and AI router built in **Go** with an embedded **Svelte 5 + Vite + Tailwind CSS 4** dashboard (`Emerald Carbon` edition), listening on port `20128` by default. It exposes OpenAI-compatible (`/v1/chat/completions`, `/v1/responses`), Anthropic Messages (`/v1/messages`), Ollama-compatible, embeddings, **MCP**, and **A2A** endpoints in one lightweight executable.

---

## Why NZrouter?

* **Smart 3-Tier Cascade (`Subscription → Cheap → Free`):** Stop hitting `429 Too Many Requests` mid-refactor or wasting unused monthly quotas. NZrouter routes through your active OAuth/cookie subscriptions first, overflows to low-cost API providers (DeepSeek, Groq, Fireworks, Nebius), and falls back to **227 cataloged free models** (including **24 keyless models**) automatically.
* **20–40% Token Saver Suite:** Built-in **RTK compression**, **50+ per-tool CLI output filters** (`git diff`, `grep`, `docker logs`, `npm install`, `go test`, `terraform plan`, `kubectl`), **GCF/tabular headroom compression**, context squeezing, and output style directives (`Caveman`, `Ponytail`, `ADHD`, `Anti-Slop`) trim noisy tool outputs before they burn upstream tokens.
* **Per-Key Governance & Guardrails:** Create local gateway keys (`sk-...`) with strict **daily USD hard cutoffs**, per-key rate limits, CIDR/IP whitelists, scoped endpoint permissions, SSRF dispatch protection, PII masking, and encrypted credential storage (`Vault`).
* **Multi-Layer Caching & Resilience:** Combines local **Semantic Cache**, upstream **Prompt Cache** passthrough, **Cache-Aware Sticky TTL** routing (up to ~90% cheaper cached input reads), active model health probing, and a 3-tier circuit breaker with automatic tool-call JSON repair.
* **Emerald Carbon Dashboard:** Custom **NZrouter** visual identity featuring an obsidian-emerald dark theme (`#090d10` / `#10b981`), alabaster-mint light mode (`#f2f7f5` / `#047857`), custom **NZ** vector iconography, `NZROUTER // NODE` live status strip, and real-time neural topology view.

---

## UI Preview & Screenshots

### NZrouter — Emerald Carbon Edition

| Dashboard & Live Topology | Login Screen |
| :---: | :---: |
| ![NZrouter Dashboard Emerald Carbon](docs/screenshots/nzrouter-dashboard.png) | ![NZrouter Login Emerald Carbon](docs/screenshots/nzrouter-login.png) |

### Feature Screens (Dark & Light Modes)

| View | Dark Mode | Light Mode |
| :--- | :---: | :---: |
| **Endpoint & API Keys** — manage local `sk-...` gateway keys, budgets, and endpoint URLs | ![Endpoint Dark](docs/screenshots/endpoint.png) | ![Endpoint Light](docs/screenshots/endpoint-light.png) |
| **Providers** — connect OAuth, API-key, web-cookie, and custom OpenAI/Anthropic endpoints | ![Providers Dark](docs/screenshots/providers.png) | ![Providers Light](docs/screenshots/providers-light.png) |
| **Usage Overview** — monitor token volume, cost savings, and provider breakdown | ![Usage Overview Dark](docs/screenshots/usage-overview.png) | ![Usage Overview Light](docs/screenshots/usage-overview-light.png) |
| **Cache & Token Analytics** — track semantic cache hits and RTK compression savings | ![Usage Cache Dark](docs/screenshots/usage-cache.png) | ![Usage Cache Light](docs/screenshots/usage-cache-light.png) |
| **Request Logs** — inspect routed payloads, latencies, and fallback traces | ![Request Logs Dark](docs/screenshots/request-logs.png) | ![Request Logs Light](docs/screenshots/request-logs-light.png) |
| **Settings** — configure security, 2FA/TOTP, TLS stealth, webhooks, and sidebar layout | ![Settings Dark](docs/screenshots/settings.png) | ![Settings Light](docs/screenshots/settings-light.png) |

---

## System Architecture

```text
  AI Coding Clients (Claude Code, Cursor, Codex, Cline, OpenCode, Gemini CLI, OpenClaw)
                                           │
                   http://127.0.0.1:20128/v1 (OpenAI / Anthropic / MCP / A2A)
                                           ▼
┌─────────────────────────────────────────────────────────────────────────────────────┐
│                              NZrouter Single Go Binary                              │
│  ┌────────────────────────┐  ┌────────────────────────┐  ┌───────────────────────┐  │
│  │  Governance & Policy   │→ │   Token Saver Suite    │→ │  Semantic & Prompt    │  │
│  │  • Daily Cost Cutoff   │  │   • RTK Compression    │  │       Caching         │  │
│  │  • Rate Limit / IP WL  │  │   • 50+ Tool Filters   │  │  • Vector Similarity  │  │
│  │  • Guardrails & Vault  │  │   • GCF / Headroom     │  │  • Sticky TTL (~90%)  │  │
│  │  • PII Mask / SSRF Grd │  │   • Tool-Call Repair   │  │  • FastJSON Engine    │  │
│  └────────────────────────┘  └────────────────────────┘  └───────────────────────┘  │
│                                           │                                         │
│                                           ▼                                         │
│  ┌───────────────────────────────────────────────────────────────────────────────┐  │
│  │          Smart Combo Router & Resilience Engine (Model Health Probes)         │  │
│  │   Strategies: Fallback │ Round-Robin │ Sticky TTL │ Capacity │ Fusion │ Auto  │  │
│  └───────────────┬────────────────────────┬────────────────────────┬─────────────┘  │
└──────────────────┼────────────────────────┼────────────────────────┼────────────────┘
                   ▼                        ▼                        ▼
       [Tier 1: Subscription]      [Tier 2: Cheap API]     [Tier 3: Free / Keyless]
         34 OAuth Entries            317 API Providers       227 Free Models across
         11 Web Cookie Providers    (DeepSeek, Groq...)      35 Providers (24 Keyless)
```

---

## Supported AI Coding Clients

NZrouter works out of the box with any OpenAI-compatible, Anthropic-compatible, Responses API, Ollama-compatible, MCP, or A2A client:

<table align="center">
<tbody>
<tr>
<td align="center" width="150"><img src="docs/cli-logos/claude.png" width="56" height="56" alt="Claude Code"/><br/><b>Claude Code</b></td>
<td align="center" width="150"><img src="docs/cli-logos/codex.png" width="56" height="56" alt="OpenAI Codex CLI"/><br/><b>OpenAI Codex CLI</b></td>
<td align="center" width="150"><img src="docs/cli-logos/opencode.png" width="56" height="56" alt="OpenCode"/><br/><b>OpenCode</b></td>
<td align="center" width="150"><img src="docs/cli-logos/cursor.png" width="56" height="56" alt="Cursor"/><br/><b>Cursor</b></td>
</tr>
<tr>
<td align="center" width="150"><img src="docs/cli-logos/antigravity.png" width="56" height="56" alt="Antigravity"/><br/><b>Antigravity</b></td>
<td align="center" width="150"><img src="docs/cli-logos/gemini.png" width="56" height="56" alt="Gemini CLI"/><br/><b>Gemini CLI</b></td>
<td align="center" width="150"><img src="docs/cli-logos/cline.png" width="56" height="56" alt="Cline"/><br/><b>Cline</b></td>
<td align="center" width="150"><img src="docs/cli-logos/roo.png" width="56" height="56" alt="Roo Code"/><br/><b>Roo Code</b></td>
</tr>
<tr>
<td align="center" width="150"><img src="docs/cli-logos/openclaw.png" width="56" height="56" alt="OpenClaw"/><br/><b>OpenClaw</b></td>
<td align="center" width="150"><img src="docs/cli-logos/droid.png" width="56" height="56" alt="Droid"/><br/><b>Droid</b></td>
<td align="center" width="150"><img src="docs/cli-logos/continue.png" width="56" height="56" alt="Continue"/><br/><b>Continue</b></td>
<td align="center" width="150"><img src="docs/cli-logos/amp.png" width="56" height="56" alt="Amp"/><br/><b>Amp</b></td>
</tr>
</tbody>
</table>

> **Tip (`localhost` vs `127.0.0.1`):** Some CLI tools resolve `localhost` to IPv6 `::1` first. If a client fails to connect, use **`http://127.0.0.1:20128`** explicitly.

### Quick Client Snippets

**Claude Code:**
```bash
export ANTHROPIC_BASE_URL="http://127.0.0.1:20128"
export ANTHROPIC_API_KEY="sk-YOUR-NZROUTER-KEY"
claude
```

**Codex CLI / OpenCode / OpenAI-compatible:**
```bash
export OPENAI_BASE_URL="http://127.0.0.1:20128/v1"
export OPENAI_API_KEY="sk-YOUR-NZROUTER-KEY"
```

**Cline / Cursor JSON:**
```json
{
  "apiProvider": "openai-compatible",
  "openAiBaseUrl": "http://127.0.0.1:20128/v1",
  "openAiApiKey": "sk-YOUR-NZROUTER-KEY",
  "openAiModelId": "oc/big-pickle"
}
```

---

## Quick Start

### 1. Build & Run

See [Build from Source](#build-from-source) or launch via Docker:

```bash
git clone https://github.com/MuseUM-v/NZrouter.git
cd NZrouter
docker compose up -d --build
```

### 2. Open the Dashboard & Create a Key

1. Visit **`http://127.0.0.1:20128`** in your browser.
2. Sign in with the default first-time password **`123456`** and change it immediately in **Settings → Profile**.
3. Go to **Endpoint & Keys → Create Key** and copy your local key (`sk-...`).

### 3. Send Your First Test Request (Keyless Free Model)

```bash
curl http://127.0.0.1:20128/v1/chat/completions \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer sk-YOUR-NZROUTER-KEY" \
  -d '{
    "model": "oc/big-pickle",
    "messages": [
      { "role": "user", "content": "Verify NZrouter local gateway on port 20128 in one sentence." }
    ]
  }'
```

---

## Build from Source

### Prerequisites
* **Go `1.24+`**
* **Node.js `20+`** (or **Bun**)

### Step-by-Step Build

```bash
# 1. Clone repository
git clone https://github.com/MuseUM-v/NZrouter.git
cd NZrouter

# 2. Build the embedded Svelte 5 dashboard (Emerald Carbon UI)
cd web
npm install
npm run build
cd ..

# 3. Compile the single native Go binary
go build -o nzrouter ./cmd/9routerx

# 4. Run NZrouter
./nzrouter
```

---

## Key Features

| Module | Capabilities |
| :--- | :--- |
| **Routing & Combos** | `fallback`, `round-robin`, `sticky` (TTL), `capacity`, `fusion`, `cache-optimized`, `auto` (5-factor), `quota-weighted`, `reset-aware`, and `lkgp` ranking. |
| **Token Saver Suite** | 20–40% RTK compression, 50+ per-tool CLI output filters, GCF/tabular headroom compression, context squeezer, and tool-call JSON repair. |
| **Security & Governance** | Per-key daily USD budgets, rate limits, IP whitelists, SSRF dispatch guard, reversible PII masking, AES-GCM credential vault, 2FA/TOTP, and CSV audit log export. |
| **Protocols & Infra** | OpenAI, Anthropic, Responses, Ollama, **MCP Server** (`/api/mcp`), **A2A Protocol**, built-in **Tunnel**, **MITM Traffic Inspector**, **TLS Stealth**, and multi-target **Webhooks** (Telegram, Discord, Slack). |
| **Backup & Portability** | Drop-in SQLite schema, encrypted `sxb1:` Sync Bundles (`export-bundle` / `import-bundle`), and automated snapshots. |

---

## CLI & Operations

```bash
./nzrouter                  # Start gateway foreground on :20128
./nzrouter start            # Run in background daemon mode
./nzrouter status           # Check PID and active port
./nzrouter logs -n 100      # Tail recent gateway logs
./nzrouter restart          # Restart background daemon
./nzrouter stop             # Stop background daemon
./nzrouter export-bundle    # Export encrypted Sync Bundle
./nzrouter import-bundle    # Restore encrypted Sync Bundle
```

---

## License & Attribution

**NZrouter** is open-source software licensed under the **MIT License** — see [LICENSE](LICENSE) for full terms.

Derived from [yanstd888/9routerx](https://github.com/yanstd888/9routerx) (MIT License), which builds upon [luqman-v1/9router-go](https://github.com/luqman-v1/9router-go) and [decolua/9router](https://github.com/decolua/9router). All upstream copyright notices and provenance details are preserved in [LICENSE](LICENSE) and [ATTRIBUTION.md](ATTRIBUTION.md).
