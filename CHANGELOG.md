# Changelog

## v0.7.7

- Added **Check for Updates** to the desktop app (header) and the browser
  extension (popup) — manual click only, checks
  `jaspweowaale/group-link-investigator-release`'s latest GitHub release
  against the running version. No automatic/background check.
- Extension version was out of sync with the desktop app (`0.4.1` vs
  `0.7.6`) — both now versioned together going forward.
- Removed remaining "Public Beta" / prerelease wording from the README,
  website copy, and the binary-publishing script (release is no longer
  flagged `--prerelease` on GitHub).

## v0.7.6

First public beta binary release. Desktop app (Go + WebView2) and browser
companion extension (Manifest V3) for mapping relationships between public
Facebook groups and their administrators/moderators from user-collected
data. Published as a prerelease.
