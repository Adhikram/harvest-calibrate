---
name: calibrate
description: >-
  Reviews the session that is ending and files what it taught you into your own
  notes, so the next session starts with it. Fixes, decisions, corrections you
  had to make, how you like things done. Use when the user says calibrate, "save
  what we learned", "remember this for next time", or "update my notes from this
  chat". You may suggest it once near the end of a session that produced
  something worth keeping. Never run it without a yes.
---

# Calibrate

At the end of a session, keep what the next one needs. Most of a session is not worth keeping.

Being asked ("calibrate this session") is the yes. If it was your idea, ask first.

## Where the notes live

Look for a line `Notes folder: <path>` in the instructions the user gave you for this session.
If there is none, ask once where the notes should go (suggest `~/notes`). Mention that the user can add that
line to their own instructions, so you don't have to ask again. Don't add it for them.
If the folder already has its own layout, follow it. If it is empty, use this one:

```txt
INDEX.md                      one line per file: what it covers
me.md                         how the user works, in every project
skills/<topic>.md             rules that hold in any project
projects/<name>/status.md     where the project stands right now
projects/<name>/<topic>.md    one subject per file
```

## Steps

1. **Go back over the session.** Decisions, fixes, dead ends, and every time the user corrected you.
   If code changed, look at what git says changed: write down what happened, not what was
   planned.

2. **Corrections first.** When the user had to correct you, follow
   [references/corrections.md](references/corrections.md). Find the line that made you wrong and fix it
   there. A new note next to an old wrong one leaves both in place.

3. **Drop what doesn't earn a place.** Check each item against
   [references/what-to-keep.md](references/what-to-keep.md). Saving nothing is a valid result. Say so
   and stop.

4. **Give each item one home.**

   | It is | It goes to |
   |---|---|
   | True for this codebase | `projects/<name>/<topic>.md` |
   | True in any project | `skills/<topic>.md`, short, with a link to the project file it came from |
   | Where the work stands, what is next | `projects/<name>/status.md` |
   | How the user works | `me.md`, and only after they said yes to the exact line |

   Not sure which? Ask. Never write the same thing in two places.

5. **Search before you write.** Look for the same rule under other words. If it is there, make that
   line better.

6. **Write it** in the shape below. Read a file before you change it. If reading failed, stop: a file
   you couldn't read is not an empty file.

7. **Rewrite the status.** `status.md` starts with `## Open first`: ten lines at most, covering focus,
   branch, what is committed and what isn't, next step, blockers. Replace it every time. Check branch
   and commit with git now, not from memory.

8. **Commit** if the notes folder is a git repo: only the files you wrote, named one by one.
   Push only if the user asked or their instructions say so.

9. **Report.** One line per file: what changed. Then what you dropped and why, and anything you could
   not check.

## The shape of a topic file

What is true now is on top and gets rewritten. How you know it is below and only grows.

```md
# <Subject>

## Now

- <one rule or fact per line> (seen)
- <what the user wants> (they said)

<!-- log: add below, never rewrite -->

## <What happened, in words> (YYYY-MM-DD)

<two to six lines>
Evidence: <file:line, commit, command and its output, or the user's words>
Origin: seen | they said | inferred | carried
```

- **seen**: you checked it in this session.
- **they said**: the user's own words or decision.
- **inferred**: your conclusion. Nobody confirmed it.
- **carried**: from a summary, another agent, or an old note. Not checked again.

Numbers and IDs get their source next to them, `41 ms (seen: bench run, 2026-01-14)`, or the word
`unverified`.

## Keep it small

- `INDEX.md` holds one line per file and nothing else. It is what the next session reads first.
- One subject per file. When a file covers two, split it.
- Never write passwords, tokens, keys, or private details about other people.
