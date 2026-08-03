# winTerm Wiki

winTerm is an independent Windows terminal project based on the Microsoft
Terminal codebase. It is not a Microsoft product and is not endorsed by
Microsoft.

## Project records

- [Changelog](Changelog) — release and engineering-checkpoint history.
- [Development Changes](Development-Changes) — source commits, pull requests,
  and the documentation synchronized with them.
- [Repository README](https://github.com/HelloThisWorld/winTerm#readme) — build,
  install, usage, and public download information.

## Current status

- **Latest public release:** [v1.2.0](https://github.com/HelloThisWorld/winTerm/releases/tag/v1.2.0).
- **Current engineering checkpoint:** `v1.2.3`, Command Timeline Phase 3.
- `v1.2.1` through `v1.2.3` are engineering checkpoints, not public GitHub
  Releases. The stable `/releases/latest` download remains v1.2.0.

Command Timeline Phase 3 adds entry actions on top of the Phase 2 overlay:
loading a command onto the input line without executing it, copying a command
or its output, and jumping to a command's output. A load never appends a
carriage return, never reads the Windows clipboard, and never leaves the pane
it came from. Search, filtering, and public `commandTimeline` settings remain
Phase 4 boundaries.

## Feature guides

- [Command Timeline](https://github.com/HelloThisWorld/winTerm/blob/08afcea737e21ca2d8b7f83704efe94601215c3f/docs/user/command-timeline.md)
  — per-pane command list, keyboard reference, and privacy limits.
