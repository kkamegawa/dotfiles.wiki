# Plan: Separate shared and local ownership for Codex and Claude configs

- Issue: [#68](https://github.com/kkamegawa/dotfiles/issues/68)
- Japanese version: [Plan-codex-claude-config-ownership_ja](Plan-codex-claude-config-ownership_ja)

## Context

`home/dot_codex/config.toml.tmpl` and `home/dot_claude/settings.json.tmpl` make chezmoi own the whole file. Apps rewrite parts of these files (Codex app version values, plugins, project trust; Claude hooks injected by tools, enabled plugins). chezmoi then detects that the file changed since it last wrote it and asks whether to overwrite. Without a TTY this fails (`could not open a new TTY`), and answering yes would discard the app-written keys.

## Ownership model

| Layer | Content | Owner |
| --- | --- | --- |
| common | OS-independent shared settings (sub-agents, model, approval policy, allowed domains) | repository |
| os overlay | Windows / macOS / Linux specifics (paths, sandbox, notify, permission lists) | repository (rendered from templates) |
| local | App-updated values, plugins, project trust, injected hooks | local machine (never merged) |

The repository keeps only a fragment of managed keys. On every `chezmoi apply`, the fragment is merged into the real file and every other key is left untouched.

## Merge rules

- Scalars and tables: managed keys overwrite the local value.
- Arrays: union. Managed items are always present; local extras are kept. Selected paths can be declared as replace.
- Comments, key order, and unmanaged keys are preserved.
- Idempotent: nothing is written when the result is unchanged. Invalid existing files abort the run without being overwritten.
- Existing file mode is kept; new files on Unix are created with `600`. Writes are atomic and UTF-8 without BOM.

## Mechanism

`run_after` scripts (`.sh` and `.ps1`, like `run_after_20-mise-upgrade.*`) call `scripts/merge_config.py` through `uv run --script` with a pinned `tomlkit`. Because the real file is not a chezmoi-tracked target, the overwrite prompt cannot occur.

A chezmoi-native `modify_` template was considered. It needs no extra dependency, but it re-serializes the file (comments lost) and is expected to hit the same last-written state check. A spike confirms this before the mechanism is fixed.

## Implementation

1. Spike: verify `modify_` state-check behavior in a scratch home (sub-issue #69).
2. Design docs: add `docs/ai-tool-config.md` and `docs/ai-tool-config_ja.md`; update the AI tool table in `docs/architecture.md` (#70).
3. Helper: `scripts/merge_config.py`, pytest cases, and an ubuntu/windows job in `lint.yml` (#71).
4. Codex: managed fragments under `home/.chezmoitemplates`, rendered managed file, `run_after` scripts; exclude `node_repl`, `marketplaces.*`, `plugins.*`, and `BROWSER_USE_*`; remove `dot_codex/config.toml.tmpl` (#72).
5. Claude: managed `permissions`, `sandbox`, `statusLine`, `env` and similar; keep `hooks` and `enabledPlugins` local; move Windows/Unix branches into overlays; remove the duplicate `attribution` key; remove `dot_claude/settings.json.tmpl` (#73).

## Verification

- Unit tests for the helper: empty file, app-added keys preserved, array union, invalid input, idempotence, CRLF, Windows paths.
- CI: tests on ubuntu and windows.
- Dry run on a temporary HOME copied from the real files, checking `--check` output and a real merge.
- Manual `chezmoi apply` on macOS and Windows by the maintainer: no prompt, managed keys applied, app-owned keys unchanged.
