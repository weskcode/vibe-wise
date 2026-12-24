<img src=".claude-plugin/icon.svg" alt="VibeWise brain with code brackets" width="96" height="96">

# VibeWise ADHD

**Understand what you build, one small piece at a time.**

A plugin for Claude Code and Codex. You make the decisions that matter, the AI writes the
code, and you get something you can run at the end of every piece.

This is an ADHD-friendly fork of [VibeWise](https://github.com/nykooi1/vibe-wise) by Noah Kim.

## Start

You need [Claude Code](https://code.claude.com/docs/en/setup) and
[Python 3](https://www.python.org/downloads/). Run these one at a time in Claude Code:

```text
/plugin marketplace add weskcode/vibe-wise
```

```text
/plugin install vibe-wise-adhd@vibe-wise-adhd
```

Restart Claude Code in your project. Then say what you want to build:

```text
/vibe-wise-adhd:learn a tool that tracks books I lend to friends
```

It asks two setup questions, then starts.

**Already use the original VibeWise?** Turn it off in `/plugin` first. Both use the same
`.vibe-wise/` notes, so if both are on, they give the AI competing instructions. Your
existing notes carry over.

<details>
<summary>Codex</summary>

```sh
codex plugin marketplace add weskcode/vibe-wise
```

```sh
codex plugin add vibe-wise-adhd@vibe-wise-adhd
```

Run `$vibe-wise-adhd:learn` at the start of each session. Codex has no restore hook, so it
doesn't resume by itself.

</details>

**After a restart,** Claude Code may ask to read the plugin's `SKILL.md`. Say yes, because that
file holds the learning rules. If the read is blocked, run `/vibe-wise-adhd:learn` to load them.

## How it works

Work happens in **slices**. A slice is the smallest piece you can run.

| Step | You | The AI |
| --- | --- | --- |
| **Decide** | Answer one question at a time, one to three per slice. | Tests your answer against a real case. |
| **Build** | Say **Build it**, or change something. | Writes the code and runs the checks. |
| **Try** | Run one command. | Explains the key code and suggests the next slice. |

A question looks like this:

```text
✦ Slice 2 · Folders · ●○○ Decide

"Trip ideas" is in two folders: Travel and Summer. You delete Travel.

What should happen to the note?

1. Delete it everywhere. Simple, but it disappears from Summer too.
2. Keep it in Summer. It survives, but notes and folders must be stored separately.
```

## Say these any time

| Word | What happens |
| --- | --- |
| `hint` | One nudge, no answer. |
| `options` | Turns an open question into choices. |
| `explain` | Teaches the idea with a small example. |
| `you pick` | The AI decides and tells you why. |
| `just build` | No more questions for this slice. |
| `park` | Saves a side idea and brings you back. |
| `where am I` | Shows what is done, what is happening now, and what is next. |
| `smaller` | Cuts the step in half. |
| `low energy` | Choices only, tiny steps. |
| `deeper` | More detail on this topic. |
| `pause` | Turns learning mode off until you run `learn` again. |

Lost the thread? Say `where am I`. After a restart, Claude Code shows it when you
send your first message.

## What changed from the original

- **Setup** is two questions, plus the task if you didn't give one, instead of up to ten.
- **Replies** aim for one screen, with one question, always last.
- **You decide less.** The AI makes cheap, reversible choices and lists them so you can veto
  any. The original asks you to work through more of the design yourself. If you want that,
  choose the **Deep** pace, or use the original.
- **Multiple choice is normal.** Your pick is then tested against a real case, because
  that is where the learning happens.
- **All the rules load with the `learn` command,** with no extra guide files to read.

## Your notes

Progress lives in `.vibe-wise/` in your project. Add that folder to `.gitignore` to keep it
out of Git. The plugin has no account, server, or telemetry. The AI reads your notes, so your
normal Claude Code or Codex data settings apply.

To start over, run `/vibe-wise-adhd:reset`. It asks first, backs up your notes, and never
touches your code.

## License

[MIT](LICENSE). Original work by Noah Kim.
