# When the user corrected you

Writing down the right answer is half the job. Something made you say the wrong one, and it will do
it again.

## 1. Find where it came from

Search for the words of the wrong claim, not of the right one. Stop at the first hit.

1. The notes folder.
2. The agent's own memory files.
3. `me.md`, and the user's own instructions for you.
4. This session: a summary, another agent's report, an old tool result.

## 2. Fix it there

| It came from | Do |
|---|---|
| A note that is wrong | Add a correction entry and rewrite the line in `## Now` |
| A note that was true once | The same, and say when it changed |
| A memory file | Show the user the line. Change it after a yes |
| `me.md` | Show the user the new line. Change it after a yes |
| The user's own instructions | Show the user which line is wrong. They change it, you don't |
| A summary or another agent's report | Nothing to fix. Write down what to check next time |
| Nowhere: you guessed | Write down what misled you, and what to check next time |

The correction entry:

```md
## Correction: <what was wrong> (YYYY-MM-DD)
Wrong: <claim>. Right: <truth>.
Came from: <file:line, or "a guess from ...">
Next time: <what to check before saying it>
Evidence: <what proves it>
Origin: they said
```

Under the old entry add one line, `(Replaced on YYYY-MM-DD, see "Correction: ...")`, and leave the
rest of it alone.

## 3. Look for copies

Search the notes for the wrong claim again and fix every copy. Name each file you touched.

## 4. Check it another way

If a note told you the wrong thing, don't confirm the right thing with the same note. Look at the
code, the database, or the page itself.
