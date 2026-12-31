# Privacy

Last changed: December 31, 2026

harvest and calibrate are two sets of text instructions for your coding agent. There is no server behind
them, no account, no tracking and no script. I receive no data from you.

## What they read

- **calibrate** reads the conversation you run it in, and your notes folder.
- **harvest** reads the skill pack, page or folder you name, and your notes folder.

Your agent does the reading, so the company that runs its model processes that text under your agreement
with that company.

## What they write

- Markdown files in your notes folder, on your machine. harvest asks before it writes. calibrate files
  project lessons and asks before it changes notes about you.
- harvest also keeps a copy of a pack it cloned, by default in `~/harvest-sources`.

Notes can hold personal details if your conversation did. calibrate is told never to write passwords,
tokens, keys or private details about other people. Read what it wrote, above all before you share the
folder or push it to a repo.

## What leaves your machine

harvest downloads the address you give it, so that site sees the request, as with any download. Nothing
else is sent by these skills, unless you tell calibrate to push your notes to a git repo of yours.

## How long it is kept

Until you delete the files. Removing the plugin does not remove your notes.

## Questions

Open an issue at https://github.com/Adhikram/harvest-calibrate/issues.
