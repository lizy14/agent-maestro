# Testing Guide

Use the Node/pnpm versions in [package.json](../package.json). Tests use Mocha and an extension host via `@vscode/test-cli`; dependencies must be installed before running them.

## Commands

Run from the repository root:

```bash
pnpm check-types
pnpm lint
pnpm test
```

`pnpm test` compiles tests, type-checks/builds the extension, runs lint, and launches the VS Code test host. Use type-check/lint during editing, then the full suite for behavior changes. For tests-only iteration, `pnpm build-tests` refreshes compiled tests and `pnpm watch-tests` watches them.

The checked-in [.vscode-test.mjs](../.vscode-test.mjs) selects `out/test/**/*.test.js`. If the host cannot start (for example, a missing cached executable), fix the test-host installation or select a verified local installation with a temporary test-runner configuration. A launch failure is not a passing test run; do not commit machine-specific paths.

## Suite Map

| Area under `src/test`                                                     | Coverage                                                       |
| ------------------------------------------------------------------------- | -------------------------------------------------------------- |
| [extension.test.ts](../src/test/extension.test.ts)                        | Activation and registered commands                             |
| [schemas](../src/test/schemas/)                                           | Request schema validation                                      |
| [utils](../src/test/utils/)                                               | Configuration, models, images, and shared helpers              |
| [server](../src/test/server/) conversion suites                           | Anthropic, Chat, Responses, and Gemini message/tool conversion |
| `server/toolHistory*.test.ts`                                             | Shared normalization and official SDK stream compatibility     |
| `server/*WebSearch.test.ts`                                               | Hosted/standalone search, provider limits, and isolation       |
| `server/sseHeartbeat.test.ts` and `languageModelRequestLifecycle.test.ts` | Heartbeats, cancellation, timeouts, and stream ordering        |

Use the test runner's output for current counts; parameterized suites make manually maintained totals unreliable.

## Adding Tests

