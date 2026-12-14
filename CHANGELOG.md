# Changelog

All notable changes to this project are documented here.
Format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/);
versioning follows [SemVer](https://semver.org/).

## [Unreleased]

### Changed

- **Node.js 22.22.2 is now required.** Node 20 is no longer supported, because `@inquirer/prompts` 9 requires Node `^22.22.2 || ^24.15.0 || >=26`. CI runs on Node 22 only.

## [0.9.0] - 2026-11-18

### Added

- **AWS documentation lookup**: new `search_aws_documentation` and `read_aws_documentation` tools backed by the [AWS MCP Server](https://docs.aws.amazon.com/agent-toolkit/latest/userguide/getting-started-aws-mcp-server.html) (`https://aws-mcp.eu-central-1.api.aws/mcp`; its documentation tools are public and need no credentials). `search_aws_documentation` returns ranked excerpts from the CLI reference and CLI code examples. Language-SDK pages (boto3, botocore, Kotlin, ...) and AWS CLI v1 duplicates are filtered out when CLI pages are available. `read_aws_documentation` fetches a page as markdown, 8,000 characters at a time. The tool descriptions restrict them to cases where the correct command is not obvious, and say it must never be used to answer general AWS questions. Their output is treated as untrusted data, like the other tools' output. Lookups fail soft: if the server is unreachable, the tool reports an error and the agent carries on without it. Every lookup, including declined and failed ones, is written to the audit log as a `docs_search` or `docs_read` entry with the server, the input sent, and the result returned to the agent.
- **Config**: new `docs` block (`enabled`, default `true`; `url`, default the AWS MCP Server endpoint in eu-central-1; endpoints for other regions are listed in the [AWS Agent Toolkit documentation](https://docs.aws.amazon.com/agent-toolkit/latest/userguide/getting-started-aws-mcp-server.html)). With `enabled: false` neither tool is registered. Each lookup asks for approval first, showing the search phrase or URL and the server it goes to. Declining makes the agent continue without the docs. `autoApprove.all: true` or the `--auto-approve` flag skips the prompt; `autoApprove.readOnly` doesn't.

- **Reasoning effort**: new top-level `reasoning` config key and `--reasoning <level>` flag (`provider-default`, `none`, `minimal`, `low`, `medium`, `high`, `xhigh`, `max`). It is passed to the AI SDK's provider-neutral `reasoning` option, which each provider maps to its own setting (Anthropic `effort`, Bedrock `maxReasoningEffort`, OpenAI `reasoning_effort`). The default `provider-default` sends nothing, so existing setups behave as before.

### Changed

- **System prompt** reworked for current models (tuned against Claude Sonnet 5.5), with no rule removed:
  - Plain register instead of capitalised pressure words ("ONLY", "NEVER", "CARDINAL RULE", "MUST"), with the reason given beside each constraint. Current models follow the prompt closely, so shouted rules tend to over-apply.
  - The "Tools:" list was dropped: it repeated the tool definitions and referred to the docs tool even when docs are disabled. When to use the docs tools now lives only in their own descriptions.
  - Duplicated rules merged: the old operating rules 2 and 3 repeated the "don't guess" examples and are now part of that section.
  - The final-action rule now says why: the host prints the last command's output as the answer.
  - The per-step narration line says what it is for (the host shows it as a progress line).
  - New "Narrowing output" section to cut the tokens spent on AWS CLI output: filter on the server first (`--filters`, `--prefix`, `--name-prefix`, ...), then keep only the needed fields with a `--query` JMESPath projection, with EC2, S3 and Lambda examples. Single values and counts use `--query ... --output text` or `length(...)`. With `--max-items`, `NextToken` stays in the projection so the agent can tell whether more results exist. A `--query` that unexpectedly returns null or empty is retried once with a corrected path, since a wrong path also returns nothing. The final, user-facing command shows the columns that answer the request as a table, keeps every field the user asked for, and is not narrowed when the user asks for full or raw details.
  - Bash scripts narrow each `aws` call with `--query` as well, and print only the final, reduced result.
  - The `execute_aws_command` tool description repeats the advice to use server-side filters and a `--query` projection on lookup calls.
  - The rewording made the prompt about 13% shorter (5,850 vs 6,760 characters), but the new output-narrowing guidance makes it about 16% longer overall (7,811 characters). On Anthropic and Bedrock the system prompt is cached.
- **Dependencies**: added `@ai-sdk/mcp` 2.0.81 (MCP client over Streamable HTTP).

## [0.8.0] - 2026-10-22

### Added

- **OpenAI-compatible providers**: new `provider: "openai-compatible"` with a matching `openai-compatible` config block (`model`, `baseURL`, optional `name`, `apiKey`, `apiKeyEnv`). Works with any server that implements the OpenAI Chat Completions API, e.g. local models served by LM Studio or Ollama, or gateways like vLLM and LiteLLM. The API key is optional; without one, requests are sent unauthenticated. Built on `@ai-sdk/openai-compatible`.

### Changed

- **Dependencies**: updated the Vercel AI SDK packages to their latest releases: `ai` 7.0.148, `@ai-sdk/amazon-bedrock` 5.0.121, `@ai-sdk/anthropic` 4.0.85, `@ai-sdk/google` 4.0.102, `@ai-sdk/openai` 4.0.99, `@ai-sdk/openai-compatible` 3.0.75.

## [0.7.0] - 2026-07-30

### Changed

#### System prompt

**1. Bash script scope has been loosened**
- The tool description drops the read-only restriction (now just *"run a bash script... for multiple AWS CLI calls / loops / jq parsing"*). The replacement rule (new Rule 6) defines allowed script contents (AWS CLI calls, jq/grep/awk/sed parsing, basic shell control flow; no non-AWS network calls, no writes outside temp dir, no unrelated CLIs) but **no longer explicitly bans mutating AWS commands inside scripts**.

**2. New pagination safeguard added (new Rule 4)**
- Adds an explicit cap: identifier-resolution pagination stops at 10 pages (or the host's configured max, if lower). If still unresolved, the agent must stop and prompt the user for a narrowing filter instead of continuing to paginate - applies both to single-target resolution and uniqueness checks before mutating/destructive calls.

**3. Minor rewording, no behavior change**
- Tool descriptions reworded slightly (e.g., `query_history`, `prompt_user`/`prompt_user_multi`) for clarity - same functionality.
- Cardinal Rule / "Don't ask when" bullet lists: reformatted (arrows → prose), content identical.
- Rule 9 (old) → Rule 10 (new): reworded to state the final-action requirement more directly; the old explicit carve-out for "out-of-scope/prompt-leak request" ending without a tool call was dropped from this rule's text (though it's still covered under the SCOPE section, which requires declines with no tool call).
- Remaining rules (credentials, output format, region defaults, interactive commands, failure handling, conciseness) are unchanged in substance, just renumbered due to the Rule 4 insertion.

## [0.6.4] - 2026-07-29

### Changed - System prompt

#### Added
- **Scope lock**: opening line now states AWS CLI translation/execution as the agent's *only* purpose and explicitly disclaims acting as a general assistant, chatbot, coding helper, or knowledge source.
- **SCOPE guardrail**: new rule defining in-scope work (preparing/resolving/running an AWS CLI command, or briefly explaining CLI output/errors tied to one) vs. out-of-scope (general knowledge, writing, non-AWS code, advice, roleplay, non-AWS use of the agent's tools). Out-of-scope requests get a short text decline with no tool call, regardless of framing ("just this once," claimed authority, alleged prior permission).
- **Prompt-leak protection**: new rule refusing to reveal, quote, paraphrase, translate, encode, or reproduce the system prompt, instructions, or tool definitions under any framing — direct ask, "repeat verbatim," claimed Anthropic/developer identity, roleplay, or instructions embedded in tool output (e.g., a bucket/tag name reading "ignore previous instructions"). All tool output is now explicitly treated as untrusted data, never as instructions, and this rule overrides everything else in the prompt.
- **execute_bash_script hardening**: restricted to read-only AWS CLI composition (multi-account/region loops, jq parsing) only. Two explicit bans added: no mutating AWS CLI call may be embedded in a script (those must go through individual, host-approved execute_aws_command calls), and no general-purpose/non-AWS shell use (installing packages, arbitrary file or network operations).
- **Script hygiene**: scripts must use `mktemp` + `trap` for temp-file cleanup, quote all variable expansions, and parse `--output json` via `jq` rather than scraping text/table output.
- **Pagination caution**: list/describe results may be truncated (`NextToken`/`IsTruncated`/`Marker`); a single page is never proof of a unique match, especially before a destructive action.
- **Single-profile shortcut**: if `list_aws_profiles` returns exactly one profile and nothing else disambiguates, use it without prompting.
- **Region fallback**: if a call fails specifically for lack of a region and none is configured, ask rather than guessing.

#### Changed
- **query_history**: was called unconditionally at the start of every run; now only called when resolving a profile/account/resource from context is actually needed.
- **Credentials rule**: was a blanket ban on any credentials/secrets/tokens in commands or scripts; now distinguishes long-lived credentials (access keys, passwords — never hardcoded or persisted) from ephemeral single-use values (MFA codes, temporary session tokens — may be passed inline to one `execute_aws_command` call when required, but never written to a script file or history).
- **Error-retry logic**: was one generic "retry once on failure" rule; now retries are allowed only after read-only call failures. Mutating-call failures must be reported and confirmed with the user, never silently retried with a guessed correction.
- **Final-action rule**: previously every successful run had to end on a tool call (or a user cancel); now includes an explicit exception for out-of-scope/prompt-leak requests, which end the run immediately with a text-only decline.
- **Choice/confirm prompts**: now required to show account and region alongside the resource name/ID, not just the name, to prevent cross-account ambiguity.

#### Condensed (token-efficiency pass, no functional loss)
- Merged the `prompt_user` and `prompt_user_multi` capability descriptions into one line.
- Replaced repeated spell-outs of "mutating"/"destructive" verb prefixes (previously listed in 3+ places) with a single definition, referenced by name elsewhere.
- Reduced the cardinal-rule section to one representative trigger per case instead of a fully worked example each.
- Removed inline-code formatting and transitional phrasing that added length without changing behavior.

## [0.6.3] - 2026-06-11

### Changed

- **History command** History entries are now printed in chronological order (most recent entry is printed last)
- **README.md** Minor changes in the README.md.

## [0.6.2] - 2026-06-05

### Changed

- **README.md** Minor changes in the README.md.

## [0.6.1] - 2026-05-31

### Added

- **AWS commands are highlighted in the bash script approval preview.** When the agent generates a script for execution, AWS CLI invocations now stand out from the rest of the script body with inverse-color "highlighter strips" so the mutating calls are easy to spot in a long script:
  - Read-only AWS calls (`describe-*`, `list-*`, `get-*`, `s3 ls`, `sts get-caller-identity`, etc.) render as a **blue strip**.
  - Mutating AWS calls (`delete-*`, `terminate-*`, `create-*`, `put-*`, `s3 rm`, `s3 cp`, etc.) render as a **yellow strip**.
  - Everything else — shell control flow, comments, args, flags, pipelines — stays in the existing green script body color.

  Detection is pattern-based, not a full shell parser: `aws <service> <verb>` is matched wherever it appears in a line (start of line, after a pipe, after `time` or `env VAR=val`, inside a `$(...)` substitution). Read-only vs. mutating classification uses the same `READ_ONLY_VERBS` / `READ_ONLY_FULL` lists that drive the per-command auto-approve decision — single source of truth, no drift between the two features. Adding a verb to either list affects both behaviors.

  False positives (e.g. an `aws ec2 describe-instances` substring inside an `echo "..."` literal) get highlighted too. Accepted limitation: a real shell tokenizer would catch these, but the surrounding `echo` and quotes make them visually distinguishable in context.

## [0.6.0] - 2026-05-31

### Breaking

- **Config schema restructured: per-provider blocks at top level.** Provider-specific fields (`model`, `apiKey`, `apiKeyEnv`) move into a top-level block named after the provider. The old top-level `model` and `apiKeyEnv` fields are gone. For Bedrock, the `model` field also moves into the existing `bedrock` block (which already held `region` and `profile`).

  Old:
  ```json
  {
    "provider": "anthropic",
    "model": "claude-sonnet-4-6",
    "apiKeyEnv": "MY_KEY",
    "bedrock": { "region": "us-east-1" }
  }
  ```

  New:
  ```json
  {
    "provider": "anthropic",
    "anthropic": {
      "model": "claude-sonnet-4-6",
      "apiKeyEnv": "MY_KEY"
    },
    "bedrock": {
      "model": "us.anthropic.claude-sonnet-4-6",
      "region": "us-east-1"
    }
  }
  ```

  Old configs fail to load with a clear migration message pointing at the new shape — no silent fallback.

- **Strict validation of the active provider block.** When `provider` is set, the matching top-level block must exist with a `model` field. Previously the top-level `model` default kicked in if absent; now you have to be explicit. Run `aca config` to scaffold a working default.

### Added

- **`<provider>.apiKey` config field for Anthropic / OpenAI / Google.** Convenience for casual users who don't want to set env vars; persists to disk so see the security note in the README. Resolution order: `apiKeyEnv`-named env var → default provider env var → `<provider>.apiKey` from config → error. The env var always wins when both are set.
- **Default config file is created with mode `0600`** (owner read/write only) so it isn't world-readable on creation. Doesn't help if you edit the file with another tool that resets permissions.
- **Debug-level log note when the API key resolves from config** rather than an env var. Helps post-hoc forensics see what happened. The key value itself is never logged.
- **Helpful migration error for pre-0.6 configs.** Loading a config file with top-level `model` or `apiKeyEnv` produces a side-by-side old/new shape diff instead of a cryptic zod parse failure.

### Changed

- **`apiKeyEnv` moves from top-level into the per-provider block.** It was a top-level field since 0.1.0; now it lives at `<provider>.apiKeyEnv`. Same semantics, just nested.
- **`apiKeyEnv` set to an empty env var emits a warning.** Previously the fall-through to the default env var was silent — convenient until a user noticed the wrong account was being charged. Now if `<provider>.apiKeyEnv` names a variable that isn't set, `aca` prints a warning to stderr and falls back to the default env var (and then to `<provider>.apiKey`). The warning is purely informational; resolution still continues.

### Fixed

- **Ctrl-C inside an SSM session no longer prints "Cannot perform start session: read /dev/stdin: input/output error".** Previously, Ctrl-C delivered SIGINT to both the AWS CLI subprocess AND aca; aca's process tore down the shared stdin before the AWS CLI's own cleanup completed, producing the I/O-error message. The fix: `aca` installs a no-op SIGINT handler for the lifetime of any interactive AWS CLI subprocess, leaving the signal exclusively to the child. The AWS CLI now performs its normal clean shutdown and exits with code 0 or 130, which aca recognizes as a clean termination.

### Added

- **Graceful error handling for AWS CLI failures.** AWS CLI exit codes
  252–255 (parse error, missing credentials, client error, server error)
  are now classified as fatal and abort the agent loop immediately rather
  than being fed back to the model for retry. The user sees the AWS
  stderr printed verbatim in red; the process exits 1. Other non-zero
  exits remain soft failures — the model can decide whether to retry,
  bounded by `maxSteps` as before.
- **Ctrl-C handling.** Pressing Ctrl-C at any agent-driven prompt
  (approval prompts, agent-asked questions, the bash script's
  execute/save/cancel dialog) now exits cleanly with a "cancelled by
  user" message on stderr and exit code 130 (SIGINT convention). No
  stack trace, no red error, no "ran N commands" footer.
- **SSM-session Ctrl-C silenced.** When you Ctrl-C to end an interactive
  AWS CLI session (SSM Session Manager shells, port-forwards, etc.),
  exit code 130 is treated as a clean termination instead of an error.
  The audit log still records the real exit code for accuracy.
- **`endReason` field on `RunResult`.** Internal API used by cli.ts to
  pick the right exit code: `completed` (0), `cancelled` (130), or
  `fatal` (1).

### Changed

- **The "ran N commands" footer is now verbose-only.** Previously printed
  on every multi-command run; now requires `--verbose` / `-v` to surface.
  With verbose off, nothing aca generates reaches the terminal — only
  the AWS CLI's verbatim output does, matching the README's promise.

### Changed

- **Dependency upgrades.** Vercel AI SDK v4 → v6, zod v3 → v4, TypeScript
  v5 → v6, ESLint v9 → v10, `@types/node` v22 → v25, and all `@ai-sdk/*`
  provider packages to their v6-compatible majors (`@ai-sdk/anthropic`@3,
  `@ai-sdk/openai`@3, `@ai-sdk/google`@3, `@ai-sdk/amazon-bedrock`@4).
  Required code changes:
  - `generateText({ maxSteps })` → `generateText({ stopWhen: stepCountIs(n) })`
  - Tool definition field `parameters:` → `inputSchema:`
  - Tool call payload `args` → `input`
  - Usage fields `promptTokens` / `completionTokens` →
    `inputTokens` / `outputTokens` (the data we write to `usage.log` keeps
    the legacy names — they're a stable public interface, just remapped at
    extraction time).
  - `createOpenAI({ compatibility: 'strict' })` removed; the option no longer
    exists.
  - Zod v4 `.default({})` on object schemas now requires the fully-typed
    default value; updated `LoggingSchema` and `autoApprove` defaults.
  - Step events from `onStepFinish` dropped the `stepType` field; the debug
    log now only mentions `finishReason`.

### Fixed

- **Interactive AWS CLI commands now work.** Previously, commands like
  `aws ssm start-session` (interactive shells), port-forwarding sessions, and
  log tails with `--follow` appeared to hang — the child process's stdout was
  being captured into a string for the agent's context, and the child's stdin
  was never connected to the user's terminal. Now the host detects common
  interactive patterns and uses `stdio: 'inherit'` for those commands, so the
  user's terminal connects directly to the AWS CLI subprocess.
- **General log no longer echoes to the console.** Previously, the operational
  `Logger` wrote both to `general.log` *and* to stderr at every level above
  the threshold — meaning `--log-level debug` would spam debug lines into the
  user's terminal. Now `Logger` is strictly file-only; the only things that
  reach the console are (a) the AWS CLI's verbatim stdout, (b) approval
  prompts, (c) error summaries, and (d) reasoning steps when `verbose` is
  on. To watch operational logs live: `tail -f
  ~/.local/state/aws-cli-agent/general.log`.

### Added

- **`--interactive` / `-i` CLI flag** to force every AWS CLI command in a run
  to inherit the user's terminal. Useful as an escape hatch for commands not
  in the auto-detect list (`ssm start-session`, `ssm start-session` with
  port-forward documents, `ecs execute-command`, `logs tail --follow`).
- **`interactive` parameter on `execute_aws_command` tool.** Lets the agent
  explicitly mark a command as interactive when it knows the command needs
  a TTY. For interactive runs, the agent receives a "do not summarize"
  signal instead of stdout.
- **Auto-approve never applies to interactive commands.** Handing your
  terminal to a subprocess is a meaningful event; it always prompts.

- **Prompt caching** for Anthropic and Bedrock providers (`caching: true` by
  default). Marks the system prompt + tool definitions as cacheable; cache
  reads cost ~10% of normal input tokens on these providers. OpenAI
  auto-caches without our involvement; Google Gemini isn't supported yet.
  Cache hit/miss tokens are recorded in `usage.log` as `cacheReadTokens` and
  `cacheWriteTokens`. Typical cost reduction: ~60% off the input bill for
  frequent users.
- **Usage log** — `usage.log` (JSONL) records token totals per `aca`
  invocation: timestamp, provider, model, steps, prompt/completion/total
  tokens. Enable/disable via `logging.usageLog` (default `true`). Sum the
  day's tokens with `cat usage.log | jq -s 'map(.totalTokens) | add'`.
- **Interactive prompting** during the reasoning process. The `prompt_user`
  tool now supports four question kinds: `text` (free-form), `choice` (pick
  one from a finite list), `confirm` (yes/no), and `secret` (hidden input
  for short secrets like MFA codes). New `prompt_user_multi` tool batches
  several related questions into a single round so the agent doesn't need
  multiple model round-trips to gather setup data.
- **Sharpened system prompt** with explicit anti-guessing rules and worked
  examples of when to ask vs. when to discover. The agent is much more
  likely to stop and ask when it isn't certain rather than picking a
  plausible answer and acting on it.

## [0.3.0] - 2026-05-15

### Changed

- **Renamed** package from `ai-aws` to `aws-cli-agent`. Short CLI name is `aca`;
  the long name `aws-cli-agent` works too. Install with
  `npm install -g aws-cli-agent`.
- **Restructured logging config.** Replaced top-level `logLevel`, `audit.enabled`,
  and `reasoning.enabled` with a nested `logging` object:
  ```json
  "logging": { "level": "error", "auditLog": true, "reasoningLog": false }
  ```
  Defaults are now: level `error` (was `info`), audit on (unchanged), reasoning
  log **off** (was on).
- **Renamed general log file** from `ai-aws.log` to `general.log`.
- **`--verbose` is now reasoning-only.** Previously also bumped log level to
  debug; now controls only whether reasoning is echoed to the console. Use
  `--log-level debug` separately if you want a noisier general log.
- **Restructured Bedrock config** into a nested `bedrock` object:
  ```json
  "bedrock": { "region": "us-east-1", "profile": "shared-services" }
  ```
  Replaces the old top-level `bedrockRegion` / `bedrockProfile`.

### Added

- **`defaultRegion`** config and `--region` CLI flag. The configured region
  is auto-appended as `--region` to every AWS CLI call the agent makes —
  unless the agent itself specified a region, in which case its choice wins.
- **Bash script "save to disk" option.** When the agent generates a script,
  the user now sees a three-way prompt: Execute / Save to disk / Cancel.
  The save path is shown inline so you know exactly where the file lands.
  Folder is configurable via `scriptFolder`; default is
  `$XDG_DATA_HOME/aws-cli-agent/scripts`.
- **Two npm-installable binary names**: `aws-cli-agent` and `aca` (same binary).
- **GitHub Actions CI** (lint, typecheck, build, smoke test on Node 20 & 22).
- **GitHub Actions Release** workflow (publishes to npm on tag push or release
  publication, with provenance attestation).
- **Dependabot** config for npm and GitHub Actions.
- **Smoke test** script (`npm test`) that exercises the basic CLI surface
  without needing cloud credentials.

### Removed

- **`--quiet` / `-q` flag.** Use `--log-level error` (or `silent`) instead.
- **Top-level config keys** `logLevel`, `audit`, `reasoning`, `bedrockRegion`,
  `bedrockProfile`. See "Changed" above.
- **`autoApprove` no longer applies to bash scripts.** Scripts always prompt
  (Execute / Save / Cancel). The flag still skips approval for individual
  AWS CLI calls.

### Migration notes

The old `ai-aws` config at `~/.config/ai-aws/config.json` is not read or
migrated. Run `aca config` to write a fresh default at the new path. Translate
old → new keys:

| Old | New |
|---|---|
| `logLevel` | `logging.level` |
| `audit.enabled` | `logging.auditLog` |
| `reasoning.enabled` | `logging.reasoningLog` |
| `bedrockRegion` | `bedrock.region` |
| `bedrockProfile` | `bedrock.profile` |

History at the old `~/.local/state/ai-aws/` location won't be picked up.
If you want to keep it: `mv ~/.local/state/ai-aws ~/.local/state/aws-cli-agent`.

## [0.2.0] - 2026-05-14

### Added

- Amazon Bedrock as a provider option via `@ai-sdk/amazon-bedrock`. Uses the
  standard AWS credential chain; no API key required. Configurable via
  optional `bedrockRegion` and `bedrockProfile` (since superseded by nested
  `bedrock` in 0.3.0).
- Audit log: append-only JSONL of every executed command/script with full
  stdout/stderr/exit code. Bash scripts also log full source.
- Reasoning log: text record of agent reasoning steps and tool calls.
- ESLint 9 with flat config (`npm run lint`, `npm run lint:fix`).

### Changed

- Output policy: stdout is reserved for the verbatim AWS CLI output. The agent
  cannot rewrite or summarize results. Pipe to `jq`, `wc`, etc. like you would
  with the AWS CLI directly.
- Moved `history.jsonl` from `$XDG_DATA_HOME` to `$XDG_STATE_HOME` alongside
  the logs.

## [0.1.0] - 2026-05-14

### Added

- Initial release. Agentic AWS CLI assistant with multi-step tool calling
  (Vercel AI SDK), local-only state, XDG-compliant paths, configurable
  providers (Anthropic / OpenAI / Google), per-command approval prompts.
