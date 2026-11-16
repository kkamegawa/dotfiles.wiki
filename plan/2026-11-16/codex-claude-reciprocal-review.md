# Configure reciprocal reviews between Codex and Claude Code

[日本語](codex-claude-reciprocal-review_ja)

## Summary

Enable explicit local reviews in both directions, using the official Codex plugin in Claude Code and the Claude CLI through a dedicated MCP tool in Codex. Each reviewer uses the user's existing login.

## Tracking

| Type | Issue |
| --- | --- |
| Parent | [#132](https://github.com/kkamegawa/dotfiles/issues/132) |
| Claude Code settings | [#133](https://github.com/kkamegawa/dotfiles/issues/133) |
| Codex MCP | [#134](https://github.com/kkamegawa/dotfiles/issues/134) |
| Verification and documentation | [#135](https://github.com/kkamegawa/dotfiles/issues/135) |

## Background

A CLI started from another harness may be blocked from its user configuration, credentials, or runtime state. The review entry points let each CLI initialize with its normal account and confine the review operation to its intended inputs.

## Design

- Default the official plugin to enabled when its setting is absent. Preserve a local opt-out. On Unix, add shell sandbox exclusions for the installed companion's `review`, `status`, `result`, and `cancel` commands. Register the installed version’s scripts directory with Claude Code’s working-directory permission check. Deny edits to that directory and deny writes from the Unix shell sandbox. Replace older managed paths and exceptions on each apply. Native Windows uses the official Git Bash command path without those exclusions.
- The companion and broker initialize as host processes. Codex runs the review with read-only shell permissions and no escalation requests. Use the plugin lifecycle's state directory for foreground and background calls.
- The local Codex CLI and desktop app share one stdio MCP registration. Resolve the Node and Claude executables at apply time. The tool accepts a diff and optional context, up to 128 KiB in total, and starts Claude from an empty temporary directory with normal authentication, safe mode, disabled tools, no session persistence, Sonnet at medium effort, and a single turn.
- Use the Claude invocation marker to reject re-entry from the Codex plugin. Parse Claude's result envelope and report failures separately. Allow 240 seconds for Claude and 270 seconds for the MCP call.

## Implementation phases

1. Add the Claude Code settings merge and plugin exception management.
2. Implement the stdio tool and managed Codex configuration.
3. Verify the two local review workflows and update the configuration guides.

## Verification

Test merges on macOS, Linux, and Windows. Verify stale exception removal, preservation of unrelated settings, and the local opt-out. Check foreground and background Codex reviews, state retrieval, cancellation, and cleanup. Exercise the Claude MCP from both Codex surfaces with a known defect and a near-limit input. Verify error reporting, cancellation, sandbox boundaries, and recursion prevention.
