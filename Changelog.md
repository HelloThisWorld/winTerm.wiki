# Changelog

The canonical source is the repository
[`CHANGELOG.md`](https://github.com/HelloThisWorld/winTerm/blob/main/CHANGELOG.md).
This page mirrors every canonical version and records the publication status
visible on GitHub as of 2026-08-02. Engineering checkpoints do not replace the
latest public release.

## 1.2.2 — 2026-08-02

**Status:** Command Timeline Phase 2 engineering checkpoint; not a public
GitHub Release. Latest remains v1.2.0.

- Added the pane-owned Command Timeline overlay without changing terminal
  dimensions, PTY size, padding, or swap-chain size.
- Added deterministic pane-local navigation, visible-row-only projection,
  high-precision wheel accumulation, stable selection, and incremental Phase 1
  index consumption.
- Added keyboard, pointer, accessibility, High Contrast, Reduced Motion,
  cleanup, warm-access, privacy, and pane-isolation coverage.
- Changed defaults to `Ctrl+Tab` for Command Timeline, `Ctrl+T` for next tab,
  `Ctrl+Shift+T` for previous tab, and `Ctrl+Alt+T` for new tab; explicit user
  bindings retain precedence.
- Replaced the stale README workflow badge with the live Windows CI validation
  badge.

[Canonical entry](https://github.com/HelloThisWorld/winTerm/blob/e3033cced4f68ae6e50962b48c91eb432d3d0e17/CHANGELOG.md#122---2026-08-02) ·
[implementation progress](https://github.com/HelloThisWorld/winTerm/blob/e3033cced4f68ae6e50962b48c91eb432d3d0e17/docs/current-progress.md) ·
[PR #28](https://github.com/HelloThisWorld/winTerm/pull/28) ·
[source commit](https://github.com/HelloThisWorld/winTerm/commit/e3033cced4f68ae6e50962b48c91eb432d3d0e17)

## 1.2.1 — 2026-08-02

**Status:** Command Timeline Phase 1 engineering checkpoint; not a public
GitHub Release.

- Added the pane-owned Command Timeline data layer, OSC 133 lifecycle, stable
  native mark identity, bounded command-text cache, warm `markRevision`
  access, and clear/eviction/reflow/close cleanup.
- Added focused deterministic/native tests and label-gated CI classification.

[Canonical entry](https://github.com/HelloThisWorld/winTerm/blob/main/CHANGELOG.md#121---2026-08-02) ·
[Phase 1 PR #26](https://github.com/HelloThisWorld/winTerm/pull/26) ·
[merge commit](https://github.com/HelloThisWorld/winTerm/commit/510c326e474eccfbc40f8f6763b4b9227a2aa6b0)

## Version index

| Version | Publication status | Details |
| --- | --- | --- |
| 1.2.2 | Engineering checkpoint; no GitHub Release; Latest remains v1.2.0 | [Canonical entry](https://github.com/HelloThisWorld/winTerm/blob/e3033cced4f68ae6e50962b48c91eb432d3d0e17/CHANGELOG.md#122---2026-08-02) |
| 1.2.1 | Engineering checkpoint; no GitHub Release | [Canonical entry](https://github.com/HelloThisWorld/winTerm/blob/main/CHANGELOG.md#121---2026-08-02) |
| 1.2.0 | Current public Latest Release | [Release](https://github.com/HelloThisWorld/winTerm/releases/tag/v1.2.0) · [Canonical entry](https://github.com/HelloThisWorld/winTerm/blob/main/CHANGELOG.md#120---2026-08-01) |
| 1.1.3 | Public Release | [Release](https://github.com/HelloThisWorld/winTerm/releases/tag/v1.1.3) · [Canonical entry](https://github.com/HelloThisWorld/winTerm/blob/main/CHANGELOG.md#113---2026-07-26) |
| 1.1.2 | Public Release | [Release](https://github.com/HelloThisWorld/winTerm/releases/tag/v1.1.2) · [Canonical entry](https://github.com/HelloThisWorld/winTerm/blob/main/CHANGELOG.md#112---2026-07-24) |
| 1.1.1 | Public Release | [Release](https://github.com/HelloThisWorld/winTerm/releases/tag/v1.1.1) · [Canonical entry](https://github.com/HelloThisWorld/winTerm/blob/main/CHANGELOG.md#111---2026-07-24) |
| 1.1.0 | Superseded unpublished Release attempt; no current GitHub Release | [Canonical entry](https://github.com/HelloThisWorld/winTerm/blob/main/CHANGELOG.md#110---2026-07-23) |
| 1.0.0 | Public Release | [Detailed notes](https://github.com/HelloThisWorld/winTerm/blob/main/docs/releases/1.0.0.md) · [Release](https://github.com/HelloThisWorld/winTerm/releases/tag/v1.0.0) |
| 0.7.0-beta.5 | Historical unsigned Beta checkpoint; no current GitHub Release | [Detailed notes](https://github.com/HelloThisWorld/winTerm/blob/main/docs/releases/0.7.0-beta.5.md) |
| 0.7.0-beta.4 | Tagged Beta attempt; workflow stopped before Release publication | [Detailed notes](https://github.com/HelloThisWorld/winTerm/blob/main/docs/releases/0.7.0-beta.4.md) |
| 0.7.0-beta.3 | Tagged Beta attempt; workflow stopped before Release publication | [Detailed notes](https://github.com/HelloThisWorld/winTerm/blob/main/docs/releases/0.7.0-beta.3.md) |
| 0.7.0-beta.2 | Tagged Beta attempt; preflight stopped before publication | [Detailed notes](https://github.com/HelloThisWorld/winTerm/blob/main/docs/releases/0.7.0-beta.2.md) |
| 0.7.0-beta.1 | Historical self-signed Beta entry; no current GitHub Release | [Detailed notes](https://github.com/HelloThisWorld/winTerm/blob/main/docs/releases/0.7.0-beta.1.md) |
| 1.0.2 | Historical Stable entry; no current GitHub Release listing | [Canonical entry](https://github.com/HelloThisWorld/winTerm/blob/main/CHANGELOG.md#102---stable) |
| 1.0.1 | Historical Stable entry; no current GitHub Release listing | [Detailed notes](https://github.com/HelloThisWorld/winTerm/blob/main/docs/releases/1.0.1.md) |
| 0.6.0-beta.1 | Unpublished baseline | [Canonical entry](https://github.com/HelloThisWorld/winTerm/blob/main/CHANGELOG.md#060-beta1---unpublished-baseline) |

The Setup EXE for public releases is not Authenticode-signed unless explicitly
stated otherwise. Windows may show Unknown Publisher or SmartScreen; download
from the official Release and verify `SHA256SUMS.txt`.
