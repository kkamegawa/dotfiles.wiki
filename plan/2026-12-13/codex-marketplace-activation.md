# Recover from Windows marketplace activation failures

[日本語](https://github.com/kkamegawa/dotfiles/wiki/codex-marketplace-activation_ja) · [Issue #165](https://github.com/kkamegawa/dotfiles/issues/165)

The Windows sync hook recognizes a locked directory when Codex moves the previous marketplace aside. Codex can also report access denied while activating the upgraded marketplace.

Recognize both diagnostics in the existing retry loop. After repeated activation failures, use the existing snapshot recovery path with its ownership and pin checks. Verify the Japanese diagnostic from the report and an unrelated failure using an isolated regression test.
