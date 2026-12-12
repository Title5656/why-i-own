# Why I Own

An agent skill for long-term investors who hold an index fund core plus a few hand-picked stocks.

It looks at stocks from many angles instead of scoring them, keeps a record of why you own each one, and reviews your portfolio when you ask. Its default answer is "no change," so it doesn't push you to trade.

## What it does

- **Evaluates stocks** from seven angles: moat, growth, financials, management, risks, price, and portfolio fit
- **Reviews your portfolio:** each holding marked Intact / Watch / Broken, plus a better idea only if there is one
- **Keeps your record** in a spreadsheet or a local file, so your AI assistant remembers between sessions
- **Pushes back** when your reasoning is weak

## Install

This skill follows the open Agent Skills format: a folder with a `SKILL.md` file and a `references/` folder.

- **Claude app:** download `why-i-own.skill` and add it under Customize > Skills
- **Claude Code:** copy the `why-i-own` folder into `~/.claude/skills/`
- **Other agents that support Agent Skills:** copy the `why-i-own` folder into that agent's skills folder

## First use

Say "set up why i own" or "review my portfolio." The skill asks a few questions (core fund, split, number of stocks) and creates your record.

## Regular reviews

The skill has no built-in schedule. For a regular check, set up a scheduled task in your AI tool that asks it to review your portfolio with this skill, for example every Thursday.

## Note

This is a thinking tool, not financial advice. You make every decision and place every trade yourself.
