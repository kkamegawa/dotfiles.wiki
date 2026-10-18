# Plan: Separate shared and local ownership for Codex and Claude configs

- Issue: [#68](https://github.com/kkamegawa/dotfiles/issues/68)
- Pull request: [#74](https://github.com/kkamegawa/dotfiles/pull/74)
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
- Arrays: replaced by the managed value, except at declared union paths (Claude `permissions.*`, sandbox lists, `hooks.<event>`), where managed items are always present and local extras are kept.
- Claude hook entries that run the repository hook scripts are repository-owned: they are removed and re-added from the fragment. Other hook entries are kept.
- Idempotent: a second apply changes nothing. An invalid existing file makes the apply fail without overwriting it.
- The file mode is kept (`private_` gives `600` for Codex). The result is re-serialized, so comments are dropped, tables re-indented, and keys sorted on the first apply.

## Mechanism

Each file is produced by a chezmoi `modify_` template (the `chezmoi:modify-template` marker, no `.tmpl` suffix). chezmoi passes the current file as `.chezmoi.stdin`; the template parses it with `fromToml` / `fromJson`, merges the managed fragments, and prints the result. No interpreter, uv, or Python is needed at runtime, so the same source works on Windows, macOS, Linux/WSL, and Dev Containers.

Spike result (#69): a plain file triggers the `has changed since chezmoi last wrote it` prompt after an app edit, but a `modify_` file does not. This replaced the earlier idea of `run_after` scripts calling a uv/tomlkit helper. The cost accepted with the template form is that comments are dropped and keys are re-sorted.

## Implementation

1. Spike: verify `modify_` state-check behavior in a scratch home (#69, done).
2. Design docs: add `docs/ai-tool-config.md` and `docs/ai-tool-config_ja.md`; update the AI tool table in `docs/architecture.md` and the README (#70).
3. Shared logic and tests: `home/.chezmoitemplates/merge/deep` (deep merge with union paths), `scripts/tests/test_config_merge.py`, and a `config-merge-tests` job in `lint.yml` on ubuntu and windows (#71).
4. Codex: fragments `codex/{paths,common.toml,darwin.toml,linux.toml,windows.toml}` and `dot_codex/modify_private_config.toml`; `node_repl`, `marketplaces.*`, `plugins.*`, and `projects.*` stay local; remove `dot_codex/config.toml.tmpl` (#72).
5. Claude: fragments `claude/{paths,common.json,unix.json,windows.json}` and `dot_claude/modify_settings.json`; `enabledPlugins` and foreign hooks stay local; remove the duplicate `attribution` key; remove `dot_claude/settings.json.tmpl` (#73).

## Verification

- Tests (13 cases): fresh file, app-owned keys preserved, managed values win (including `false`), integers stay integers, array union and hook ownership, idempotence, invalid input fails without changing the file, OS overlay.
- CI: the tests run on ubuntu and windows.
- Scratch copies of the real files: every key of the previously rendered templates keeps its value and no existing key is lost.
- Manual `chezmoi apply` on macOS and Windows by the maintainer: no prompt, managed keys applied, app-owned keys unchanged.
