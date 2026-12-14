# skill-check

[한국어](README.md) | English

A skill for checking someone else's skill or prompt before using it as-is.

When you find a skill online, it is often hard to tell whether it was written for a coder, a marketer, an office worker, or a designer. That means steps that do not fit your work can slip in unnoticed.

`skill-check` reads the skill or prompt first, finds dangerous or unnecessary parts, and adapts only the safe core to your rules.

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
4. Adapts only the safe core to the user's rules.
5. Before saving, reports what was removed, what was kept, and how applying it improves the work.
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
