# Unify macOS development environments across CLI, IDEs, and agents

[日本語](https://github.com/kkamegawa/dotfiles/wiki/macos-environment-consistency_ja)

Tracking: [parent Issue #83](https://github.com/kkamegawa/dotfiles/issues/83), [configuration #86](https://github.com/kkamegawa/dotfiles/issues/86), [verification and documentation #85](https://github.com/kkamegawa/dotfiles/issues/85), [migration implementation #84](https://github.com/kkamegawa/dotfiles/issues/84).

## Background

A consistent development environment should resolve tools and runtimes the same way from a terminal, an IDE launched from Finder or the Dock, and an AI agent's non-login child process. These launch paths do not necessarily inherit the same shell startup files or `PATH`. Project SDK selection, executable lookup, and apphost runtime discovery are also separate decisions.

This plan defines how the dotfiles repository will keep those responsibilities explicit and testable on macOS while leaving Windows and Linux ownership intact. It covers .NET as a concrete SDK/runtime consumer, but this Wiki page is about environment ownership and consistency; it does not document SDK migration procedures.

## Goals

- Give macOS CLI, VS Code, VS Code Insiders, Rider, Codex, Claude Code, and repository-owned automation a consistent view of the managed SDK and runtime environment.
- Keep project-level SDK selection with each project's own configuration.
- Ensure apphosts launched without shell variables can locate the appropriate runtime.
- Preserve application-owned settings, private runtimes, credentials, caches, and unrelated `PATH` entries.
- Keep configuration and checks reproducible through chezmoi templates and isolated automated tests.
- Make user-observed GUI checks distinct from automated or shell-only evidence.

## Environment ownership

| Concern | Owner | Expected behavior |
|---|---|---|
| Tool and SDK versions | mise | Declare supported channels and explicitly retained versions in the managed configuration |
| Project SDK selection | Project configuration | Honor each repository's SDK and roll-forward policy; do not rewrite other repositories |
| Interactive shell environment | chezmoi profile and mise activation | Initialize a stable base before activation and keep `PATH` and runtime variables idempotent |
| GUI apphost discovery | macOS architecture-specific runtime registration | Point the native architecture registration to the stable managed root |
| IDE-specific extension runtimes | IDE extension | Keep private runtimes available; do not confuse extension startup runtimes with project SDK selection |
| Agent child processes | Managed agent configuration | Supply explicit absolute paths and runtime variables when login-shell startup is disabled |
| Repository automation | Shared runner and task definitions | Use an explicit SDK-selection context independent of the caller's working directory |

A shell profile alone cannot configure a GUI app launched independently or a process that does not read the profile. Those entry points need an explicit environment or an operating-system runtime registration appropriate to their role. Runtime discovery does not select the CLI executable, and neither one overrides project SDK policy.

## Design decisions

### Stable managed root and explicit versions

Use one stable managed root for macOS tools that need the same runtime. Keep channel declarations separate from exact versions required by project configurations. Retain exact versions explicitly so routine updates do not silently remove a version still needed by a project. Keep update behavior scoped to the intended tool rather than changing pruning policy for every tool.

### Idempotent shell setup

Establish the managed environment before the profile's early-return guard and before mise activation. Account for macOS login path initialization, repeated zsh profile sourcing, and PowerShell activation. De-duplicate `PATH` entries and keep architecture-specific runtime variables aligned with the managed root.

### IDE and agent launch behavior

Test IDEs from both terminal and Finder/Dock launch paths after fully restarting their processes. Configure project SDK selection using the IDE's supported project/toolset mechanism, not extension-private runtime download paths. For agent child processes that do not start a login shell, pass the environment through the agent's managed settings while preserving application-owned keys and cache paths.

### Repository automation

Give repository-owned file-based programs and maintenance tasks an explicit SDK context. Keep their input/output behavior and exit codes unchanged, and ensure a caller project's SDK pin cannot alter the runner's SDK selection. Installation and upgrades remain outside sandboxed agent execution.

### One updater per operating system

Assign exactly one global-tool update hook to each operating system. The macOS hook must install the managed SDK before maintaining tools. Direct invocation of a platform-inappropriate hook must stop before changing tools. Preserve the union of maintained tool inventories and keep native package ownership explicit when a duplicate tool installation exists.

## Implementation workstreams

1. Update the macOS mise declaration to use the shared native SDK backend and stable root while preserving other package declarations.
2. Make zsh and PowerShell profiles establish the same architecture-correct base environment before activation and remain safe when sourced repeatedly.
3. Align the macOS update hooks and first-setup ordering so SDK installation precedes global-tool maintenance and only one hook performs that maintenance.
4. Provide explicit environments for desktop-launched agents and route repository automation through its dedicated SDK context without widening sandbox permissions.
5. Document the ownership model, user-run host changes, verification boundaries, and recovery contract in repository documentation.
6. Add isolated configuration and migration tests to CI, including platform-specific rendering and updater-order assertions.

## Verification

Automated checks should render the relevant templates for macOS ARM64 and Intel, Windows, and Linux; parse the resulting configuration; and assert platform ownership, retained SDK declarations, stable environment variables, profile idempotence, and updater ordering. Stateful script tests should use isolated directories and fake commands to cover read-only planning, failure handling, resume, and rollback without touching a real SDK installation.

Manual acceptance checks should be recorded separately for:

- terminal shells and PowerShell after repeated profile loading;
- VS Code and Insiders launched from Finder/Dock, including project-system SDK evidence and a representative build/run/test;
- Rider settings and build behavior for each configured solution;
- agent child commands with login-shell startup disabled;
- apphost runtime discovery when shell variables are absent;
- repository hooks and tasks under projects with different SDK pins.

Automated tests do not prove GUI behavior or a user's host configuration. Record the application, launch path, selected project, observed SDK/runtime, and command/result for each manual check. Do not report unrun checks as passed.

## Acceptance criteria

- CLI, IDEs, agents, and repository automation use the intended managed environment without changing project SDK policy.
- GUI runtime discovery works independently of profile inheritance.
- Profiles are idempotent and activation does not introduce conflicting roots or duplicate path entries.
- Only the designated operating-system hook updates the global tools, after SDK installation succeeds.
- Windows/Linux behavior, unrelated package declarations, app-owned settings, user caches, and credential data remain intact.
- CI covers isolated platform rendering and script behavior; manual GUI evidence remains explicitly identified as user-observed.
- Repository documentation distinguishes configured behavior, automated evidence, and user-run host verification.

## Related documentation

- [Repository architecture](https://github.com/kkamegawa/dotfiles/blob/main/docs/architecture.md)
- [AI tool configuration](https://github.com/kkamegawa/dotfiles/blob/main/docs/ai-tool-config.md)
- [Operations guide](https://github.com/kkamegawa/dotfiles/blob/main/docs/operations.md)
