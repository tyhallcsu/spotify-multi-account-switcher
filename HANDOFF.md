# Handoff

Newest section first. Each section records the repo state on that date and what
is left to do.

## 2026-12-05: first handoff

### State
- `main` is at `6c8e8ce` (2026-10-29, #3 added the remaining `GUI Version`
  sources from the local checkout).
- `spotify-switcher.sh` and `install.sh` are the CLI tool: one profile folder
  per Spotify account, switched without storing passwords. `GUI Version/` is a
  SwiftUI menu-bar app (sources under `GUI Version/Sources/`, build notes in
  `GUI Version/BUILD_SETTINGS.txt`). It was preserved from a local branch and
  has not been built since.
- No open PRs or issues.

### Next steps
1. Build the `GUI Version` app once to confirm the preserved sources compile,
   then document the build in the README.
2. The private `Spotify-Multi-Account-Switcher-GUI` repo also exists. Decide
   which repo owns the GUI and point the other one at it.
