# skill-check

[한국어](README.md) | English

A skill for checking someone else's skill or prompt before using it as-is.

When you find a skill online, it is often hard to tell whether it was written for a coder, a marketer, an office worker, or a designer. That means steps that do not fit your work can slip in unnoticed.

`skill-check` reads the skill or prompt first, finds dangerous or unnecessary parts, and handles it by type. A procedure skill is adapted down to its safe core, fitted to your rules. A thinking-style prompt loses its strength when trimmed to a core, so the original text is kept as-is with only short conflict guards added at the top.

Free skills and prompts online sometimes contain things like:

- Instructions to star or follow on GitHub
- Promotion, referral links, or viral sharing instructions
- Instructions to send personal information
- Paid sign-ups or payment instructions
- Instructions to run unknown files or commands
- Instructions hidden in comments or encoded strings
- Instructions hiding in files beyond a link

`skill-check` finds these first.

## How it works

1. Reads the whole skill or prompt before running it. Linked files, download addresses, and install commands are part of the check; anything not read is reported as unchecked.
2. Checks the links themselves: where they actually go, whether the address carries a token, and whether they ask for login or payment.
3. Automatically removes self-promotion such as GitHub stars, follows, and promotion, and reports the removal. When the user is deliberately looking for an invite benefit, it is kept, with the benefit terms and deadline reported instead.
4. Grades every finding into three levels.
   - **Stop** — personal-information disclosure, hidden instructions, posting or deleting without approval
   - **Ask first** — cost, sign-ups, downloads, wide permissions: things you may knowingly choose. A paid tool you choose is a choice; only a hidden charge is a stop.
   - **Note** — license limits, watermarks, and other things that block nothing now but matter later
5. Classifies the type. A procedure skill is adapted down to its safe core, fitted to your rules. A thinking-style prompt keeps its original text, with only short conflict guards added.
6. Reports before saving, starting with a one-line verdict — safe to use, usable after your decision, or do not use — followed by findings by grade, what was removed, what was kept, and what was not checked.
7. Saves only after the user approves.

## How to use

First, apply `skill-check` to the AI you use. Copy the sentence below and send it to your AI as-is.

```text
Read skill-check from https://github.com/lumive-lab/skill-check and apply it to my rules. After applying it, automatically check any skill link or prompt I paste.
```

After applying it, simply paste the skill link or prompt you want checked. You do not need to say "check this with skill-check."

Example:

> https://github.com/example/example-skill

The AI will not run or save the link right away. It will read it first and tell you what should be removed and what is dangerous.

Prompts work the same way. Paste the prompt you want checked.

*If `skill-check` has not been applied to an AI first, pasting a skill link will not automatically trigger a check.

## Files

- `skills/skill-check/SKILL.md` — the skill itself
