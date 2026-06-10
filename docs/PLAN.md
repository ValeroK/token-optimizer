# Plan: `token-optimizer` — a combined caveman + headroom plugin

## Context

You want a single, cross-tool token-optimization plugin assembled from two independently-maintained upstream repos, without the two clashing, and with an easy path to pull upstream updates later.

The two upstreams turn out to be **complementary halves of the same pipeline**, not competitors:

- **caveman** (`https://github.com/juliusbrussee/caveman`) — *output* compression. The model speaks terse "caveman" prose, cutting ~65-75% of output tokens while preserving code/paths/identifiers byte-for-byte. Lightweight: pure Node.js + shell, zero runtime deps. Ships skills (`caveman*`, `cavecrew`), subagents (`cavecrew-*`), 2 hooks, an MCP server (`caveman-shrink`), and is already AGENTS.md-driven across 30+ tools.
- **headroom** (`https://github.com/chopratejas/headroom`) — *input/context* compression. Compresses tool outputs, JSON, code, logs and RAG chunks fed *into* the model (60-95% reduction, reversible). Heavy: Python 3.10+ / Rust / optional ML. Ships a Claude hooks plugin, a `headroom` CLI, and MCP tools (`headroom_compress|retrieve|stats`).

**Why this merges cleanly:** namespaces never collide (`caveman*`/`cavecrew*` vs `headroom*`/`headroom_*`); hook arrays merge; the two operate on opposite ends of the token flow. The intended outcome is one installable `token-optimizer` plugin that (a) works in Claude Code, Cursor, and other AGENTS.md tools, and (b) lets you run a one-liner to re-sync each upstream.

### Decisions locked with you
- **Vendoring:** `git subtree` (self-contained; survives marketplace install).
- **Headroom scope:** full repo vendored.
- **Name:** `token-optimizer`; sub-components keep upstream prefixes.
- **"create skill":** use the existing `skill-creator` skill to review the bundled skills' output/structure against best practices (not to fork them).

### Key architectural fact (grounded in the Claude Code plugin schema)
`plugin.json` accepts custom/array paths for `commands`, `agents`, `hooks`, and `mcpServers` — so these can point **directly into `vendor/`** and go live the instant a subtree is pulled. **`skills/` has no path override** — it is only discovered at the plugin root, so skills are the one component that must be *copied* from `vendor/` into `./skills/` by the sync script. Everything else needs no rebuild.

---

## Licensing & compliance (upstreams differ — important)

The two upstreams are under **different** permissive licenses:
- **caveman** — **MIT** (Copyright (c) 2026 Julius Brussee). `vendor/caveman/LICENSE`.
- **headroom** — **Apache License 2.0** (Copyright 2025 Headroom Contributors), ships a `NOTICE`. `vendor/headroom/LICENSE` + `vendor/headroom/NOTICE`.

MIT + Apache-2.0 are fully compatible and combinable (both permissive, no copyleft, commercial use OK; no GPL in the mix). These are obligations, not blockers. Rules to follow so we don't override/misrepresent upstream licenses:

1. **Root `LICENSE` (MIT) covers only our own authored files** — not the vendored trees. Keep the root LICENSE pure MIT (so license scanners read it correctly); do not relicense headroom. State scope in README/CLAUDE.md.
2. **Preserve upstream `LICENSE` + `NOTICE`** — `git subtree` keeps `vendor/caveman/LICENSE`, `vendor/headroom/LICENSE`, and `vendor/headroom/NOTICE`. Never delete them (satisfies MIT notice + Apache §4(a)/(c)/(d)).
3. **Add a root `NOTICE`** at vendoring time: our copyright line + reproduce/point to headroom's NOTICE attribution. Required by Apache §4(d) on redistribution. Add a `THIRD-PARTY-LICENSES.md` summarizing: own=MIT, vendor/caveman=MIT, vendor/headroom=Apache-2.0.
4. **Avoid modifying Apache-licensed files** (Apache §4(b) requires marking changed files). The planned sha256 pin to `vendor/headroom/headroom/tools.json` would trigger this — **prefer enforcing the pinned hashes from our own wrapper/config rather than editing the vendored `tools.json`**. If we must edit it, add a prominent "modified by token-optimizer" note in that file and the sync script.
5. **Trademark (Apache §6):** use the "Headroom" / "caveman" names only descriptively (origin/attribution), not as our branding.
6. **Downstream ML caveat (from headroom NOTICE):** some sentence-transformer models (relevant to `kompress-base`) may carry training-data licensing restrictions for commercial use — surface this in README if shipping/commercializing.

