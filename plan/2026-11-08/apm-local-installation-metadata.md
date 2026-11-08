# Accept APM Local Installation Metadata in Staged Outputs

[日本語](https://github.com/kkamegawa/dotfiles/wiki/apm-local-installation-metadata_ja)

## Summary

Update the staged APM output validator to accept APM's local installation identity in the candidate root while ensuring it is validated and excluded from user-profile publication. This keeps successful APM installs from failing before profile publication when newer APM versions create `.apm-local/`.

## Tracking

| Type | Issue |
|---|---|
| Parent | [Issue #107](https://github.com/kkamegawa/dotfiles/issues/107) |
| Sub-issue | [Issue #109](https://github.com/kkamegawa/dotfiles/issues/109) |

## Background

APM successfully installs dependencies into the isolated candidate, then the publisher rejects the root-level `.apm-local` directory as an unsupported output. APM uses `.apm-local/installation` as local installation identity. The separate warning about parsing `pr-malicious-scan.agent.md` does not cause this publisher failure.

## Design

Allow `.apm-local` in the candidate-root allowlist, but do not publish its contents. Require a real directory without symlinks and permit only `.gitignore` and `installation` as direct regular files. Reject unknown entries or nested output so future APM metadata is not silently accepted. Keep the existing staging, profile ownership, and rollback behavior unchanged.

APM documents `--root` as redirecting install writes while resolving the manifest from the current working directory: [APM install reference](https://microsoft.github.io/apm/reference/cli/install/). Its deployment ledger identifies `.apm-local/installation` as the local install identity: [deployment ledger source](https://github.com/microsoft/apm/blob/2920043258932f0f67e6f01df7b9047eb42f358c/src/apm_cli/core/deployment_ledger.py).

## Implementation phases

1. Extend staged-output validation to recognize only the expected APM local identity files and leave them out of publication.
2. Update the English and Japanese architecture summaries, then inspect the changed files and syntax.

## Verification

Confirm the validator still rejects symlinks and unexpected `.apm-local` contents, and confirm identity files are not mapped to user-profile destinations. No runtime tests are claimed by this plan; run them only when separately requested.
