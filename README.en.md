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

`skill-check` finds these first.

## How it works

1. Reads the whole skill or prompt before running it.
2. Automatically removes self-promotion such as GitHub stars, follows, promotion, and referral links, and reports the removal.
3. If it finds dangerous content such as personal-information disclosure, cost, or executable files, it stops without saving or using it. It explains what is dangerous and lets the user decide whether to keep only the core or discard it.
4. Classifies the type. A procedure skill is adapted down to its safe core, fitted to the user's rules. A thinking-style prompt keeps its original text, with only short conflict guards added.
5. Before saving, reports which type it was classified as, what was removed, what was kept, and how applying it improves the work.
6. Saves only after the user approves.

## How to use

First, apply `skill-check` to the AI you use.

After applying it, simply paste the skill link or prompt you want checked. You do not need to say "check this with skill-check."

Example:

> https://github.com/example/example-skill

The AI will not run or save the link right away. It will read it first and tell you what should be removed and what is dangerous.

Prompts work the same way. Paste the prompt you want checked.

*If `skill-check` has not been applied to an AI first, pasting a skill link will not automatically trigger a check.

## Files

- `skills/skill-check/SKILL.md` — the skill itself