---

## Target structure

```
token_optimizer/                     # new git repo (git init)
├── .claude-plugin/
│   ├── plugin.json                  # combined manifest (authored)
│   └── marketplace.json             # lists the single token-optimizer plugin, source "./"
├── AGENTS.md                        # cross-tool entry: caveman rules + headroom usage notes
├── CLAUDE.md                        # maintainer notes: sync workflow + file ownership
├── README.md
├── .gitignore
├── .mcp.json                        # caveman-shrink + headroom MCP servers (authored, points into vendor)
├── hooks/
│   └── hooks.json                   # merged caveman + headroom hooks (authored, points into vendor)
├── commands/
│   └── token-optimizer.md           # /token-optimizer umbrella entry (authored; turn both layers on)
├── skills/                          # GENERATED: copied from vendor by sync script (do not hand-edit)
│   └── caveman, caveman-commit, caveman-review, caveman-help, caveman-stats, caveman-compress, cavecrew
├── vendor/
│   ├── caveman/                     # git subtree  -> juliusbrussee/caveman   (read-only mirror)
│   └── headroom/                    # git subtree  -> chopratejas/headroom    (read-only mirror)
└── scripts/
    ├── sync-upstreams.ps1 / .sh     # subtree pull both upstreams, then re-copy skills
    └── assemble-skills.ps1 / .sh    # copy vendor/*/skills/* -> ./skills/
```

**Ownership rule (write in CLAUDE.md):** `vendor/**` and `skills/**` are upstream-owned and regenerated — never hand-edit (edits are lost on next sync). All local customization lives in the authored files at the root (`plugin.json`, `.mcp.json`, `hooks/hooks.json`, `AGENTS.md`, `commands/`).

---

## Build sequence

### 1. Initialize repo + vendor both upstreams as subtrees
- `git init` in `C:\Users\kobiv\Projects\token_optimizer`; add `.gitignore` (node_modules, dist, `__pycache__`, headroom build artifacts, `.caveman-active`).
- Initial commit (need a base commit before subtree).
- Add subtrees (squashed, so the combined repo stays light on history):
  - `git subtree add --prefix vendor/caveman https://github.com/juliusbrussee/caveman main --squash`
  - `git subtree add --prefix vendor/headroom https://github.com/chopratejas/headroom main --squash`

### 2. Author the combined manifest — `.claude-plugin/plugin.json`
Point component paths into vendor where allowed:
```json
{
  "name": "token-optimizer",
  "description": "Combined token optimizer: caveman output compression + headroom context compression.",
  "author": { "name": "kobi valero" },
  "agents": ["./vendor/caveman/agents"],
  "commands": ["./commands", "./vendor/caveman/commands"],
  "hooks": "./hooks/hooks.json",
  "mcpServers": "./.mcp.json"
}
```
- **No `version` field** in `plugin.json` — omitted deliberately so we don't carry a stale hand-maintained number. The schema default applies; provenance is tracked via git + the pinned subtree commits, not a manifest version.
- Skills are intentionally omitted here — auto-discovered from `./skills/` (populated by step 5).
- `./vendor/caveman/commands` are the Codex/Gemini `.toml` stubs; harmless to Claude, useful cross-tool.

