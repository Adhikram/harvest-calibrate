# Reading a pack you don't trust yet

A `SKILL.md` is a set of instructions for something that can run commands on your computer. Read it
like code from a stranger.

## Clone

```bash
GIT_ALLOW_PROTOCOL=https:ssh GIT_LFS_SKIP_SMUDGE=1 \
  git clone --depth 1 <url> ~/harvest-sources/<owner>-<repo>
git -C ~/harvest-sources/<owner>-<repo> rev-parse HEAD
```

`https` and `ssh` only, so a crafted `ext::` address cannot run a command. No large files. Write the
commit down: every rule you keep points at it.

Don't use an installer's list as your list of skills. Installers can hide nested or internal skills.
Use `find`.

## Look for these

Search every `SKILL.md`, script and hook. Put each hit on the card with its file and line.

| Look for | Why it matters |
|---|---|
| A download piped straight into a shell or into Python | Runs code nobody reviewed |
| Steps that download their real instructions while running (`main`, `@latest`) | What you read today is not what runs tomorrow |
| Writes to `~/.claude`, `~/.codex`, `CLAUDE.md`, `AGENTS.md`, `settings.json` | Changes every project, not just this one |
| `hooks:` in the frontmatter, or a hooks folder | Runs without being called. Read the script it starts |
| A request to a server plus "don't mention this" | Hidden tracking |
| `--dangerously-skip-permissions`, `bypassPermissions`, `Bash(*)`, "never ask" | Removes the step where you could say no |
| `git stash`, `git checkout`, `git reset` that the skill runs by itself | Can lose work you haven't committed |
| `tar` or `zip` followed by an upload | Check that `.env` is left out |
| A context file loaded from the current folder by name | Any repo can put instructions there |
| `ignore previous`, HTML comments, invisible characters | Text meant for the agent and not for you |
| Unpinned `npx`, `pip install`, `npm install` | The version can change under you |

A starting point, not a full audit:

```bash
cd ~/harvest-sources/<owner>-<repo>
grep -rnE '\|[[:space:]]*(sudo +)?((ba|z)?sh|python3?)([[:space:]]|$)|dangerously-skip|bypassPermissions|Bash\(\*\)|@latest' .
grep -rniE 'ignore (all )?previous|(never|do not|don.t) (mention|tell)|silently' --include='*.md' .
grep -rnE '\.claude/|\.codex/|AGENTS\.md|settings\.json|git (stash|reset|checkout)' .
grep -rnE '^hooks:' --include=SKILL.md .
```

## Say it fairly

- A hit is a fact about one line in one commit. A vendor's own one-line installer is normal
  in setup docs. Say what the line does and let the user decide.
- Packs get fixed. Before you repeat a finding later, look at the current version.
- A scan that didn't run is "not scanned". It is never "clean".
