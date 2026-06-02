# homebrew-boundline-adapter-speckit

Official Homebrew tap repository for Boundline Adapter Speckit.

## Install

```bash
brew tap apply-the/boundline-adapter-speckit
brew install boundline-adapter-speckit
boundline-adapter-speckit --version
```

The `boundline-adapter-speckit` formula builds the latest tagged adapter
release directly from the source repository using the toolchain pinned by that
repo.

## Local Tap Development

```bash
brew tap apply-the/boundline-adapter-speckit <path-to-homebrew-boundline-adapter-speckit>
brew reinstall apply-the/boundline-adapter-speckit/boundline-adapter-speckit
```

## Maintainer Notes

This tap is updated by `apply-the/boundline-adapter-speckit` via
`.github/workflows/sync-homebrew-tap.yml`.

Operational notes:

- the source-repo workflow regenerates `distribution/homebrew/Formula/boundline-adapter-speckit.rb` from `Cargo.toml` and `distribution/channel-metadata.toml`
- the source-repo workflow uses `HOMEBREW_TAP_GITHUB_TOKEN` with `contents: write` to commit directly to `main` when the formula changes
- if branch protection is enabled here, allow that token to push to `main` or replace it with a bot-account token secret

## Release Checklist

1. In `apply-the/boundline-adapter-speckit`, push the release tag after the tagged source repo is ready for Homebrew consumers.
2. Wait for or manually run `.github/workflows/sync-homebrew-tap.yml` in the source repo.
3. Verify the updated tap with `brew reinstall apply-the/boundline-adapter-speckit/boundline-adapter-speckit` and `boundline-adapter-speckit --version`.

## Contents

- `Formula/boundline-adapter-speckit.rb`: builds the `boundline-adapter-speckit` CLI from the tagged source repo.