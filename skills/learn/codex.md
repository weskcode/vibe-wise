# Learn in Codex

Follow SKILL.md with these changes:

- Commands use `$`: `$vibe-wise-adhd:learn` and `$vibe-wise-adhd:reset`.
- `$ARGUMENTS` and `${CLAUDE_PLUGIN_ROOT}` are not expanded. Take the task from the
  learner's message.
- Use your own file tool where the guide says Read. Still find the notes with `ls -la`, so
  that symlinks show.
- AskUserQuestion doesn't exist. Use a native question tool such as `request_user_input`
  if there is one; otherwise use a numbered list, end your turn, and wait.
- Codex has no restore hook. Learning resumes when the learner runs Learn. After a
  compaction, search progress.md for `## Pending decision` before you act.
- Ask each question once, at the end of the reply.
