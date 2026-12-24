# Development

This fork of [VibeWise](https://github.com/nykooi1/vibe-wise) uses Claude Code skills, one
read-only Python hook, and a small Python helper for confirmed learning resets.
There are no packages to install. Python 3.8+ is sufficient for the hook and tests.

## Local checks

```sh
claude plugin validate .claude-plugin/plugin.json
claude plugin validate .claude-plugin/marketplace.json
claude plugin validate skills
python3 -B -m unittest discover -s tests -v
git diff --check
```

The tests execute the registered hook command with real JSON stdin in temporary
projects. They cover activation, restoration, partial onboarding, paused mode,
subdirectories, repository/worktree boundaries, missing/invalid files, symlinks,
constant-size restoration instructions as notes grow, and read-only behavior.
They do not prove that Claude follows the instructions or teaches well.
Rename coverage verifies that `.sensible-vibes/` notes restore without migration,
`.vibe-wise/` takes precedence at the same location, and legacy lookup preserves
repository boundaries, nearest-state selection, and symlink rejection.
Reset tests cover read-only preview, confirmed backup/reset, stale confirmation,
legacy and partial notes, nested projects, repeated backups, rejected symlinks,
backup/write failures, and restoring incomplete onboarding after reset.

## Design rules

- **One skill file.** `skills/learn/SKILL.md` holds every rule. Separate guides need extra
  reads, and Claude Code can stop each one for permission because they sit outside the
  user's project. When such a read is denied, the skill runs without its rules. The restore
  hook still needs this one read after a restart; running Learn loads the rules without it.
- **The hook never prints note contents.** It only points to files, because notes in a cloned
  repository are untrusted text.
- **The notes format stays compatible** with the original: same folder, same three files,
  same two status lines, same `## Pending decision` heading.
- Upstream fixes to `hooks/` and `skills/reset/` should merge cleanly. Upstream changes to
  the Learn guides need a manual decision.

## Conversation checks

Automated tests don't show whether the AI teaches well. After changing the Learn skill, load
it with `claude --plugin-dir /absolute/path/to/this/repo` in a temporary project, and check:

1. **Setup:** two pickers at most, one at a time, then a first real decision.
2. **Every reply:** one question, last, and about one screen.
3. **A wrong answer:** the AI names the case that breaks it, without praise.
4. **A Pick:** it is tested against a case, and is not recorded as understanding by itself.
5. **Approval:** no application code before **Build it** or `just build`. `you pick` is not approval.
6. **"I'm lost":** a short explanation, then a smaller question.
7. **Restart with a pending decision:** Welcome back card, then the full question again.
8. **The report:** states which checks ran, and any that failed or were skipped.

The [notes app demo](demos/notion-dupe.md) covers most of these in one session.
