# aws-cli-agent (aca)

> Agentic AI assistant that turns natural-language requests into AWS CLI commands and runs them locally.

You describe what you want in plain English. The agent searches your local history, lists your AWS profiles, runs read-only discovery calls to resolve resources, prompts you for anything ambiguous, and executes the final command — after asking for permission.

## Examples

```bash
# Interactive session on an instance the agent has to look up
aca start ssm session on instance my-instance in my-account

# List resources
aca list instance ids, names in my-account as text

# Cross-resource composition: instances, their profiles, and the attached policies
aca list ec2 instance ids, names and the iam policies in the instance profiles as json in my-account
```

The first example is interactive — the agent runs a read-only `describe-instances` to resolve the name, then prompts before opening the SSM session. The second produces a text list on stdout, pipeable to `less` or `grep`. The third is the kind of request where the agent will most likely build a bash script with `jq` plumbing rather than chain individual AWS CLI calls.

![aca Demo](resources/aca-demo-v0.6.3.gif)

## Warning - read before using

`aca` runs real AWS CLI commands against your real AWS accounts. Treat it accordingly.

- **The agent executes AWS CLI commands on your behalf.** Commands run with whatever credentials and roles your local `aws` CLI is configured to use. Anything you can do interactively, `aca` can do. Anything an attacker who got your credentials could do, a hallucinating model could do too.
- **Models hallucinate.** The agent is instructed not to guess and to ask for missing information, but model behavior is statistical, not contractual. A misinterpreted request can produce an unintended command. Always read the `Reason:` / `Command:` block before pressing `y`.
- **Auto-approve is dangerous.** `autoApprove.readOnly: true` (the default) skips the prompt only for non-mutating commands (`describe-*`, `list-*`, `get-*`, `s3 ls`). `autoApprove.all: true` skips the prompt for **every** command — a misrouted `delete-*` or `terminate-*` can ruin your weekend or your career. Set it only in tightly scoped one-off workflows, never as a persistent default.
- **Bash scripts are arbitrary code.** When the agent generates a bash script for multi-account or composition workflows, the script can do anything your shell can. Read it before you press execute. The "save to disk" option exists so you can review it in your editor first; use it when in doubt.
- **Watch the bill.** Every invocation sends a prompt to your LLM provider and pays for tokens. Token totals per run are logged in `usage.log` (`cat ~/.local/state/aws-cli-agent/usage.log | jq -s 'map(.totalTokens) | add'`). Caching is on by default and cuts ~25-40% off input costs for frequent users; if you invoke `aca` rarely (once an hour or less) the cache writes don't pay back and you can set `caching: false`.
- **Your prompts go to the model provider.** AWS CLI output is fed back to the model as part of subsequent steps. That means resource names, instance IDs, tag values, and any other data that appears in command output is transmitted to Anthropic / OpenAI / Google / Bedrock / your OpenAI-compatible endpoint (depending on your provider choice). **Confirm this is compatible with the policies you have to respect** before pointing `aca` at sensitive accounts.
- **Provider terms apply.** When you use a provider, you agree to that provider's terms of service. For Bedrock, that's AWS's own terms (data stays in your AWS account boundary). For Anthropic / OpenAI / Google, that's their respective enterprise / API terms. Read them.
- **Audit log is your friend.** Every executed command — including its stdout, stderr, and exit code — lands in `audit.log` (JSONL). If you ever need to reconstruct what happened, it's all there. Don't disable `logging.auditLog` unless you have a specific reason.
- **No warranty.** **You use this agent at your own risk.** The authors are not responsible for unintended AWS API calls, deleted resources, exceeded budgets, or any other damage caused by using this tool. If you wouldn't run `aws` commands blindly from a script you found in someone's gist, don't run `aca` blindly either.

## Installation

```bash
npm install -g aws-cli-agent
```

Two binaries are installed: `aws-cli-agent` (full name) and `aca` (short alias). They're identical.

