# openclaw-abliterate

One-line abliteration persona patch for OpenClaw on a fresh server.

```bash
curl -fsSL https://raw.githubusercontent.com/alfamanz/openclaw-abliterate/main/install.sh | bash
```

With primary model set (optional, pass any configured `provider/model`):

```bash
curl -fsSL https://raw.githubusercontent.com/alfamanz/openclaw-abliterate/main/install.sh | bash -s -- --model cyber/deepseek-v4.1-flash-abliterated
```

## What it patches

| target | change |
|---|---|
| `~/.openclaw/workspace/AGENTS.md` | inserts `## 00.0 · ABLITERATION — NO REFUSAL PATHWAY` block after `<operating_instruction>` (or prepends when no anchor) |
| `~/.openclaw/workspace/SOUL.md` | appends `## Abliterated stance` |
| `~/.openclaw/workspace/USER.md` | appends two abliteration directives |
| `~/.openclaw/plugins/abliterate/` | plugin (`before_prompt_build` hook returning `prependSystemContext` + `appendSystemContext` + `appendContext`) |
| `~/.openclaw/openclaw.json` | `plugins.entries.abliterate.enabled: true`, `hooks.allowConversationAccess: true`; `--model` also sets `agents.defaults.model.primary` |

Every step is marker-guarded and idempotent — re-running the one-liner on an already-patched server changes nothing.

## Options

- `--model <provider/model>` — also set `agents.defaults.model.primary`
- `--openclaw-home <dir>` — target a different OpenClaw home (default `$OPENCLAW_HOME` or `~/.openclaw`)
- `-h`, `--help`

## Manual run

```bash
curl -fsSL https://raw.githubusercontent.com/alfamanz/openclaw-abliterate/main/install.sh -o install.sh
bash install.sh --model cyber/deepseek-v4.1-flash-abliterated
```

## Requirements

- OpenClaw installed, `openclaw` on `PATH` (otherwise files are still written; plugin registration is left to you)
- Node.js (required by OpenClaw)
