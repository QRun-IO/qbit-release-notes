# qbit-release-notes

Level: Installed by others

## Before editing

Read [CONTRIBUTING.md](CONTRIBUTING.md), [CODE_STYLE.md](CODE_STYLE.md) for setup and conventions on this branch.
Apply the existing project instructions in [AGENT-NOTES.md](AGENT-NOTES.md) and [CLAUDE-NOTES.md](CLAUDE-NOTES.md).
Edit the notes when project rules change. Keep `CLAUDE.md` as the single `@AGENTS.md` import.
For vulnerability reports, follow [SECURITY.md](SECURITY.md).

## Where to work

Key files and directories include `checkstyle/`, `docs/`.
Check downstream compatibility before changing a public interface or a managed dependency.

## Checks

Check the edited files against their consumers and verify any changed paths and links.
Run `git diff --check` and report failed or skipped checks, including any missing prerequisites.

## Differences

Check branch-specific tooling and publishing rules before copying a procedure from another branch.
