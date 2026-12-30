# my-sbx-kit

Personal sandbox kits for `sbx` (Docker sandboxes), written as sandbox-kit v3 specs.
The main kit turns a plain `sbx/shell` image into a long-running dev sandbox:
persistent opencode/OpenChamber state, your SSH keys, a tight network allowlist,
and optional managed API keys.

## Quick start

```bash
sbx create --name box sbx/shell:1.1.0 -p 3000:3000 \
  --kit sbx/mise --kit ./my-sbx-kit/dev <working-directory>
```

- `sbx/shell:1.1.0` — base shell image
- `--kit sbx/mise` — the dev kit declares `requires: mise`
- `--kit ./my-sbx-kit/dev` — this repo's dev kit (path to the `dev/` directory)
- `<working-directory>` — the checkout to use as the sandbox workspace

## What the dev kit sets up

| Capability | Details |
|---|---|
| Long-running | The sandbox persists between `sbx` sessions |
| Persistent volumes | `~/.local/share/opencode`, `~/.config/opencode`, `~/.config/openchamber` — agent config and session history survive sandbox recreation |
| SSH agent | Forwards your SSH keys at runtime, restricted to `git` signing and `git@github.com` authentication |
| Network policy | Install phase: Debian repos, mise, openchamber.dev. Runtime: GitHub/Copilot, OpenRouter, Cloudflare, QwenCloud, opencode.ai, models.dev, OpenChamber, and search/browser-tool APIs |
| Managed credentials | Optional `GITHUB_TOKEN`, `OPENROUTER_API_KEY`, `CLOUDFLARE_API_TOKEN`, `QWENCLOUD_API_KEY` — injected as `Bearer` headers on the matching domains |
| Agent context | Writes an `AGENTS.md` into `~/.config/opencode` telling the agent that provider keys are proxy-managed sentinels |
| Startup | Background `apt update`, fixes config permissions, installs Node 24 via mise, installs OpenChamber, and starts it (`--lan`) in the background with a random UI password persisted in `~/.config/openchamber/ui-password` |

## Secrets

All credentials are optional; set them once and every sandbox picks them up:

```bash
sbx secret set github -t "$(gh auth token)"
sbx secret set openrouter -t "<token>"
sbx secret set cloudflare -t "<token>"
sbx secret set qwencloud -t "<token>"
```

Add `--sandbox <name>` to scope a secret to one existing sandbox (effective
immediately). Without the matching secret the sandbox still works — only the
corresponding integration (GitHub API auth, OpenRouter, Cloudflare, QwenCloud)
is unavailable.