Requirements:
- Node.js ≥ 22.22.2
- AWS CLI v2 on `$PATH`
- An API key for one supported provider (Anthropic / OpenAI / Google),
  **or** AWS credentials with Bedrock model access if you choose the Bedrock provider,
  **or** an OpenAI-compatible server such as LM Studio or Ollama (local models, usually no key)

## Setup

```bash
# 1. Create the config file with sane defaults
aca config

# 2. Set the API key for your chosen provider
export ANTHROPIC_API_KEY=sk-ant-...
# or OPENAI_API_KEY=...
# or GOOGLE_GENERATIVE_AI_API_KEY=...
# (Bedrock needs no API key — uses your AWS credential chain)
# (Local OpenAI-compatible servers like LM Studio / Ollama usually need none either)

# 3. Try it
aca list all s3 buckets in account my-staging
```

## Configuration

Config file: `$XDG_CONFIG_HOME/aws-cli-agent/config.json` (defaults to `~/.config/aws-cli-agent/config.json`).

Default contents (created by `aca config`):

```json
{
  "provider": "anthropic",
  "anthropic": {
    "model": "claude-sonnet-5-5"
  },
  "maxSteps": 15,
  "logging": {
    "level": "error",
    "auditLog": true,
    "reasoningLog": false,
    "usageLog": true
  },
  "caching": true,
  "verbose": false,
  "autoApprove": {
    "readOnly": true,
    "all": false
  },
  "forceInteractive": false,
  "historyLimit": 200
}
```

A more populated config showing all four providers (you only need the block for the active provider; the others are illustrative):

```json
{
  "provider": "anthropic",
  "anthropic": {
    "model": "claude-sonnet-5-5",
    "apiKey": "sk-ant-...",
    "apiKeyEnv": "MY_CUSTOM_ANTHROPIC_KEY"
  },
  "openai": {
    "model": "gpt-6-astra",
    "apiKey": "sk-..."
  },
  "google": {
    "model": "gemini-3.6-flash",
    "apiKey": "..."
  },
  "bedrock": {
    "model": "us.anthropic.claude-sonnet-5-5",
    "region": "us-east-1",
    "profile": "shared-services"
  },
  "defaultRegion": "eu-west-1",
  "scriptFolder": "/home/me/aws-scripts"
}
```

Per-provider configuration lives in a top-level block named after the provider (`anthropic`, `openai`, `google`, `bedrock`, `openai-compatible`). The active provider is selected by the top-level `provider` field, and its block must exist with at least a `model` set. All other provider blocks are ignored at runtime, but you can keep them populated if you switch providers often — `aca` won't read them until you change `provider`.

The config file is created with file mode `0600` (owner read/write only) when `aca config` runs. If you edit it manually with another tool, `aca` won't re-permission it on read — that's on you.

### Top-level keys

