# Update macOS Homebrew Casks During chezmoi Updates

[日本語](https://github.com/kkamegawa/dotfiles/wiki/update-homebrew-casks-on-chezmoi-update_ja)

## Summary

This plan updates casks through their current owners during each macOS chezmoi update. mise-owned casks are refreshed through mise, and Homebrew-owned casks are refreshed through Homebrew. Existing ownership stays unchanged.

## Tracking

| Type | Issue |
|---|---|
| Parent | [Issue #6](https://github.com/kkamegawa/dotfiles/issues/6) |

## Background

The macOS update hook already upgrades global mise tools and configured Homebrew formulae, but it does not run a cask upgrade. The supplied `mise bootstrap packages status --json` output marks the configured casks as installed. The cask dry run leaves Homebrew-owned casks unchanged and proposes updating mise-owned Orchard from 2.6.0 to 2.6.1. The formula dry run reports that all configured formulae are already poured.

A package declaration does not transfer an existing cask from Homebrew to mise. mise skips casks that Homebrew owns. See the [mise Homebrew cask documentation](https://mise.jdx.dev/bootstrap/packages/brew-cask.html).

## Design

- Keep existing cask ownership unchanged.
- Run `mise bootstrap packages upgrade --manager brew-cask --yes` to upgrade casks that mise owns.
- When the `brew` command is available, run `brew upgrade --cask` to upgrade Homebrew-owned casks. Do not pass `--greedy`; preserve Homebrew's normal treatment of self-updating and `:latest` casks. See the [Homebrew upgrade manual](https://docs.brew.sh/Manpage).
- If Homebrew is unavailable, print a clear skip message and continue with mise-managed updates.
- Leave existing global mise tool and `brew` formula upgrade steps in place.
- Update the English and Japanese Homebrew documentation to explain the two cask update paths.

## Implementation phases

1. Extend the macOS `run_after_20-mise-upgrade.sh` hook with mise-owned cask upgrades and a guarded Homebrew cask upgrade.
2. Update `docs/homebrew_en.md` and `docs/homebrew_ja.md` to describe routine updates and package ownership.
3. Review the hook and documentation changes, preserving the existing cask inventory and ownership.

## Verification

- Use the supplied read-only status and dry-run output as the baseline: Homebrew-owned casks are skipped by mise, Orchard is an update candidate, and configured formulae have no pending updates.
- Review the final hook to confirm it applies package configuration before the cask upgrade steps, preserves the formula and tool upgrades, skips the Homebrew command when unavailable, and does not use `--greedy`.
- Review the English and Japanese documentation for matching behavior and links. Do not run live package upgrades as part of this change.
