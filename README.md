# Agent Maestro

[![Visual Studio Marketplace installs](https://badgen.net/vs-marketplace/i/Joouis.agent-maestro)](https://marketplace.visualstudio.com/items?itemName=Joouis.agent-maestro)
[![Visual Studio Marketplace downloads](https://badgen.net/vs-marketplace/d/Joouis.agent-maestro)](https://marketplace.visualstudio.com/items?itemName=Joouis.agent-maestro)
[![Visual Studio Marketplace rating](https://badgen.net/vs-marketplace/rating/Joouis.agent-maestro)](https://marketplace.visualstudio.com/items?itemName=Joouis.agent-maestro)

Use your preferred coding client with the GitHub Copilot models available in VS Code. Agent Maestro provides a local API bridge for Claude Code, Claude Desktop, Codex, Gemini CLI, Grok Build, DSH Desktop, CodeBuddy / WorkBuddy, and other compatible clients. Model requests use VS Code's Copilot connection and remain subject to your account's model access and usage limits.

For automation, Agent Maestro also exposes Roo Code tasks through REST and MCP: start work, follow progress, and respond to tool approvals from another application. Cline integration currently supports basic task creation.

![Claude Code setup](https://media.githubusercontent.com/media/Joouis/agent-maestro/main/assets/configure-claude-code-demo.gif)

## Features

- **Choose your client and model.** Connect through Anthropic Messages, OpenAI Chat Completions/Responses, or Gemini-compatible endpoints, with setup commands including DSH Desktop, CodeBuddy / WorkBuddy, and Grok Build, and a picker of available Copilot models.
- **Work with tools and images.** Supported tool histories and image inputs are converted to VS Code messages. Ordinary client tools still execute in the client; AM does not run them on its behalf.
- **Discover Codex tools on demand.** Client-executed Responses `tool_search` calls and their returned tool definitions are preserved, so deferred MCP tools do not all need to be exposed upfront. Server-executed tool search is not supported.
- **Replay Responses reasoning on compatible hosts.** Agent Maestro detects the host's optional thinking runtime and preserves encrypted state across tool continuations without enabling proposed APIs. See [reasoning compatibility](docs/openai-responses-api-design.md#reasoning-state).
- **Search for current information.** Exa-backed search supports declared Anthropic/Responses web-search tools and experimental Codex standalone search, with source links and protocol-specific limits.
- **Configure longer conversations.** Claude Code, Codex, and Grok Build setup uses the selected model's advertised context window. Streaming heartbeats keep supported clients connected while a response is pending.
- **Automate Roo tasks.** Use HTTP/SSE for task progress and interaction, or the MCP task tool for up to 20 concurrent tasks.
- **Inspect local usage.** Run **Agent Maestro: Open Usage Dashboard** for token/cache totals, latency, model and session breakdowns, and daily charts. No proxy or database service is required.

### Usage dashboard

The dashboard records model calls made through Agent Maestro's Anthropic, OpenAI, and Gemini generation endpoints, including individual rounds of hosted web search. It does not observe native Copilot Chat or other traffic that bypasses Maestro. Token and cache values come from provider usage metadata; missing usage is shown as unavailable, not zero or an invented cache saving. Reasoning tokens are a subset of output tokens. Cache hit rate is token-weighted over calls with reported cache counts; it is not a request hit rate or a billing estimate.

Collection is local and can be disabled with `agent-maestro.usage.enabled`. Records contain numeric usage, timing, model, endpoint, outcome, and bounded client/session identifiersâ€”no prompts, generated text, tool arguments, request bodies, credentials, or arbitrary headers. The extension stores a rotating JSONL journal in its VS Code global storage, retaining at most 31 days and approximately 100 MiB. The dashboard reads at most the newest 50,000 records. Each extension host writes a separate journal, so multiple windows do not overwrite one another. Remote extension hosts keep their own storage; use persistent volumes for dev containers.

Session IDs are taken from the explicit session header, Codex session/thread headers, or model conversation/cache identifier. **Codex session names are discovered automatically** when the dashboard opens, regains focus, or the metadata changes (checked every 30 seconds while visible). Discovery reads only session_index.jsonl from agent-maestro.usage.codexHome, then CODEX_HOME, otherwise ~/.codex on the extension host. You do not need to choose a file. It reads bounded ID/title metadata, never credentials, chat transcripts, or Codex databases. Missing/unavailable metadata leaves session IDs visible and shows a status message. Titles can be sensitive; set agent-maestro.usage.autoSessionNames to false to disable discovery. Automatic names stay in memory; they are not copied into extension state. Manual **Choose metadata file** remains available for unusual layouts; imported names override discovered names until **Forget imported names** is used. Explicit client-supplied names take priority over both. Remote/WSL/container extension hosts cannot automatically read the desktop machine's home; set Codex Home to a read-only mounted metadata directory. Native Copilot Chat names are not available through this integration.

Use preset or custom date ranges and model/session/client/outcome/cache filters. Pivot by model, model × cache hit/miss, session, client, endpoint, or input size. Switch hourly/daily trends between tokens, estimated USD, TTFT, latency, throughput, and cache percentage. The dashboard includes a TTFT histogram and TTFT-versus-uncached-input scatter. JSON/CSV exports contain the selected metrics, including estimate provenance. Statistics start when this version is activated; earlier traffic is not reconstructed. Calls rejected before a model is invoked are not counted.

**Performance measurements are observed at the VS Code model API boundary.** Time to first content (TTFT) starts before sendRequest and ends at the first nonempty text/tool chunk; usage metadata does not count as content. It includes queueing, network, provider buffering, and hidden reasoning, so it is not isolated prefill time. Output throughput is reported output tokens divided by full call duration for completed calls. Stream emission rate is output tokens divided by first-to-last content time, only for completed multi-chunk calls with explicitly reported zero reasoning tokens. It is an approximate delivery rate, not GPU decode throughput or per-token latency. A chunk may contain many tokens. Actual prefill/decode timing and inter-token latency require upstream telemetry; input tokens / TTFT would be misleading.

**Cache cohorts distinguish some cached input, explicitly zero cached input, and unknown.** Use model and input-size pivots when comparing cache-hit versus miss latency; aggregate differences do not establish that caching caused the speedup. Token-weighted hit rate and percentage of calls with any cache reads are shown separately. P50/P95/P99 latency and P50/P95 TTFT are calculated from individual eligible calls; missing values are excluded and coverage is displayed. Timing added by this version is unavailable for old journal entries.

**Dollar figures are API-equivalent estimates, not Copilot bills.** A bundled snapshot of [GitHub Copilot’s official model pricing](https://docs.github.com/en/copilot/reference/copilot-billing/models-and-pricing), retrieved 2026-10-21, provides exact-match input/output/cache rates and long-context thresholds. VS Code exposes optional rates through the proposed languageModelPricing API, but this is not a stable public API in the supported typings. No documented unauthenticated GitHub Copilot price-catalog endpoint is used. The official documentation table is the fallback; explicit BYOK overrides take precedence. Published promotional end dates are respected rather than extending expired rates. Set agent-maestro.usage.priceOverrides with per-million-token input, output, cacheRead, and cacheWrite rates for your BYOK pricing, or use agent-maestro.usage.priceAliases for explicit aliases. Example: { "my-model": { "input": 2, "output": 10, "cacheRead": 0.2 } }. Only exact model IDs and a short explicit spelling-alias map are used; no fuzzy matching or credential access. Unknown models, missing cache counts, and inconsistent usage remain unpriced; totals show priced-call coverage. Missing cache-write counts are treated as zero. Rates are applied at view/export time, so changing them reprices retained history. Legacy premium-request plans, included allowances, auto-selection discounts, nonstandard tiers, non-text modalities, search/tool fees, subscriptions and taxes are not inferred. One AI credit is $0.01 USD under current usage-based billing, but estimated usage cost is not an invoice or remaining-credit balance. Cache savings compare estimated input charges with all input charged at the uncached input rate; writes can make savings negative.

**Month to date** uses the UTC calendar month, matching GitHub billing resets. **Sync GitHub credits** reads the official AI-credit usage endpoint through an existing GitHub CLI login on the extension host. Personal reports apply only to personally billed plans; organization-managed usage requires organization scope and administrator access. Authentication is delegated to gh: no credential files, token values, browser cookies, or private Copilot endpoints are read. No login/scope changes happen automatically.

The official report exposes cumulative gross/net AI-credit usage, **not the plan's quota or remaining credits**. Set agent-maestro.usage.githubCredits.monthlyAllowance to a known allowance for that same billing scope; zero keeps percentage/projection unavailable. Do not substitute an assumed plan quota. The credit panel is separate from locally estimated API cost and shows its source/account, UTC month, capture time, stale state, usage samples, and a linear month-end projection with an above/below-100% indicator. Net reported credits are compared with the configured allowance. The projection uses the latest cumulative total divided by elapsed UTC month time and requires at least 24 hours; reporting lag, discounts, quota changes and irregular activity limit its reliability. It is not a prediction of actual charges.

Enable agent-maestro.usage.githubCredits.enabled for polling at most every 30 minutes while the dashboard is visible. Samples are deduplicated per account/hour, retained for up to 24 months with a 2,000-sample cap, and never summed as incremental usage. Failure preserves the last sample and displays the access/error state; no usable sample is shown as zero. Clear credit history removes only local samples. Organization data represents organization billing, not an individual member's quota. A new month starts a new series. Read the [official billing API documentation](https://docs.github.com/en/rest/billing/usage#get-billing-ai-credit-usage-report-for-a-user) for required permissions.

The UI uses local SVG charts without network resources. Provider calls are observed only through Maestro; native Copilot Chat traffic remains out of scope.

This README and the [documentation index](docs/README.md) describe this checkout. Features in pending `.changeset/` entries may not yet be available in the installed Marketplace release; check the [changelog](CHANGELOG.md) for released versions.

## Quick Start

### Prerequisites

- VS Code **1.142.0 or newer**, with at least one language-model provider installed and authorized (for example, GitHub Copilot). The proxy discovers registered models across vendors; endpoint access and quotas remain provider-dependent.
- Install the client you want to use: Claude Code, Claude Desktop, Codex, Gemini CLI, Grok Build, DSH Desktop, or CodeBuddy / WorkBuddy. Installing a client alone does not provide proxy models.
- Install Roo Code or a compatible variant such as Kilo Code only if you need task orchestration. Cline is optional and currently supports task creation only.

For source development, use Node.js 22 or newer and the pnpm version specified in [package.json](package.json).

Responses reasoning replay has been verified with VS Code **1.142.0 / Copilot 0.70.0**. Availability still depends on the host runtime and provider, so Agent Maestro checks the capability at runtime.

### 1. Install and Start the Proxy

Install [Agent Maestro from VS Code Marketplace](https://marketplace.visualstudio.com/items?itemName=Joouis.agent-maestro) or [Open VSX](https://open-vsx.org/extension/Joouis/agent-maestro).

Open your project in VS Code and keep that window running while using the client. The API server starts when Agent Maestro activates, normally at `http://127.0.0.1:23333`.

Run **Agent Maestro: Get API Server Status** from the Command Palette to confirm the server and active port. If it is stopped, run **Agent Maestro: Start API Server**. You do not need the separate MCP server for LLM proxy requests.

### 2. Configure Your Client

Open the Command Palette and run the relevant command:

| Client         | Command                                              | Configuration written                                                                             |
| -------------- | ---------------------------------------------------- | ------------------------------------------------------------------------------------------------- |
| Claude Code    | **Agent Maestro: Configure Claude Code Settings**    | Choose `~/.claude/settings.json` or `<workspace>/.claude/settings.json`                           |
| Claude Desktop | **Agent Maestro: Configure Claude Desktop Settings** | Platform-specific `Claude-3p/configLibrary` gateway configuration                                 |
| Codex          | **Agent Maestro: Configure Codex Settings**          | `~/.codex/config.toml`                                                                            |
| Gemini CLI     | **Agent Maestro: Configure Gemini CLI Settings**     | Choose `~/.gemini/.env` or `<workspace>/.gemini/.env`, plus `settings.json` in the same directory |
| Grok Build     | **Agent Maestro: Configure Grok Build Settings**     | `~/.grok/config.toml`, or `$GROK_HOME/config.toml` when that variable is set                      |

For Claude Code, Codex, Gemini CLI, or Grok Build, choose a model from the picker. If the list is empty, check Copilot sign-in and model availability in VS Code before continuing. Claude Code and Gemini CLI also offer project settings when you want the configuration limited to this workspace. Grok Build reads custom models only from its user config, so that command always writes there.

Claude Code also offers an optional model for its client-side auto mode classifier (`CLAUDE_CODE_AUTO_MODE_MODEL`, Claude Code 2.1.301+). Choose **Skip** to let Claude Code use its default.

The configurator also sets `CLAUDE_CODE_AUTO_MODE_SERVER=0`. Agent Maestro cannot forward the server-side auto mode classifier's `anthropic-beta` header and `safeguards` field, so Claude Code keeps classifier requests on the client. Those requests are billed as usual, and the "auto mode classifier billing" notice does not appear. See [Auto mode classifier request charges](https://code.claude.com/docs/en/auto-mode-classifier-billing).

If you have enabled AM's optional LLM API key, apply the [client authentication settings](#access-and-authentication) before the first request. Otherwise, the generated placeholder credentials are sufficient for the default local setup.

### 3. Get Your First Response

Start a fresh client session so it loads the new configuration. For CLI clients, use a terminal in the configured project directory:

| Client          | Start after configuration                            |
| --------------- | ---------------------------------------------------- |
| Claude Code CLI | Run `claude`                                         |
| Codex CLI       | Run `codex`                                          |
| Gemini CLI      | Run `gemini`                                         |
| Grok Build      | Start a new `grok` session                           |
| Claude Desktop  | Fully quit and reopen the app, then start a new chat |

Send this small connectivity check:

```text
Reply with exactly AM_CONNECTED. Do not read files or use tools.
```

Look for the reply **and** the matching request in VS Code's **Output â†’ Agent Maestro** channel. AM logs an incoming request with its resolved model and a completion with token usage; this confirms the client used the proxy rather than another configured provider. The prompt is a smoke check, not a guarantee of exact model output.

Once connected, try a normal task such as explaining a function in your project. Requests consume model quota, and any tool approvals remain part of the client workflow. If the check fails, see [troubleshooting](#troubleshooting-and-diagnostics). Direct API users can use the [complete request examples](docs/llm-compatibility.md#request-examples).

### One-Click Setup for DSH / DSH Desktop

Run `Agent Maestro: Configure DSH Settings`, choose Desktop, a named CLI/Web profile, or legacy DSH, then choose the default model for a modern profile. Legacy mode exports the provider catalog only; choose its active/default model in the legacy client. **All proxy-supported models** are written to DSH's model catalog so you can switch models in Desktop's picker.

Desktop configuration uses `$DSH_HOME/profiles/desktop/cordis.patch.yml` (default `~/.dsh`); named profiles use their own directory. Cordis patches configure `llm-pi-ai` with `openai-completions` and the proxy's actual port, plus `agent-default-model`. Legacy mode writes `settings.yaml` with `openai-responses`.

Each model retains its Copilot raw ID or receives a qualified vendor route ID, and receives a pretty name, runtime image-input capability, positive advertised context limit, and known output limit. `maxInputTokens` is mapped conservatively to DSH's combined `contextWindow`; DSH reserves completion/headroom, so usable input may be smaller. Unknown limits are not guessed. API keys are referenced through `AGENT_MAESTRO_API_KEY`, not stored as secrets in YAML.

Existing files are backed up. Owned managed blocks are replaced without rewriting unrelated UI/MCP entries; conflicting extra target overrides or malformed markers require manual merging. For an unmanaged configuration, the existing document and suggested block open side by side. Replace/merge matching entries and preserve other providers; never append duplicate target IDs. Home-wide Cordis patches apply after profile patches.

Set the Maestro API key (or a nonempty placeholder when authentication is disabled) in the environment inherited by DSH. Keep VS Code's proxy running and start a new DSH session to use a changed default. Live model/search behavior depends on your Copilot account; DSH web search uses a separate configured search provider. See the [DSH setup guide](docs/dsh-setup.md) for examples, model-picker behavior, safe updates, and troubleshooting.

### One-Click Setup for CodeBuddy / WorkBuddy

Configure CodeBuddy / WorkBuddy to use VS Code's language models with a single command `Agent Maestro: Configure CodeBuddy / WorkBuddy Settings` via Command Palette.

You can choose between:

- **User Settings** (`~/.codebuddy/models.json` and `~/.workbuddy/models.json`): Personal global settings for all projects
- **Project Settings** (`<workspace>/.codebuddy/models.json` and `<workspace>/.workbuddy/models.json`): Project-specific settings

This automatically creates or updates both `.codebuddy/models.json` and `.workbuddy/models.json` with all proxy-eligible VS Code chat models, each routed to Agent Maestro's OpenAI-compatible endpoint. Each destination is read and merged independently, with confirmation for existing files and a backup before changes. Custom models, temporarily unavailable entries, per-file keys and unrelated settings are retained. A custom provider using the same model ID is not silently rerouted. Invalid files or detected concurrent/unsaved edits are skipped rather than replaced. Existing-file updates use a same-directory temporary file and rename to avoid partially written JSON; checks are optimistic, not cross-process compare-and-swap. Existing `availableModels` whitelists are preserved; review them explicitly if new entries should become visible. Setup never generates a new whitelist that would hide built-in models. Capability flags such as `supportsToolCall` and `supportsImages` are derived from the model metadata returned by the VS Code LM API/Copilot runtime:

```json
{
  "models": [
    {
      "id": "gpt-5.5",
      "name": "GPT-5.5 (Agent Maestro)",
      "vendor": "OpenAI",
      "apiKey": "Powered by Agent Maestro",
      "maxInputTokens": 272000,
      "url": "http://127.0.0.1:23333/api/openai/v1/chat/completions",
      "supportsToolCall": true,
      "supportsImages": true
    },
    {
      "id": "claude-sonnet-4",
      "name": "Claude Sonnet 4 (Agent Maestro)",
      "vendor": "OpenAI",
      "apiKey": "Powered by Agent Maestro",
      "maxInputTokens": 200000,
      "url": "http://127.0.0.1:23333/api/openai/v1/chat/completions",
      "supportsToolCall": true,
      "supportsImages": true
    }
  ]
}
```

## Optional removal of unavailable models

Previously observed models that disappear can be reviewed for removal from existing Maestro-managed DSH/Buddy lists. Nothing is removed automatically: select individual entries (none preselected), then confirm a dialog listing exact IDs and file paths. Defaults, explicit references, custom-labeled/non-Maestro entries and the last remaining models are protected. Existing write guards, dirty-editor checks and backups apply; availability is queried again after confirmation so reappeared models are kept.

Conservative sanity rules override confidence: **no removal** when the inventory is empty, an entire provider disappears, or at least half of the previous global/provider inventory or a catalog's Maestro entries is missing. The previous baseline is retained, not replaced by an outage snapshot. Catalog-loss checks count **all currently absent catalog IDs**, including entries not yet confidence-qualified, and are repeated after confirmation. Higher-priority `$DSH_HOME/cordis.patch.yml` scalar/list references are protected too; unreadable or complex home patches require manual removal instead.

Confidence grows with spaced observations (at least 30 seconds apart). Ordinarily an entry must remain absent for **at least five minutes and three observations**. A newer numeric version with the exact same series/suffix and vendor allows review after two observations and 30 seconds. For example, `gpt-5.5` → `gpt-5.6` is evidence; `gpt-5.6-mini`, another vendor, or utility aliases are not. These are heuristics for offering review, never proof of retirement and never permission to auto-delete. Reappearance or an outage resets evidence. Dismissed candidates are not repeatedly prompted during the session.

## New-model notifications

Agent Maestro listens for VS Code Language Model API model-registration changes across **all vendors**, including Copilot. The first successful inventory is a silent baseline; newly observed `(vendor, model ID)` pairs trigger a confirmation popup when existing DSH, CodeBuddy or WorkBuddy catalogs can be extended. No model request is sent to test availability, and no absent client configuration is created.

Notifications show the exact vendor and model ID, not only a potentially duplicated display name. **Show update details** lists each affected file and only the IDs missing from that file; a DSH catalog already containing an alias is not offered an unnecessary update. Internal utility/dictation aliases are labeled with their raw IDs in DSH/Buddy, and non-Copilot variants include their vendor and ID in the display name.

Choose **Update model lists** to append missing models to already populated Maestro catalogs. Existing defaults, model customizations, credentials, endpoints and unrelated settings are retained. Unanswered notifications do not hold the discovery/cache-refresh lock; later provider changes continue to refresh while interactions remain queued. Reappearance/outage observations reset deletion evidence immediately even while another notification remains unanswered. Each changed file is backed up; files edited during the prompt or with unsaved editor changes are skipped. DSH requires its generated managed model section; ambiguous/unmanaged YAML is offered for manual review. Dismissal makes no changes. User and open-workspace Buddy files, initialized DSH profiles and recorded setup targets are checked.

Copilot IDs keep their existing names. Other vendors use stable `vscode-lm-`-qualified IDs so two providers offering the same raw ID cannot be routed accidentally to each other. The proxy resolves these IDs back to the original provider model; unknown qualified IDs fail rather than falling back. Model registration/capabilities do not guarantee hosted quota, authorization, vision or tool behavior. The prompt does not alter Claude Code, Codex or Gemini CLI configurations; see [client catalog investigation](docs/client-model-catalogs.md).

## Web Search

Search is available when a supported client requests it. AM does not add search to every prompt.

| Client/API path    | How it is enabled                                                                        | What to expect                                                         |
| ------------------ | ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------- |
| Anthropic Messages | Client declares `web_search_20250305` and the model selects it                           | At most one search per request; final text with source links           |
| OpenAI Responses   | Client declares stable `web_search` and the model selects it                             | At most one search per request; hosted-search events and URL citations |
| Codex standalone   | **Configure Codex Settings** enables the experimental feature for supported CLI versions | Up to four search queries plus page `open` and `find` operations       |

After configuring a supported Codex release, try asking it to find a recent release announcement and cite its sources. An existing `web_search = "disabled"` setting is preserved; change it to `"live"` if you want to enable search.

Searches can use Exa's anonymous allowance, including domain, recency, country, and cache-only constraints on standalone search. No Exa API key is required; anonymous access remains subject to Exa's rate limits. Run **Agent Maestro: Set Exa API Key** to use your Exa account. Queries and retrieved page URLs are sent to Exa, whose usage limits and billing are separate from Copilot.

These paths have different contracts: Gemini has no hosted-search integration here, and not every native search option or Codex web command is supported. See [search compatibility and supported Codex versions](docs/llm-compatibility.md#web-search).

To disable the missing-Claude popup, set `"agent-maestro.suppressNoClaudeModelsWarning": true` in VS Code **User** settings. The default is `false`; this controls only that warning, not model discovery or routing.

## Models and Context Windows

- **Claude Code:** Setup writes the selected model's compaction window and defaults the compaction threshold to 85% unless you already set one. For the supported 1M tier, it adds the client-side `[1m]` marker.
- **Codex:** Setup writes `model_context_window` from the selected model's advertised `maxInputTokens`.
- **Grok Build:** Setup writes `context_window` from the selected model's advertised `maxInputTokens`. Grok Build keeps its own client web search; the command does not point that tool at the proxy.

AM prefers Copilot-provided usage metadata when available and estimates token counts otherwise. A local estimate can differ from provider usage; see [context-window handling](docs/claude-code-context-window.md) for the exact configuration and limits.

Run **Agent Maestro: Select Fallback Model** to choose a model for requests whose model ID cannot be matched. Exact and fuzzy matches take priority. Selecting `auto` leaves automatic model selection in effect; unqualified unavailable models can use the configured or automatic available-model fallback. Qualified vendor IDs fail exactly instead of falling across providers.

`GET /api/v1/lm/chatModels` lists raw VS Code runtime identities. Configured catalogs use Copilot raw IDs or qualified vendor route IDs; Anthropic discovery emits Claude-discoverable aliases for qualified Claude-family routes. Availability in the registry does not establish provider authorization or successful generation.

## Configuration

Use VS Code settings for the following options. Port and default-Roo settings can be set per workspace; the other settings have application scope.

| Setting                                     | Default                      | Purpose                                             |
| ------------------------------------------- | ---------------------------- | --------------------------------------------------- |
| `agent-maestro.proxyServerPort`             | `23333`                      | Proxy HTTP port                                     |
| `agent-maestro.mcpServerPort`               | `23334`                      | MCP port                                            |
| `agent-maestro.defaultRooIdentifier`        | `rooveterinaryinc.roo-cline` | Default Roo-compatible extension                    |
| `agent-maestro.rooVariantIdentifiers`       | `["kilocode.kilo-code"]`     | Additional Roo variants to discover                 |
| `agent-maestro.fallbackModelId`             | `""`                         | Fallback model; configure through the command above |
| `agent-maestro.allowOutsideWorkspaceAccess` | `false`                      | Permit filesystem access outside the workspace      |

`AGENT_MAESTRO_PROXY_PORT` and `AGENT_MAESTRO_MCP_PORT` environment variables override the corresponding settings. Restart the extension host after changing ports or extension identifiers.

### Roo/Kilo and MCP Setup

The MCP server normally uses port `23334` and requires the configured default Roo extension to provide a task manager. If only Kilo Code is installed, set `agent-maestro.defaultRooIdentifier` to `kilocode.kilo-code` and reload VS Code before starting MCP. HTTP task requests can also select an installed variant explicitly with `extensionId`.

**Install MCP Configuration** currently writes `http://localhost:23334/mcp` regardless of the configured port. If you use a custom MCP port, update that URL in the generated client configuration manually after installation.

### Gemini Settings and Existing Overrides

The configurator writes `GOOGLE_GEMINI_BASE_URL`, `GEMINI_API_KEY`, `GEMINI_MODEL`, and `GEMINI_TELEMETRY_ENABLED=false` to the chosen `.gemini/.env`, preserving an existing API key. It also sets `security.auth.selectedType` to `gemini-api-key` in the adjacent `settings.json`.

The configurator warns about a workspace-root `.env` that can override user settings. If Gemini still connects to an old endpoint, check that file and the launching environment as well as `.gemini/.env`.

## Access and Authentication

Authentication is disabled by default. Two optional keys are stored in VS Code SecretStorage:

- **Agent Maestro: Set LLM API Key** grants only the LLM routes. An empty value clears it.
- **Agent Maestro: Set Admin API Key** grants every route, including `/api/v1` (tasks, files, workspace) and the MCP server. Choose **Generate a random key** (copied to the clipboard and not shown again), enter one manually (at least 16 printable ASCII characters, no spaces), or clear it.

Generated placeholder client keys do not configure the server keys. Use separate values; AM warns if both keys are identical.

| Configured keys | LLM routes           | `/api/v1/*`, `/openapi.json`, MCP |
| --------------- | -------------------- | --------------------------------- |
| None            | Allowed              | Allowed                           |
| LLM only        | LLM key or Admin key | Rejected (403)                    |
| Admin only      | Admin key            | Admin key                         |
| Both            | LLM key or Admin key | Admin key                         |

`GET /health` is always public. Send the key with:

| Route prefix                 | Header                                              |
| ---------------------------- | --------------------------------------------------- |
| `/api/anthropic/*`           | `x-api-key: <key>`                                  |
| `/api/openai/*`              | `Authorization: Bearer <key>`                       |
| `/api/gemini/*`              | `x-goog-api-key: <key>`                             |
| `/api/v1/*`, `/openapi.json` | `Authorization: Bearer <key>` or `x-api-key: <key>` |
| MCP server                   | `Authorization: Bearer <key>` or `x-api-key: <key>` |

If a stored key cannot be read at startup, the routes it protects return 503 until you set it again; AM never falls back to open access. Changing either key restarts the MCP server, so connected MCP clients must reconnect.

See [complete request examples](docs/llm-compatibility.md#request-examples).

### Claude Code with Authentication Enabled

Set `ANTHROPIC_API_KEY` in the chosen settings file's `env` section and remove `ANTHROPIC_AUTH_TOKEN` there and from the launching environment. AM requires `x-api-key`; the configurator's `ANTHROPIC_AUTH_TOKEN` sends a bearer header instead. Keep `ANTHROPIC_BASE_URL` pointing to AM. Rerunning the configurator can reintroduce the token setting, so recheck these fields afterward. See Claude Code's [gateway authentication guidance](https://code.claude.com/docs/en/llm-gateway-rollout).

### Remote Access

Both servers listen on all interfaces. **Without keys, AM trusts anything that can reach its ports**, including LAN peers. Set an Admin API Key before exposing either port beyond your machine.

To reach AM from another machine with VS Code port forwarding, forward ports `23333` and `23334` and keep the Ports-panel protocol at **HTTP**: AM serves plain HTTP and the tunnel supplies HTTPS. A **public** tunnel lets anyone reach AM, so the keys are the only protection. A **private** tunnel requires a dev tunnels sign-in that CLI clients cannot complete without extra tokens.

### Browser Origins

Requests that carry an `Origin` header (browsers) are rejected with 403 unless the origin is allowed. CLIs and SDKs send no `Origin` and are unaffected. To allow a web app, add its exact origin (`scheme://host[:port]`, such as `http://localhost:5173` or `https://xxxx.devtunnels.ms`) to:

- `agent-maestro.proxyServerCorsOrigins` for the API server.
- `agent-maestro.mcpServerCorsOrigins` for the MCP server.

Changes apply without a restart. `*` allows any origin; combine it with keys, because AM logs a warning when `*` is used without any key. Origin checks stop drive-by web pages but are not authentication, and they do not cover DNS rebinding when no key is set. See the [remote demo requirements](examples/demo-site/README.md#remote-access).

## API and Commands

The default HTTP origin is `http://127.0.0.1:23333`. Inspect the running instance's [`/openapi.json`](http://127.0.0.1:23333/openapi.json) for routes and schemas; use the compatibility guides for supported protocol behavior and limits.

| Interface               | Paths                                                                                                                      | Reference                                                                                                                |
| ----------------------- | -------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------ |
| Anthropic               | `/api/anthropic/v1/messages`, `/api/anthropic/v1/messages/count_tokens`, `/api/anthropic/v1/models`                        | [LLM compatibility](docs/llm-compatibility.md#endpoints)                                                                 |
| OpenAI                  | `/api/openai/v1/models`, `/api/openai/v1/models/{model_id}`, `/api/openai/v1/chat/completions`, `/api/openai/v1/responses` | [LLM compatibility](docs/llm-compatibility.md#endpoints), [Responses compatibility](docs/openai-responses-api-design.md) |
| Gemini                  | `/api/gemini/v1beta/models/{model}:generateContent`, `:streamGenerateContent`, `:countTokens`                              | [LLM compatibility](docs/llm-compatibility.md#endpoints)                                                                 |
| Codex standalone search | `/api/openai/v1/alpha/search`                                                                                              | [Search compatibility](docs/llm-compatibility.md#web-search)                                                             |
| Roo and Cline           | `/api/v1/roo/*`, `/api/v1/cline/task`                                                                                      | [Roo HTTP/SSE](docs/roo-routes-events.md)                                                                                |
| Model discovery         | `/api/v1/lm/chatModels`, `/api/v1/lm/tools`                                                                                | Running OpenAPI document                                                                                                 |

Use these Command Palette actions to manage the extension:

- **Agent Maestro: Start API Server**, **Stop API Server**, **Restart API Server**, **Get API Server Status**.
- **Agent Maestro: Start MCP Server**, **Stop MCP Server**, **Get MCP Server Status**, **Install MCP Configuration**.
- **Agent Maestro: Get Extensions Status**.
- **Agent Maestro: Set LLM API Key** and **Set Admin API Key** to configure server authentication; see [Access and Authentication](#access-and-authentication).
- **Agent Maestro: Set Exa API Key** to configure or clear an optional search-provider key.
- **Agent Maestro: Configure Copilot Prompt Cache** to choose **Implicit** (`false`, recommended for AM) or **Explicit** (`true`, uses prompt cache breakpoints). Startup cache warnings use a modal dialog; settings change only after confirmation. Successfully applying implicit mode resets the reminder, so a later mode change can trigger a new warning.

## Troubleshooting and Diagnostics

| Symptom                                       | First check                                                                                                              |
| --------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------ |
| Connection refused                            | Keep the VS Code window open; check **Get API Server Status** and the client's configured port.                          |
| No models in the setup picker                 | Check Copilot sign-in, model access, and model-discovery messages in AM Output.                                          |
| HTTP 401                                      | Match the server key and provider-specific header; see the Claude Code authentication note above.                        |
| HTTP 403 from a browser app                   | Add the app's exact origin to `agent-maestro.proxyServerCorsOrigins` or `mcpServerCorsOrigins`.                          |
| HTTP 403 on `/api/v1` or MCP                  | Only the LLM key is set; run **Set Admin API Key** and send that key.                                                    |
| Client answers but AM has no matching request | Start a new client session and inspect its active provider/base URL and project/environment overrides.                   |
| MCP unavailable with Kilo                     | Select Kilo as the default Roo extension and reload; check the generated MCP URL for custom ports.                       |
| GPT requests always show `cache_read: 0`      | Run **Configure Copilot Prompt Cache** and choose **Implicit** (`false`, recommended for AM); see the explanation below. |

Start with the **Agent Maestro** Output channel. Supported LLM request failures also append diagnostics to a timestamped `*-debug.log` in the first workspace folder when file logging succeeds; the error response includes the path when available.

**GPT-5.6 / GPT-6 cache misses:** Copilot experiments can enable explicit prompt caching even if you have never configured it. AM's LM API requests do not carry the required cache breakpoints, so supported models can repeatedly report `cache_read: 0` despite sharing a long prefix after warm-up, increasing token costs.

In **the VS Code window running AM**, open the Command Palette (`Ctrl+Shift+P` on Windows/Linux, `Cmd+Shift+P` on macOS), run **Agent Maestro: Configure Copilot Prompt Cache**, and choose **Implicit** (`false`, recommended for AM), the first option. This saves User settings and clears the current Workspace override after confirmation. It also affects native Copilot Chat and other windows using those User settings; other workspaces' overrides remain unchanged. New requests use the updated mode without a reload. See [GPT prompt cache](docs/copilot-gpt-prompt-cache.md) for details and other causes of zero cache hits.

**Review every log before sharing it.** Known Anthropic message fields are redacted in diagnostic files, but system prompts, tool definitions, unknown fields, and error details can remain. Raw OpenAI/Gemini request bodies are not redacted. Debug-level Output logs are a separate channel and can contain request or response content. See the [logging scope](docs/llm-compatibility.md#diagnostic-logs).

## Development and Further Reading

- [Documentation index](docs/README.md): current guides, runbooks, and dated design records.
- [Testing guide](docs/testing.md) and [contributor instructions](AGENTS.md).
- [Roo extension API notes](docs/roo-code/README.md) and [remote demo](examples/demo-site/README.md).
- [Changelog](CHANGELOG.md), including migration details for older versions.

Potential future work includes code-server deployment support, richer orchestration for Claude Code/Codex, and task scheduling. These are roadmap items, not supported interfaces.

[Report a bug or request a feature](https://github.com/Joouis/agent-maestro/issues).

## License

[MIT](LICENSE).
