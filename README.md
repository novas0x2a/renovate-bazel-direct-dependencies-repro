# Renovate leaves a Bazel direct dependency below the selected version

This repository has two direct dependencies. Updating only `rules_cc` from
`0.2.17` to `0.2.26` breaks lockfile generation with
`--check_direct_dependencies=error`.

[Source for rules_cc 0.2.26](https://bcr.bazel.build/modules/rules_cc/0.2.26/MODULE.bazel)
requires `apple_support` 2.9.1, which
[requires bazel_skylib 1.9.0](https://bcr.bazel.build/modules/apple_support/2.9.1/MODULE.bazel).
The root still declares `bazel_skylib` 1.8.2.

## Reproduce with Renovate

Run self-hosted Renovate against a fork with Bazelisk on `PATH` as
`bazel`. Set `RENOVATE_TOKEN` for GitHub and replace `OWNER/REPO` with
the fork name. Only enable Bazel execution for a repository you trust.

```sh
LOG_LEVEL=debug \
RENOVATE_CONFIG='{"allowedUnsafeExecutions":["bazelModDeps"],"binarySource":"global"}' \
renovate --platform=github --dry-run=full OWNER/REPO
```

Inspect the `rules_cc` update. The package rule fixes the target at
`0.2.26` so later releases do not change this example. Renovate's local
platform stops at lookup and skips lockfile generation.

## Current behavior

[Renovate at 95b705dde4](https://github.com/renovatebot/renovate/commit/95b705dde49d62f7c84e3b282dfc71b2cdbf7c80)
changes only `rules_cc`. The log shows `Direct dependency check failed.`
and `Failed to update MODULE.bazel.lock`. On a normal run the branch
contains just the one-line edit and the PR reports an artifact error.

## Expected behavior

If the update rules permit it, raise `bazel_skylib` to `1.9.0` on the
same branch, regenerate `MODULE.bazel.lock` and report the additional
change on the PR. A separate update to a newer `bazel_skylib` release
can still be proposed independently.

## Verify with Bazel alone

Use Bazelisk with the checked-in `.bazelversion` (Bazel 9.3.3).
Start from a clean checkout.

1. Run `bazel mod deps --lockfile_mode=error`. The base passes.
2. Change only `rules_cc` to `0.2.26` in `MODULE.bazel`. Run
   `bazel mod deps --lockfile_mode=update`. Bazel exits 37 because
   the graph selects `bazel_skylib` 1.9.0.
3. Change `bazel_skylib` to `1.9.0` in the same file. Run
   `bazel mod deps --lockfile_mode=update` again, then
   `bazel mod deps --lockfile_mode=error`. Both commands pass.
