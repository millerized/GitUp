# Reftable Native Integration Status

This repository is currently configured to use a native reftable-enabled `libgit2` backend (option 2.b), not the earlier compatibility shim.

## Current State

- GitUp feature branch: `reftable-native-libgit2`
- GitUp submodule path: `GitUpKit/Third-Party/libgit2`
- Submodule URL in `.gitmodules`: `https://github.com/millerized/libgit2.git`
- Submodule branch pushed to fork: `gitup_reftable_native`
- libgit2 fork URL: `https://github.com/millerized/libgit2`

## What Was Integrated

- Upstream libgit2 reftable backend work (from PR #7117 lineage) was brought into the vendored libgit2 and combined with GitUp's `gitup_*` custom patches.
- SwiftPM wiring in `GitUpKit/Third-Party/Package.swift` was updated so `deps/reftable` is compiled and visible in include paths.
- Feature defines in `Package.swift` were adjusted for newer libgit2 naming:
  - `GIT_HTTPS_SECURETRANSPORT`
  - `GIT_SHA1_BUILTIN`
- Reftable behavior tests were added/updated in `GitUpKit/Core/GCRepository-Tests.m` and now assert native writable open behavior (not forced read-only).

## Explicitly Not In This State

- No temporary repo-copy fallback is required for normal operation.
- No forced read-only mode for reftable repos.
- No automatic conversion of repository ref storage format.

## Validation Run

- `xcodebuild build -scheme "Application" -configuration "Release" ...` succeeded.
- Focused tests succeeded:
  - `Tests/GCTests/testOpenReftableRepository`
  - `Tests/GCTests/testOpenReftableLiveRepository`

## Notes For Next Agent

- Keep the submodule commit reachable in `millerized/libgit2` (or update `.gitmodules` if migrating again).
- If preparing an upstream PR to `git-up/GitUp`, decide whether to:
  - submit a paired libgit2 PR first, or
  - vendor the submodule from a stable branch/tag in the maintained fork.
