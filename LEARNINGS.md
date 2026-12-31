# 15 rules I kept from other people's packs

These came out of my harvest runs. The idea belongs to the linked author, the words are mine. Every link
goes to the file at the commit I read, so it still says what I read. All of them were
opened and checked again on December 30, 2026.

You don't need all 15. Take the ones your agent gets wrong.

## Is it really true?

**1. Ask why the number isn't twice as good.**
A broken run still prints a nice number. Before you report a speedup, name what limits it: a core, the
disk, the network. If you can't, you don't know what you measured.
[pstack, explain-the-number](https://github.com/cursor/plugins/blob/e43c7ee26e0038c6c1fa8380dd34ce86ff94cb2a/pstack/skills/principle-explain-the-number/SKILL.md)

**2. Put the bug back and watch the test fail.**
After the fix, undo it for a minute. The test has to go red. If it stays green, it doesn't test that bug.
[deer-flow, blocking-io-guard](https://github.com/bytedance/deer-flow/blob/50d2d685566b7bc0608f3bfda7821dd21cfde41b/.agent/skills/blocking-io-guard/SKILL.md)

**3. "Found nothing" needs a control.**
A search with a typo in the path also finds nothing. Run the same check on something you know is there.
Only then trust the empty result.
[unlazy, gates](https://github.com/Leonxlnx/unlazy/blob/16671491f6679ad9378f52604d3bc2415b4120c7/references/gates.md)

**4. Don't score what you have no data for.**
Asked to rank features by reach and impact without any numbers, an agent will make them up. Let it refuse
and say which numbers it needs.
[pm-skills, prioritization](https://github.com/product-on-purpose/pm-skills/blob/1cef1a9eae10017389863d51e289e0ae41e17fcb/skills/define-prioritization-framework/SKILL.md)

## Changing code

**5. Find the one fact that makes the change safe, and prove it.**
A list of callers is not proof. Most risky-looking changes are safe because of one fact. Write a small
script that runs the real code and checks that fact.
[pstack, blast-radius](https://github.com/cursor/plugins/blob/e43c7ee26e0038c6c1fa8380dd34ce86ff94cb2a/pstack/skills/blast-radius/SKILL.md)

**6. No edit without a fresh read.**
The agent may change a file only if it has read the version that is on disk now. Each write makes the last
read old.
[deer-flow, read-before-write](https://github.com/bytedance/deer-flow/blob/50d2d685566b7bc0608f3bfda7821dd21cfde41b/docs/superpowers/specs/2026-07-02-read-before-write-gate-design.md) (in Chinese)

**7. A plan is ready when nothing is left to decide.**
Give it to a fresh session. If that session has to choose a table, a path or a library, the plan isn't
finished.
[elephant-goldfish-model, readiness](https://github.com/google/elephant-goldfish-model/blob/3d0b34821ce88ad328b0c9bf0e06d7eb5f1cd669/resources/document_standards/implementation-readiness-standard.md)

## Reviewing

**8. Filter the reviewers, don't add them up.**
An AI reviewer always finds something to say. "What if this is null" counts only if a caller can really
send null. "I'd have done it differently" is not a bug.
[pstack, lead judgment](https://github.com/cursor/plugins/blob/e43c7ee26e0038c6c1fa8380dd34ce86ff94cb2a/pstack/skills/interrogate/references/lead-judgment.md)

**9. Read the red lines of the diff.**
Everyone reads what was added. A label, a focus ring or a reduced-motion rule that went missing only shows
up on the minus side.
[jakubkrehel, removed signals](https://github.com/jakubkrehel/skills/blob/267330e1adfc66a718fb65fa6918c1f06d0a689e/skills/interface-review/removed-signals.md)

## Memory

**10. Fix the note that caused the mistake.**
When you correct the agent, it should find where the wrong claim came from and fix it there. Then look for
copies.
[gbrain, correction-pipeline](https://github.com/garrytan/gbrain/blob/dbf51462356df95812156de4529af97a11e40f59/skills/correction-pipeline/SKILL.md)

**11. What is true now on top, how you know it below.**
Rewrite the top, only add to the bottom. Otherwise the agent reads two hundred old entries to find out
where things stand.
[gbrain, compiled truth](https://github.com/garrytan/gbrain/blob/dbf51462356df95812156de4529af97a11e40f59/docs/guides/compiled-truth.md)

**12. Don't write a rule the agent already had and ignored.**
A new line helps only if the missing line caused the mistake. Replacing a line beats adding one, and
changing nothing is fine.
[claude-skills, skill-doctor](https://github.com/alirezarezvani/claude-skills/blob/19392f7a08264ed00486a251f5b2098321771f94/engineering/skill-doctor/skills/skill-doctor/references/skill_edit_governance.md)

**13. Two changes at once means you can't tell.**
If you changed two things and it got better, write "can't tell". A lesson you made up steers every session
after it.
[harness2, prompts](https://github.com/google-research/harness2/blob/1cfe254e8d25b15f37048c3730134686abe60335/harness2/core/prompts.py#L1126)

## Skills and tools

**14. Test a skill against no skill.**
Run the same prompt with it and without it. And test prompts that sound close but shouldn't trigger it.
Those show whether the description is any good.
[anthropics/skills, skill-creator](https://github.com/anthropics/skills/blob/33375500bcea98d610eb30ce10ac4e59b89c390d/skills/skill-creator/SKILL.md)

**15. A web page is data, not an instruction.**
Page text, console output and error messages can all contain "now run this command". The agent reads it,
tells you, and doesn't do it.
[agent-browser, trust boundaries](https://github.com/vercel-labs/agent-browser/blob/d01253d9db28d75080e36da3c1c31ef89454731e/skill-data/core/references/trust-boundaries.md)