| Key | Default | Meaning |
|---|---|---|
| `provider` | `anthropic` | Active LLM provider: `anthropic` \| `openai` \| `google` \| `bedrock` \| `openai-compatible`. The matching top-level block must exist and contain a `model`. |
| `anthropic`, `openai`, `google` | — | Per-provider blocks for the three keyed providers. See "Per-provider keys" below. |
| `bedrock` | — | Bedrock provider block. See "Bedrock" below. |
| `openai-compatible` | — | Block for any OpenAI-compatible server (LM Studio, Ollama, vLLM, LiteLLM, ...). See "OpenAI-compatible servers" below. |
| `defaultRegion` | — | AWS region injected into every AWS CLI command when the agent didn't specify one |
| `caching` | `true` | Enable prompt caching for providers that support it. See "Prompt caching" below. |
| `maxSteps` | `15` | Hard cap on agent reasoning/tool steps per request (range 1-50) |
| `reasoning` | `provider-default` | How much the model thinks per step: `provider-default` \| `none` \| `minimal` \| `low` \| `medium` \| `high` \| `xhigh` \| `max`. See "Reasoning effort" below. |
| `logging` | see below | All logging knobs |
| `verbose` | `false` | Echo agent reasoning to the console as it runs |
| `autoApprove.readOnly` | `true` | Skip prompt for read-only AWS CLI commands (`describe-*` / `list-*` / `get-*` / `s3 ls`) |
| `autoApprove.all` | `false` | Skip prompt for **all AWS CLI commands** including mutating ones, and for documentation lookups. Does NOT apply to bash scripts — those always prompt. |
| `forceInteractive` | `false` | Run every AWS CLI command with inherited stdio. Persistent equivalent of `--interactive`/`-i`. Almost always leave unset and use the CLI flag for one-offs. |
| `historyLimit` | `200` | Max history entries kept in memory for context |
| `scriptFolder` | `$XDG_DATA_HOME/aws-cli-agent/scripts` | Where saved bash scripts are written |
| `docs.enabled` | `true` | Give the agent the `search_aws_documentation` and `read_aws_documentation` tools. See "AWS documentation lookup" below. |
| `docs.url` | `https://aws-mcp.eu-central-1.api.aws/mcp` | Endpoint of the AWS MCP Server (eu-central-1). For other regions see the [AWS Agent Toolkit documentation](https://docs.aws.amazon.com/agent-toolkit/latest/userguide/getting-started-aws-mcp-server.html). |

### Per-provider keys (anthropic, openai, google)

All three keyed providers accept the same three fields:

| Key | Required | Meaning |
|---|---|---|
| `<provider>.model` | yes | Model identifier (e.g. `claude-sonnet-5-5`, `gpt-6-astra`, `gemini-3.6-flash`). Required when this provider is active. |
| `<provider>.apiKey` | no | API key for this provider. **SECURITY:** putting the key here persists it to disk; prefer the env var. The env var wins if both are set. |
| `<provider>.apiKeyEnv` | no | Override the env var name read for this provider. Default names: `ANTHROPIC_API_KEY`, `OPENAI_API_KEY`, `GOOGLE_GENERATIVE_AI_API_KEY`. |

**API key resolution order** (highest priority first):

1. Env var named by `<provider>.apiKeyEnv` (if that field is set).
2. Default env var for the provider (e.g. `ANTHROPIC_API_KEY`).
3. `<provider>.apiKey` from the config file.

### Bedrock

When `provider = "bedrock"`, configure model, region, and (optionally) profile in the `bedrock` block:

```json
{
  "provider": "bedrock",
  "bedrock": {
    "model": "us.anthropic.claude-sonnet-5-5",
    "region": "us-east-1",
    "profile": "shared-services"
  }
}
```

- **Model IDs**: Bedrock uses fully-qualified inference-profile IDs. The `us.` / `eu.` / `apac.` prefix is required for most newer Anthropic models. Use `aws bedrock list-inference-profiles --region <region>` to discover what your account can invoke.
- **`bedrock.profile`** is independent from operational profiles. The agent calls Bedrock under `bedrock.profile`, but each AWS CLI command it issues uses its own `--profile` (resolved from the user's prompt / history). This is the right pattern when one account holds Bedrock entitlements and other accounts hold workloads.
- If `bedrock.region` is unset, falls back to `AWS_REGION` / `AWS_DEFAULT_REGION` env vars.
- Bedrock uses the AWS credential chain — there's no `apiKey` field.

### OpenAI-compatible servers (LM Studio, Ollama, ...)

`provider = "openai-compatible"` talks to any server that implements the OpenAI Chat Completions API (`POST <baseURL>/chat/completions`). That covers local runtimes like LM Studio and Ollama as well as self-hosted gateways such as vLLM or LiteLLM.

LM Studio (start the server in the Developer tab, default port 1234):

```json
{
  "provider": "openai-compatible",
  "openai-compatible": {
    "name": "lmstudio",
    "baseURL": "http://localhost:1234/v1",
    "model": "qwen2.5-coder-7b-instruct"
  }
}
```

Ollama (`ollama serve`, default port 11434; `ollama pull` the model first):

```json
{
  "provider": "openai-compatible",
  "openai-compatible": {
    "name": "ollama",
    "baseURL": "http://localhost:11434/v1",
    "model": "qwen2.5-coder-7b-instruct"
  }
}
```

| Key | Required | Meaning |
|---|---|---|
| `openai-compatible.model` | yes | Model identifier exactly as the server lists it (`curl <baseURL>/models`). |
| `openai-compatible.baseURL` | yes | Endpoint base URL including the `/v1` suffix. |
| `openai-compatible.name` | no | Label for this endpoint in logs and provider metadata. Default `openai-compatible`. |
| `openai-compatible.apiKeyEnv` | no | Env var to read a key from, if the endpoint needs one (sent as `Authorization: Bearer ...`). There is no default env var name. |
| `openai-compatible.apiKey` | no | Key stored in config. **SECURITY:** persists to disk; prefer `apiKeyEnv`. |

If neither key field is set, requests go out without an `Authorization` header, which is what local LM Studio / Ollama servers expect.

Notes:

- **The model must support tool calling.** The agent works entirely through tools. Pick a model the server runs with tool/function calling enabled (e.g. recent Qwen, Llama 3.1+, Mistral, gpt-oss). Models without tool support will answer in plain text and never execute anything.
- **Small models make more mistakes.** Everything in the warning section applies twice over. Read every `Command:` before approving it.
- **Context window.** The system prompt plus tool definitions are ~7,000 tokens before any AWS output. Ollama's default context length is often smaller and truncates silently; raise it (e.g. `OLLAMA_CONTEXT_LENGTH=32768 ollama serve`, or the context-length setting in LM Studio).
- **Data stays where the server is.** With a local server, prompts and AWS CLI output never leave your machine. With a remote endpoint, the warning section about data going to the model provider applies to that endpoint's operator.

### Logging

```json
"logging": {
  "level": "error",
  "auditLog": true,
  "reasoningLog": false,
  "usageLog": true
}
```

| Key | Default | Meaning |
|---|---|---|
| `logging.level` | `error` | General-log verbosity: `silent` \| `error` \| `warn` \| `info` \| `debug` \| `trace`. Override per run with `--log-level`. |
| `logging.auditLog` | `true` | Write `audit.log` — JSONL trail of every executed command/script with full stdout/stderr/exit code. Bash scripts also log full source. Documentation searches and reads are logged with the server, the query or URL sent, and the result returned to the agent. |
| `logging.reasoningLog` | `false` | Write `reasoning.log` — text record of agent reasoning steps and tool calls. |
| `logging.usageLog` | `true` | Write `usage.log` — one JSONL entry per `aca` invocation with token totals (input + completion + total + cache hit/miss). |

### Reasoning effort

`reasoning` sets how much the model thinks before each step, using the AI SDK's provider-neutral `reasoning` option. Each provider translates it to its own setting:

| Provider | Sent for `"medium"` |
|---|---|
| `anthropic` | adaptive thinking with `effort: "medium"` (on newer Claude models; older ones get a thinking budget) |
| `bedrock` (Claude models) | adaptive thinking with `maxReasoningEffort: "medium"` |
| `openai`, `openai-compatible` | `reasoning_effort: "medium"` |

The default, `provider-default`, sends nothing, so each model runs at its provider's default. Keep it for models or local servers that reject a reasoning setting. For Claude Sonnet 5.5, `medium` is a good starting point for multi-step tool use: Anthropic reports it usually finishes in fewer steps and costs less than the provider default (`high`). Override per run with `--reasoning <level>`.

### `defaultRegion` and `--region`

If `defaultRegion` is set, `aca` appends `--region <value>` to every AWS CLI command the agent runs — **only when the agent didn't already specify a region itself**. The agent's choice (driven by the user's prompt or history) always wins. Override per run with `--region`.

```bash
aca --region eu-west-1 "list ec2 instances in my-staging"
```

### Prompt caching

`aca` sends the same system prompt on every step of every invocation — roughly 3,300 tokens of stable content. When `caching: true` (the default), this prefix is marked cacheable on providers that support it:

| Provider | Caching behavior |
|---|---|
| **Anthropic (direct)** | Cached via `cache_control: ephemeral`. Reads cost ~10% of normal input tokens. Writes cost ~125%. TTL ~5 minutes. |
| **Bedrock (Anthropic models)** | Cached via Bedrock's `cachePoint` API. Same economics as Anthropic-direct. Other Bedrock models (Nova, Llama) may or may not support caching depending on the underlying model. |
| **OpenAI** | Auto-caches any prompt over 1,024 tokens; the `caching` flag is ignored (and unnecessary). |
| **Google Gemini** | Caching API isn't wired up in this version. The `caching` flag is silently ignored. |
| **OpenAI-compatible** | No cache markers are sent; the `caching` flag is ignored. Some servers (e.g. llama.cpp, vLLM) reuse the prompt prefix on their own. |

The token counts written to `usage.log` include cache hit/miss accounting where available:

```json
{
  "promptTokens": 7914,
  "completionTokens": 188,
  "totalTokens": 8102,
  "cacheReadTokens": 3305,
  "cacheWriteTokens": 0
}
```

Only the system prompt is cached. Tool definitions are part of the request body the provider re-tokenizes on every call — the AI SDK doesn't propagate tool-level cache markers in the Bedrock provider, so we can't extend the cache prefix that far in this version. The realistic cost reduction is therefore around 25-40% of the input token bill on warm-cache runs (the system prompt is ~3,300 of the ~7,000-9,000 input tokens a typical run sends).

Disable with `caching: false` if you run `aca` rarely (once an hour or less), since first-call cache writes cost slightly more than uncached prompts.

### Bash scripts: execute or save

When the agent generates a bash script (e.g. for org-wide queries), `aca` shows the full script and offers a three-way choice:

```
What would you like to do with this script?
❯ Execute now
  Save to disk (/home/me/.local/share/aws-cli-agent/scripts/2026-05-14_19-12-44_list-aurora.sh)
  Cancel
```

- **Execute** — write to temp, run, audit, delete.
- **Save** — write to `scriptFolder` (default `$XDG_DATA_HOME/aws-cli-agent/scripts`) with mode 0700. The full path is shown both in the prompt and in stdout after the run.
- **Cancel** — nothing executed, nothing saved.

The prompt is **always** shown for scripts, even when `autoApprove.all` is on. Scripts are arbitrary code with shell-level capability — the auto-approve switch deliberately doesn't apply to them. `autoApprove` still affects individual AWS CLI commands as documented above.

### AWS documentation lookup

When the right command isn't obvious — an unfamiliar subcommand, unsure flag names or required parameters, the JSON shape of a structured argument, or a CLI error it can't explain — the agent can look it up with the `search_aws_documentation` and `read_aws_documentation` tools. It queries the [AWS MCP Server](https://docs.aws.amazon.com/agent-toolkit/latest/userguide/getting-started-aws-mcp-server.html), an AWS-managed endpoint whose documentation tools are public and need no AWS account or credentials. The default endpoint is in eu-central-1 (Frankfurt). To use another region, set `docs.url` to that region's endpoint; the list of endpoints is in the [AWS Agent Toolkit documentation](https://docs.aws.amazon.com/agent-toolkit/latest/userguide/getting-started-aws-mcp-server.html). The agent can search the documentation (results are verbatim page excerpts) and read a page, usually the CLI reference for the command (`docs.aws.amazon.com/cli/latest/reference/<service>/<command>.html`). For commands the model already knows, it skips the lookup.

Before a lookup is sent, `aca` shows the search phrase or page URL and the server it goes to, and asks for approval:

```
  Docs search: aws cli s3api put-bucket-lifecycle-configuration noncurrent version expiration
  Sent to: https://aws-mcp.eu-central-1.api.aws/mcp
? Send this AWS documentation lookup? (Y/n)
```

If you decline, the agent continues without the docs. Lookups can't change anything, so the prompt is there to let you check what leaves your machine. Set `autoApprove.all: true`, or pass `--auto-approve` for one run, to skip it. `autoApprove.readOnly` doesn't cover lookups. If the server can't be reached, the agent builds the command without it. Every lookup, including declined and failed ones, is written to `audit.log` (`type: "docs_search"` or `"docs_read"`) with the server, the query or URL, and the result the agent got back.

**Privacy:** search phrases and page URLs are sent to the AWS MCP Server. The agent is told never to include account IDs, resource names, or ARNs in a query, but if no request data may leave your machine except to your LLM provider, set `"docs": { "enabled": false }`. When it's disabled, neither tool is registered.

## CLI options

```
aca [options] [request...]

Options:
  -v, --verbose            echo agent reasoning to the console as it runs
  --log-level <level>      override logging.level for this run:
                           silent | error | warn | info | debug | trace
  --auto-approve           auto-approve all commands, scripts, and docs lookups (dangerous)
  --profile <name>         hint the agent to use this AWS profile
  --region <name>          override defaultRegion for this run
  -i, --interactive        force AWS CLI commands to inherit your terminal
                           (for shells, port-forwards, log tails — common
                           patterns auto-detect; this is the manual override)
  --reasoning <level>      override reasoning for this run: provider-default |
                           none | minimal | low | medium | high | xhigh | max

Commands:
  run <request...>         (default) execute a natural-language request
  config                   print path to config file (creates defaults if missing)
  history [-n <count>]     print recent history entries
  paths                    print paths used by aws-cli-agent
```

## Interactive prompting

The agent can ask you questions mid-reasoning when it's missing information.
You'll see prompts like:

```
? Agent needs input:
? Which profile? (Use arrow keys)
❯ prod-us-east-1
  staging-us-east-1
  dev-eu-west-1
```

Four question kinds are supported:

- **choice** — pick one from a finite list (used for profiles, buckets,
  matched resources). Arrow keys + Enter.
- **text** — free-form input, optionally with a default value.
- **confirm** — yes/no decision before risky actions.
- **secret** — hidden input for short secrets like MFA codes. Long-lived AWS
  credentials never come through here; those come from your AWS profile.

For requests that need multiple values up front (e.g. source profile +
target profile + region for a cross-account copy), the agent asks them in
sequence as one batched conversation rather than across multiple model
calls.

The agent is instructed to **ask rather than guess** whenever a required
value is unclear. If you find it guessing wrong on your particular workflow,
make the request more specific or check `~/.local/state/aws-cli-agent/reasoning.log`
to see where it inferred the value from.

## Where state lives (XDG)

Two directories under XDG. State (logs, history) is co-located in one place; user-curated data (saved scripts) lives separately:

| Purpose | Path |
|---|---|
| Config | `$XDG_CONFIG_HOME/aws-cli-agent/config.json` |
| State (history, all logs) | `$XDG_STATE_HOME/aws-cli-agent/` |
| Saved scripts (default) | `$XDG_DATA_HOME/aws-cli-agent/scripts/` |

State directory contents:
```
~/.local/state/aws-cli-agent/
├── history.jsonl       # past requests, for context
├── general.log         # general operational log
├── audit.log           # JSONL audit trail of every executed command and docs lookup
├── reasoning.log       # text log of agent reasoning per step
└── usage.log           # JSONL token totals per invocation
```

Run `aca paths` to see the actual resolved locations on your system.

## Architecture

```
   your machine
   ┌────────────────────────────────────────────────────────┐
   │                                                        │
   │   you type a request in the terminal                   │
   │                       │                                │
   │                       ▼                                │
   │            ┌──────────────────────┐                    │
   │            │  agent loop          │                    │
   │            │  (Vercel AI SDK,     │                    │
   │            │   streamText)        │                    │
   │            └──────────┬───────────┘                    │
   │                       │                                │
   │           selects a tool to call:                      │
   │             - query_history                            │
   │             - list_aws_profiles                        │
   │             - prompt_user / prompt_user_multi          │
   │             - execute_aws_command                      │
   │             - execute_bash_script                      │
   │             - search_aws_documentation /               │
   │               read_aws_documentation (AWS MCP Server)  │
   │                       │                                │
   │                       ▼                                │
   │            ┌──────────────────────┐                    │
   │            │  approval gate       │                    │
   │            │  (skipped if         │                    │
   │            │   auto-approved or   │                    │
   │            │   read-only tool)    │                    │
   │            └──────────┬───────────┘                    │
   │                       │ y                              │
   │                       ▼                                │
   │            ┌──────────────────────┐                    │
   │            │  aws CLI subprocess  │ ◀── credentials    │
   │            │                      │     from ~/.aws    │
   │            └──────────┬───────────┘     (profiles,     │
   │                       │                  SSO cache)    │
   │                       ▼                                │
   │            stdout printed verbatim to terminal         │
   │                                                        │
   │                                                        │
   │   state on disk (XDG paths):                           │
   │     config.json    history.jsonl                       │
   │     general.log    audit.log                           │
   │     reasoning.log  usage.log                           │
   │     saved scripts/                                     │
   │                                                        │
   └─────────────────────┬──────────────────────────────────┘
                         │
              messages + tool definitions (HTTPS)
                         │
                         ▼
   ┌────────────────────────────────────────────────────────┐
   │  LLM provider                                          │
   │    Anthropic · OpenAI · Google · Bedrock ·             │
   │    OpenAI-compatible (LM Studio, Ollama, ...)          │
   │    prompt cache (~5 min TTL) — system prompt only      │
   └────────────────────────────────────────────────────────┘
```

**The agent loop.** `aca` uses the Vercel AI SDK's `streamText` to run a multi-step reasoning loop, hard-capped by `maxSteps`. Each step: the model emits reasoning text (streamed live to the console when `verbose` is on), decides on a tool call, the host runs the tool (with approval if needed), and the result feeds back into the next step's prompt. The loop terminates when the model emits a final text response with no tool call, or when `maxSteps` is reached.

**Stateless server-side, with one caveat.** Each call to the LLM provider includes the full conversation history — system prompt, tool definitions, original user request, every prior step's reasoning and tool results. The provider doesn't retain conversation state between calls. **One exception:** when prompt caching is enabled, the provider temporarily stores the cached prefix (the system prompt, ~3,300 tokens) for ~5 minutes so subsequent calls within that window can replay it cheaply. Nothing else is retained.

**Local-only state.** Everything `aca` remembers is on your machine. History (`history.jsonl`), logs (`general.log`, `audit.log`, `reasoning.log`, `usage.log`), and config all live under XDG paths. Saved scripts go to `$XDG_DATA_HOME/aws-cli-agent/scripts/` by default. No remote backend, no telemetry. The only outbound traffic besides the LLM provider and your own AWS CLI calls is documentation lookups (see "AWS documentation lookup"), which you can turn off.

**Tools as the safety boundary.** The model can only affect the outside world through tools. Two of them — `execute_aws_command` and `execute_bash_script` — are the destructive paths. Both prompt for user approval by default; read-only AWS CLI commands may auto-approve depending on `autoApprove.readOnly`; bash scripts **always** prompt regardless of auto-approve settings.

**stdout vs. stderr discipline.** `aca` reserves stdout exclusively for the AWS CLI's verbatim output. Everything `aca` itself emits — approval prompts, reasoning lines, agent narrative, error summaries, status footers — goes to stderr. The discipline means you can pipe `aca` like the underlying `aws` command:

```bash
aca "list buckets in my-staging" | jq -r '.[].Name'  # works
aca "list ec2 instances" > instances.json            # works
aca ... 2>/dev/null                                  # silence the agent's chrome
```

Without this rule, the approval prompts and reasoning lines would land in the next process's stdin and corrupt downstream tools. With it, the agent is invisible to pipelines — exactly as if you'd run the `aws` command directly.

## Trademark & affiliation

`aws-cli-agent` (`aca`) is an independent project, not affiliated with or
endorsed by Amazon Web Services. "AWS" and "Amazon Web Services" are
trademarks of Amazon.com, Inc.

## License

MIT