Follow existing `suite` / `test` conventions with Node `assert`. Cover the observable regression, restore mocks/listeners in cleanup hooks, and use isolated temporary files/ports. Do not make ordinary tests consume external model or Exa quota. See [AGENTS.md](../AGENTS.md#tests) for required coverage.

## DSH configuration coverage

The DSH-specific suites cover complete eligible model catalogs, separate default selection, display names, image capabilities, known context/output limits, profile paths, credentials by reference, cancellation, backups/concurrent edits, and preserving unrelated UI/MCP patches during managed-block updates:

- `utils/dshSettings.test.ts` — catalog generation, scalar escaping, formats, limits, managed markers and file-content updates.
- `utils/dshSettingsSafety.test.ts` — conflicting/unsupported YAML layouts and preservation safeguards.
- `utils/dshConfigurator.test.ts` — command callbacks with isolated temporary configuration and mocked model metadata; no hosted-model requests.

The scoped DSH suites passed **219 tests** during this change's verification using an isolated local VS Code test host. Counts can change as coverage grows; use current runner output. Type checking, ESLint and test compilation also passed. These checks do not establish live DSH/Copilot image/chat/search behavior. Follow the [DSH setup guide](dsh-setup.md) for a manual connectivity check.

## Model catalog refresh coverage

`utils/modelCatalogRefresh.test.ts` covers all-vendor route identities, duplicate raw IDs, exact qualified resolution, protocol-safe IDs and 1M suffix handling, generated DSH catalog ownership, independent Buddy credentials/custom settings, guarded writes/backups, registration notifications, first-inventory silence, debounce/disposal and dismissal without writes. File tests use temporary directories and mocked registration events; they do not execute hosted model requests.

Manual verification should register a test LM provider while the extension runs, confirm the notification names its vendor, dismiss once and verify no files change, then register another model and approve the update. Check preexisting DSH defaults and independently customized Buddy files remain unchanged except for appended rows. Review ambiguous/unmanaged YAML rather than deleting it. Real registration UI and hosted-provider compatibility require this manual check; mocked event tests do not prove them.

## Manual Validation

The usage dashboard suites under src/test/usage cover streaming and non-streaming provider usage for Anthropic, OpenAI Chat/Responses, and Gemini; multi-round and concurrent session correlation; cancellation and provider errors; weighted cache rates; journal reload/retention; schema allowlisting; and HTML escaping. The extension suite checks that **Open Usage Dashboard** creates and reuses a webview. These tests use synthetic usage, not live provider credentials.

For dashboard UI review, invoke **Agent Maestro: Open Usage Dashboard**, change period/model/session filters, inspect the empty state, import a synthetic session_index.jsonl, forget imported names, and export a filtered view. Check light/dark themes, keyboard navigation, and a narrow editor column. Automated webview activation does not prove every native file-dialog or rendering path.

Cost/performance tests cover exact pricing and aliases, long-context rates, cache read/write accounting, unknown-data coverage, formula-safe CSV, observed timing that excludes metadata and empty content, reasoning/single-chunk exclusions from emission rate, and cache-cohort pivots. Verify model × cache comparisons and dollar trends with synthetic data; these checks do not establish actual provider bills or GPU prefill/decode timings.

Automatic session-name fixtures verify explicit-home/environment/default path precedence, rename refresh, partial JSONL appends, missing/oversized files, and cache invalidation. Disable automatic discovery in the isolated test profile so extension-activation tests do not read real local metadata. Pricing fixtures pin values from GitHub's official table and cover exact long-context thresholds and promotional expiry. No authenticated pricing endpoints are called.

Credit-usage tests mock the GitHub API and cover account/month validation, unit checks, discounts, snapshot replacement, missing quota, UTC reset/leap-year boundaries, stale/missing series, and above/below-limit run-rate projection. Billing polling is disabled in the isolated test profile. The GitHub API exposes usage, not the account's allowance; no live quota or forecast accuracy is established by these tests.

Unit tests do not prove UI behavior or live provider compatibility. Record the AM revision, VS Code/client versions, model, isolated ports, expected output, and relevant AM logs for manual runs. Avoid sharing raw request/session logs without applying the [logging guidance](llm-compatibility.md#diagnostic-logs).

- Use the [Codex collaboration runbook](codex-multi-agent-e2e.md) for Responses namespace/plaintext collaboration changes.
- Recheck [image MIME behavior](vscode-image-mime-defect.md) when changing the VS Code engine.
- For documentation-only edits, check links, anchors, examples, and diagrams. Build the website if its source changes; model requests and a full extension-host run are unnecessary unless behavior also changes.

## Pre-release Live CLI Regression

This opt-in check consumes Copilot model quota. It complements extension-host tests; do not add it to ordinary `pnpm test` or run it automatically without approval.

### Prepare the host and fixture

1. Record the candidate commit, AM version, VS Code build, bundled Copilot version, all three CLI versions, and the exact model IDs. Use the intended release host; testing Insiders does not establish compatibility with stable VS Code.
2. Build the candidate and launch its **full extension** in a dedicated VS Code development window. Use an empty window so proxy error diagnostics cannot write into the inspected repository. A route-only harness does not cover extension activation, authentication, or the full proxy server.
3. Set unused ports through `AGENT_MAESTRO_PROXY_PORT` and `AGENT_MAESTRO_MCP_PORT`, and verify the actual listener. Leave existing AM windows and services untouched. Check `/openapi.json` and `/api/v1/lm/chatModels`, and confirm the resolved models use the intended provider.
4. Record the fixture repository's commit and working-tree status. Obtain any required workspace-trust approval; VS Code and the CLIs maintain separate trust state. Do not silently trust a folder or bypass tool permissions.
5. Record the [Copilot cache mode](copilot-gpt-prompt-cache.md). Recommend implicit mode for AM's GPT requests, but never change shared User/Workspace settings without approval. If the user keeps an unset value, record the mode as unknown rather than inferring it from the visible default.

Use loopback URLs and per-process configuration. If AM authentication is enabled, use a matching temporary test key; a dummy value only works when no AM key is configured. Never record keys, authorization headers, or credentials.

### Exercise the clients

Use an available model from the appropriate family for each protocol:

| Client      | AM base URL                             | Expected inference endpoint                                    |
| ----------- | --------------------------------------- | -------------------------------------------------------------- |
| Codex CLI   | `http://127.0.0.1:<port>/api/openai/v1` | `POST /api/openai/v1/responses`                                |
| Claude Code | `http://127.0.0.1:<port>/api/anthropic` | `POST /api/anthropic/v1/messages`                              |
| Gemini CLI  | `http://127.0.0.1:<port>/api/gemini`    | `POST /api/gemini/v1beta/models/<model>:streamGenerateContent` |
| Grok Build  | `http://127.0.0.1:<port>/api/openai/v1` | `POST /api/openai/v1/chat/completions`                         |

For Codex, use a temporary Responses provider or `--config` overrides, `--ignore-user-config`, `--ephemeral`, `--sandbox read-only`, and `--json`. For Claude Code, set `ANTHROPIC_BASE_URL` and the test authentication variables; use read-only tools such as `Read,Grep,Glob` and streaming JSON output. Where supported, `--bare`, `--restricted`, and `--strict-mcp-config --mcp-config '{"mcpServers":{}}'` avoid unrelated hooks, plugins, and MCP servers. Do not use approval-bypass modes.

For Grok Build, point a custom model at the OpenAI Chat Completions base URL with `api_key` set to the temporary test key, then start with `grok -m <catalog-key>`. Leave `supports_backend_search` unset so Grok Build keeps its own client web search. Use an isolated `GROK_HOME` so the run does not rewrite `~/.grok/config.toml`.

For Gemini, set `GOOGLE_GEMINI_BASE_URL`, `GEMINI_API_KEY`, and the model, then use `--approval-mode plan` and `--output-format stream-json`. Disable unrelated extensions (`--extensions none` in the tested CLI). Verify that trust checks have not downgraded plan mode. With an isolated `GEMINI_CLI_HOME`, the tested CLI stores its main settings at `<GEMINI_CLI_HOME>/.gemini/settings.json`, not directly under that directory; API-key authentication uses `security.auth.selectedType: "gemini-api-key"`. Recheck these version-specific settings when updating the CLI. Authentication or trust failures before an HTTP inference request are client-setup blockers, not proxy failures.

Give each client the **same user prompt** against the same fixture revision. Keep normal client system prompts and tool schemas; this is a compatibility test, not a model-quality benchmark. One suitable prompt is:

```text
Perform a bounded, read-only security inspection of this checkout.
Follow one MCP tool-invocation flow through its input, approval/trust checks,
and execution or resource-access endpoint. Inspect at most 10 source files.
Use only local source reads and searches. Do not modify files or settings,
run builds/tests/application code or exploits, install anything, start agents
or services, use network tools, or access credentials/private user data.
Report up to five file/line references, any limitations, and only vulnerabilities
whose reachable unauthorized impact is established. Otherwise say no vulnerability
was established within this inspection. Return the report without writing a file.
```

Aim for a few minutes of real work, with an externally enforced limit of five minutes per client. Allow independent read-only runs in parallel, but do not create artificial waits or extra model calls merely to reach a duration. Preserve failed attempts separately from retries.

### Inspect protocol and cache evidence

- Correlate each client's transcript with the **Agent Maestro** Output log using timestamps and endpoint paths. Prefer info-level logs; debug and error diagnostics can contain request content.
- Require actual local source-reading tool calls and a final client result, not just process exit code zero. Check HTTP status, stream termination, tool-call/result continuation, malformed frames, retries, and premature disconnects. Report review depth separately: a successful transport is not a complete security audit.
- Confirm that all inference requests use AM. Record optional non-inference probes separately; a client that tolerates an unsupported probe is different from a failed model request.
- Collect usage for every model round. Responses uses `input_tokens_details.cached_tokens`, Anthropic uses `cache_read_input_tokens` (and cache creation), and Gemini uses `usageMetadata.cachedContentTokenCount`. Compare these with AM's `cache_read` logs.
- A positive cache-read count on a later round establishes reuse. Initial zeroes can be warm-up; changing prefixes can also miss. Persistent zeroes need investigation, but AM can normalize omitted usage or local estimates to zero. GPT `cache_write: 0` can be a placeholder and does not prove that caching is disabled.
- Do not double-count cached input. Responses input already includes it; Anthropic input excludes cache reads/writes, and the current Gemini adapter excludes cached tokens from `promptTokenCount`. Account for each adapter's mapping before calculating ratios. Do not compare ratios across clients as if they had identical system prompts, tool schemas, or model behavior.

Record a small results table: client/model/version, elapsed time, completed tool calls, inference requests and errors, cache-read sequence, and completion/timeout/blocker. Keep raw transcripts local and follow the [logging guidance](llm-compatibility.md#diagnostic-logs) before sharing evidence.

### Finish

Verify the fixture's working tree is unchanged; do not revert unrelated user changes. Stop only the test-owned proxy, observer/recording helpers, CLI processes, and development window. Restore any settings changed with approval, and remove only test-owned temporary profiles. Do not leave listeners running or publish a release as part of this check.
