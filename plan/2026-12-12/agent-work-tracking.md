# Work tracking for three agents

[日本語](https://github.com/kkamegawa/dotfiles/wiki/agent-work-tracking_ja)

[#163](https://github.com/kkamegawa/dotfiles/issues/163)

## Purpose and design

Keep reviews focused by separating design decisions, implementation with tests, and user documentation in dependency order. Use GitHub stacks or target each Azure Repos parent source branch. Verify every PR association and keep incomplete parents open.

Separate tasks, automated checks and manual checks in the tracking record. Verify and commit each task, mark evidenced items and comment with the commit ID and test results. Reference an existing commit for verification alone. Reconcile records after history changes. Maintain task.md only by explicit request.

Keep standing instructions short and route each phase to its own skill. Load `github-work-tracking` or `azure-devops-work-tracking` for implementation, resumption and evidence updates. Load planning, Wiki and PR guidance only for those operations. Check shared text length, client-specific instructions and skill references.

## Delivery order and verification

Update the managed Codex, Claude and Copilot instructions in one configuration change. Compare shared sections and inspect preservation of client-specific instructions.

[PR #164](https://github.com/kkamegawa/dotfiles/pull/164)