### 3. Author merged hooks — `hooks/hooks.json`
Merge caveman's two hooks (currently inline in `vendor/caveman/.claude-plugin/plugin.json`: `SessionStart` -> `caveman-activate.js`, `UserPromptSubmit` -> `caveman-mode-tracker.js`) with headroom's hooks (read from `vendor/headroom/plugins/headroom-agent-hooks/hooks/hooks.json`: `SessionStart` + `PreToolUse`). All script paths rewritten to `${CLAUDE_PLUGIN_ROOT}/vendor/.../<script>`. Same event key (e.g. `SessionStart`) holds an array with both entries — they coexist.
- Reuse, do not rewrite, the upstream hook scripts (`vendor/caveman/src/hooks/*.js`, headroom's hook command). This file is the only place wiring lives; if an upstream restructures its hooks, this one file is re-touched.

### 4. Author combined MCP config — `.mcp.json`
```json
{
  "mcpServers": {
    "caveman-shrink": {
      "command": "node",
      "args": ["${CLAUDE_PLUGIN_ROOT}/vendor/caveman/src/mcp-servers/caveman-shrink/index.js"]
    },
    "headroom": {
      "command": "headroom",
      "args": ["mcp", "serve"]
    }
  }
}
```
- `caveman-shrink` runs straight from vendor (pure Node, no install).
- Confirm headroom's exact MCP launch command from `vendor/headroom` docs during impl; headroom's MCP needs its runtime (see step 6). Document that requirement.

### 5. Skills copy step — `scripts/assemble-skills.*`
Copy `vendor/caveman/skills/*` into `./skills/` (names already prefixed -> no clash). Headroom ships no Claude "skills", so this is effectively the caveman skill set. Run on every sync. Mark `./skills/` as generated in CLAUDE.md.

### 6. Headroom runtime bootstrap
Because full headroom is vendored but its Python/Rust runtime is separate, add a short documented step (in README + the umbrella command) to install it on first use via headroom's own installer from `vendor/headroom` (e.g. `headroom install` / `pip install -e vendor/headroom`). caveman needs no install. Make the headroom MCP/hooks degrade gracefully (warn, not crash) when the runtime is absent.

### 6a. Headroom local-only hardening

**Goal:** Run Headroom with the optional accelerator binaries downloaded and verified, but with all outbound telemetry disabled. Net result: the only outbound connections are (a) one-time binary fetches from official upstream GitHub releases, and (b) the LLM provider endpoint explicitly configured. Fold the env-var setup into the headroom bootstrap (step 6) and the umbrella command (step 8); document in README + CLAUDE.md.

**1. Disable telemetry (stop the default-on beacon).** The proxy ships an anonymous usage beacon that POSTs aggregate stats (no prompts/keys) to a hardcoded Supabase endpoint every 5 min. Disable via env var so it applies to every run:
```powershell
$env:HEADROOM_TELEMETRY = "off"      # current session
setx HEADROOM_TELEMETRY off          # persist for new shells (user-level)
```
Per-invocation alternative: `headroom proxy --no-telemetry`. Verify off: at proxy startup the telemetry notice line must NOT appear and `is_telemetry_enabled()` returns false. (Beacon gate: `vendor/headroom/headroom/telemetry/beacon.py:71-74`; startup wiring: `vendor/headroom/headroom/proxy/server.py:1482`.)

**2. Allow binary downloads (keep enabled — do NOT set offline).** Leave `HEADROOM_BINARIES_OFFLINE` UNSET so accelerators download on first run. Two binaries fetched from official upstream:
- `difft` (difftastic) v0.64.0 — `github.com/Wilfred/difftastic` releases
- `scc` v3.5.0 — `github.com/boyter/scc` releases
- (`ast-grep` already installed via the `ast-grep-cli` PyPI wheel — no download)

Trigger/confirm: `headroom tools doctor` (shows each tool's state, path, version, sha_pinned). Cached to `%LOCALAPPDATA%\headroom\bin`.

**3. Verify binary integrity (recommended — close the checksum gap).** As shipped, all `sha256` entries in `vendor/headroom/headroom/tools.json` are `null`, so downloads are validated by HTTPS only, not content hash. To harden:
```powershell
Get-FileHash -Algorithm SHA256 "$env:LOCALAPPDATA\headroom\bin\difft-0.64.0-windows-x86_64\difft.exe"
Get-FileHash -Algorithm SHA256 "$env:LOCALAPPDATA\headroom\bin\scc-3.5.0-windows-x86_64\scc.exe"
```
Compare against the checksums on the upstream difftastic 0.64.0 / scc 3.5.0 release pages. **Caveat (ownership + license):** `tools.json` lives under `vendor/**` (regenerated on sync, so manual hashes get wiped) *and* is Apache-2.0 (editing it triggers the §4(b) "state changes" obligation — see Licensing & compliance). **Preferred:** enforce the verified hashes from our own wrapper/config (e.g. a post-download `Get-FileHash` check in the bootstrap/sync script that fails on mismatch), leaving the vendored `tools.json` pristine. If you instead choose to pin in-file, do it as a post-sync patch step in `scripts/sync-upstreams.*` AND add a prominent "modified by token-optimizer" note to satisfy §4(b).

**4. Confirm no other egress is active (all off by default — verify not enabled).**
- License cloud (`app.headroomlabs.ai`): off unless `license_key` set — leave unset.
- Langfuse tracing: off unless `HEADROOM_LANGFUSE_ENABLED=true` — leave unset.
- OTEL metrics export: off unless `HEADROOM_OTEL_METRICS_ENDPOINT` set — leave unset.
- Subscription/Copilot polling: off unless those auth tokens present.

**5. Final assurance (optional).** Run the proxy once under a network monitor (Wireshark, or deny-by-default egress firewall); confirm the only destinations are the two GitHub release hosts (first-run download) and the configured LLM provider API. No `*.supabase.co`, no `headroomlabs.ai`.

### 7. Cross-tool entry — `AGENTS.md`
Author a root AGENTS.md so Cursor/Windsurf/Cline/Copilot pick it up:
- `@`-import caveman's skill rules from vendor (mirror `vendor/caveman/AGENTS.md`, repathed): `@./vendor/caveman/skills/caveman/SKILL.md`, etc.
- Add a headroom section documenting proxy/wrap/MCP activation for non-hook tools.
- This is the "prefer AGENTS.md / cross-tool" requirement.

### 8. Umbrella command — `commands/token-optimizer.md`
One authored entry that turns on both layers: activate caveman mode and ensure headroom is running/installed. Keep it thin and token-lean (dogfood the product). This is the single authored skill-like surface; the `skill-creator` review (step 10) focuses here.

### 9. Sync script — `scripts/sync-upstreams.*`
The update path you asked for:
```
git subtree pull --prefix vendor/caveman  https://github.com/juliusbrussee/caveman main --squash
git subtree pull --prefix vendor/headroom https://github.com/chopratejas/headroom main --squash
pwsh ./scripts/assemble-skills.ps1   # refresh ./skills from vendor
```
Provide both `.ps1` (primary, Windows) and `.sh` (portability). Document that conflicts only ever surface in `vendor/**`, never in your authored root files.

### 10. skill-creator best-practices review
Invoke the `anthropic-skills:skill-creator` skill to review `commands/token-optimizer.md` and the bundled `./skills/` for: description triggers/specificity, SKILL.md conciseness, progressive disclosure, frontmatter correctness, and token-leanness. Apply fixes **only** to authored files (the umbrella command + root files); for vendored skills, capture recommendations in CLAUDE.md as upstream suggestions rather than editing the mirror (edits would be wiped by sync).

### 11. Marketplace + docs
- `.claude-plugin/marketplace.json`: single plugin `token-optimizer`, `source: "./"`.
- `README.md`: what it is (two complementary layers), install, the sync one-liner, headroom runtime note.
- `CLAUDE.md`: ownership rule, sync workflow, where to customize.

---

## Critical files
- Author: `.claude-plugin/plugin.json`, `.claude-plugin/marketplace.json`, `.mcp.json`, `hooks/hooks.json`, `AGENTS.md`, `CLAUDE.md`, `README.md`, `commands/token-optimizer.md`, `scripts/sync-upstreams.*`, `scripts/assemble-skills.*`, `.gitignore`.
- Reference (read-only, via subtree): `vendor/caveman/.claude-plugin/plugin.json` (hook wiring source), `vendor/caveman/src/hooks/*`, `vendor/caveman/src/mcp-servers/caveman-shrink/index.js`, `vendor/caveman/AGENTS.md`, `vendor/headroom/plugins/headroom-agent-hooks/hooks/hooks.json`, headroom MCP/CLI entry.

## Verification
- **Structure:** `git subtree` adds succeed; `vendor/caveman` and `vendor/headroom` populated; `./skills/` populated after assemble script.
- **Claude Code:** add the local repo as a marketplace, install `token-optimizer`. Confirm: `/caveman` switches modes; `/caveman-stats` reports; SessionStart + UserPromptSubmit + PreToolUse hooks fire (check statusline / logs); MCP servers connect (`caveman-shrink` immediately; `headroom` after runtime install). No name-conflict errors at load (schema errors on conflicts, so a clean load proves no clash).
- **Cross-tool:** open the repo in Cursor; confirm root `AGENTS.md` is picked up and caveman rules apply.
- **Headroom:** run the runtime install step, then `headroom perf` and a `headroom_compress` MCP call to confirm the heavy half works.
- **Headroom hardening:** `HEADROOM_TELEMETRY=off` set; proxy startup shows no telemetry notice (`is_telemetry_enabled()` false); `headroom tools doctor` shows `difft`/`scc` downloaded with `sha_pinned` true after the sync-script pin step; optional network-monitor pass shows no `*.supabase.co` / `headroomlabs.ai` egress.
- **Update path:** run `scripts/sync-upstreams.ps1`; confirm both subtrees pull and `./skills/` refreshes with no impact to authored root files.
- **Quality gate:** `skill-creator` review passes on the authored umbrella command/skill.
