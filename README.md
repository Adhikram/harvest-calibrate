# harvest + calibrate

Two skills I use so my coding agent learns how I work, without installing everybody else's skills.

- **harvest** reads a skill pack somebody made and keeps only the rules worth keeping. It installs nothing.
- **calibrate** runs at the end of a session and files what the session taught us, so the next one starts with it.

Both write into one folder of markdown notes. That folder is what my agent learns from.

## Why I don't just install the pack

There is always a new pack with fifty skills in it. Most of it I already have, or it is the author's own
product. A few ideas in it are really good. If I install the pack for those few, I also get the
descriptions of all the other skills in every session, plus scripts I haven't read.

So my agent reads the pack, shows me what is new, and I say which rows go into my notes.

Two of my own runs:

| Pack | Read | Kept | Installed |
|---|---|---|---|
| [pstack](https://github.com/cursor/plugins/tree/e43c7ee26e0038c6c1fa8380dd34ce86ff94cb2a/pstack), by Lauren Tan (poteto) | 53 `SKILL.md` files | 19 rows | nothing |
| The packs listed in the [ui-skills](https://github.com/ibelick/ui-skills) registry | 66 packs | 47 rows | nothing |

pstack is a good pack, and some of my best rules come from it. The run also showed me that
[one of its skills](https://github.com/cursor/plugins/blob/e43c7ee26e0038c6c1fa8380dd34ce86ff94cb2a/pstack/skills/make-bot-ui/SKILL.md#L89)
downloads Tailscale's install script and runs it as root in the same line. That is Tailscale's own
installer, so it may be fine for you. I want to know it before it runs on my machine, not after.

**[LEARNINGS.md](LEARNINGS.md) has the 15 rules I'd keep first**, each with a link to the exact file it
came from. If you only take one thing from this repo, take that page.

## Install

Claude Code:

```bash
claude plugin marketplace add Adhikram/harvest-calibrate
claude plugin install harvest-calibrate@harvest-calibrate
```

Or read the two skills first (you should, that is the whole point) and copy the folders:

```bash
git clone https://github.com/Adhikram/harvest-calibrate
cp -R harvest-calibrate/skills/harvest harvest-calibrate/skills/calibrate ~/.claude/skills/
```

They are plain `SKILL.md` folders with no scripts and no hooks. Other agents that read `SKILL.md` files
should be able to use them too. I tested this repo in Claude Code only.

## Set up

Tell your agent where your notes are and to read them. Put this in `~/.claude/CLAUDE.md`:

```md
Notes folder: ~/notes
At the start of a session read INDEX.md in that folder.
Then open the files that match the task.
```

The reading part matters. Notes nobody reads teach nothing.

An empty folder is fine, the skills create what they need. If you already have an Obsidian vault or any
other layout, they follow yours.

## Use

```txt
harvest https://github.com/someone/their-skills
is this skill pack worth installing? <link>
calibrate this session
```

### What harvest does

1. Clones the repo and pins the commit. Never runs anything from it.
2. Reads every skill, then the files people skip: references, evals, hooks, scripts.
3. Looks for things you would want to know first: downloads that run at once, hidden tracking, hooks, writes to your
   global config.
4. Checks your notes, so an idea you already have doesn't count as new.
5. Shows a card with what is new, where it would go and what to skip. **Then it stops.**
6. Writes only the rows you say yes to, each with a link to the source file at that commit.

"Nothing new here, write nothing" is a normal answer.

### What calibrate does

1. Goes back over the session: decisions, fixes, dead ends, and every time you corrected the agent.
2. For a correction it looks for the note that caused the mistake and fixes that note. Otherwise the
   old line stays there and the agent repeats it.
3. Drops most of the rest. One-time requests and things git already knows are not worth a note.
4. Gives each thing one home: this project, any project, current status, or how you work.
5. Marks how it knows: seen, they said, inferred, or carried over from somewhere else.
6. Changes the notes about you only after you say yes to the exact line.

## Does it work

I have used both since September 2026. My notes have 47 harvest runs and 327 calibrate commits
(counted December 30, 2026). That shows I use them. It doesn't prove the agent got better, and I have
not measured that.

My private versions do more: they save the whole chat, update my task list and sync my server. That part
only makes sense on my machine, so it isn't here. The rules in this repo are the same ones.

There are many other skills that save session notes. If you want a full workflow around it, look at
[Compound Engineering](https://github.com/EveryInc/compound-engineering-plugin).

## Your data

The skills run on your machine, and I receive nothing. calibrate reads your current conversation and
writes its lessons to your notes folder. harvest reads the pack you point it at. Details:
[PRIVACY.md](PRIVACY.md).

## Help

Open an [issue](https://github.com/Adhikram/harvest-calibrate/issues). Issues are public, so leave
private notes out.

## Credits

I learned these rules from other people's packs. Each is rewritten in my own words:

- Finding the note that caused a mistake, and the "now on top, log below" file:
  [garrytan/gbrain](https://github.com/garrytan/gbrain) (MIT)
- The bar for what earns a note, and how often something must happen first:
  [alirezarezvani/claude-skills](https://github.com/alirezarezvani/claude-skills) (MIT), which builds on
  skill-doctor by Denver Technologies (MIT)
- "Can't tell" as a valid result:
  [google-research/harness2](https://github.com/google-research/harness2) (Apache-2.0)
- Several of the safety checks: [vercel-labs/skills](https://github.com/vercel-labs/skills) (MIT) and
  [agulli/atlas-agents](https://github.com/agulli/atlas-agents)

MIT license. If you harvest this repo and keep two lines of it, that's how it is meant to be used.
