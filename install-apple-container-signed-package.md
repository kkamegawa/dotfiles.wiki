# Install Apple Container from Apple's Signed Package

[日本語](install-apple-container-signed-package_ja)

## Summary

Replace the macOS mise-managed Docker and Docker Desktop casks with a one-time installation of Apple Container from Apple's signed package. Routine chezmoi runs will not update Apple Container.

## Tracking

| Type | Issue |
| --- | --- |
| Parent | [Issue #105](https://github.com/kkamegawa/dotfiles/issues/105) |

## Background

The macOS mise configuration currently declares Docker and Docker Desktop as Homebrew casks. This change replaces those two entries with Apple Container's signed installer package. The user will remove the existing Docker installations separately.

## Design

- Remove only `brew-cask:docker` and `brew-cask:docker-desktop` from the mise configuration. Keep `pypi:docker-squash` and the Windows Docker Desktop configuration.
- Add `home/run_once_after_35-install-apple-container.sh`. It installs only on Apple silicon running macOS 26 or later.
- If the `com.apple.container-installer` package receipt exists, leave the installation unchanged. If a `container` executable exists without that receipt, skip installation to avoid overwriting another installation.
- Select the versioned signed package from Apple's latest GitHub release. Require its SHA-256 digest and a valid installer signature before installation. Fail if either check fails; do not use an unsigned package.
- The hook may request administrator privileges to install the package. It does not uninstall Docker or Docker Desktop, start Apple Container, or update it during later chezmoi runs.
- For a manual update, stop Apple Container services with `container system stop`, then run `/usr/local/bin/update-container.sh`.

## Implementation phases

1. Remove the two macOS Docker cask declarations and add the one-time Apple Container installer hook.
2. Update `docs/homebrew_en.md` and `docs/homebrew_ja.md` with the package ownership and manual update procedure.
3. Review the changes and verify shell syntax and chezmoi rendering.

## Verification

- Run `sh -n` on the new hook.
- Verify the chezmoi templates render for macOS and another supported operating system.
- Review the final diff and run `git diff --check`.
- Do not uninstall Docker or Docker Desktop, install or update Apple Container, or run package upgrades during verification.
