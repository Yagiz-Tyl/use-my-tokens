# Use My Tokens

A Claude skill that keeps improving your project while you sleep, until your usage limit or the end time is reached, and leaves you a short report for the morning.

It is for the night before your weekly limit resets, when unused usage would be lost anyway.

## Install

In Claude Code on macOS or Linux:

```bash
git clone https://github.com/Yagiz-Tyl/use-my-tokens ~/.claude/skills/use-my-tokens
```

On Windows, clone it into `%USERPROFILE%\.claude\skills\use-my-tokens`. Start a new session afterwards.

In the Claude app: download this repository as a ZIP, rename the folder inside to `use-my-tokens`, zip it again and upload it as a skill in the settings.

## Use it

Before you go to bed, write "use my tokens" in the chat where you work on the project. That is enough. You can add more:

- "Use my tokens. My limit resets at 9 in the morning."
- "Use my tokens until 7. Fix the login first."

## What it does

1. **Works in a separate copy.** It opens a new folder and branch next to your project. Your original folder and your unsaved changes stay as they are.
2. **Sets goals it can measure,** such as passing tests or startup time, and writes down the starting values.
3. **Works in small, checked steps.** Each task gets a finish line, is run and tested, and is undone if it does not work.
4. **Puts a small team together, where subagents are available.** Claude coordinates and starts only the roles your project needs that night, such as a developer, a bug fixer, a tester or a security reviewer. Each one has its own job, its own files and its own folder. Nobody checks their own work, and Claude tests every result before it goes in. A team uses your limit faster and gets more done in the same night. If you don't want one, add "no subagents".
5. **Watches your limit.** If the reset is more than a day away, it uses at most a quarter of what is left. If extra paid usage is on, it stops at 95%, or at 90% with a team.
6. **Leaves `NIGHT_REPORT.md`:** what changed, before and after, how to try it, what did not work. You answer "merge" or "delete".

## What it never does while you sleep

Spend money, use a free limit reset or other offers, publish, message anyone, merge into your main branch, delete permanently, or change accounts and passwords. Work that needs one of these waits for you in the report.

These are instructions that Claude follows, not a technical lock. Keep your normal permission settings and backups.

## You need

- Claude with access to your project files and a shell (Claude Code, or a Claude chat that can run commands). Git has to be installed, but your project does not have to be a Git repository.
- **To continue after the 5-hour limit:** a scheduling tool that can send a message back to the same chat. Without one, the shift ends when that limit is reached.
- **To see your percentages:** a browser that Claude can use, signed in to your account. Without one it goes by the clock.

## What was tested

- **Used in practice:** the author has used the original Turkish version overnight on several projects.
- **This English version, tested on Linux with small sample projects:** opening the copy with Git, without Git, and in a Git folder without commits; unsaved changes and `.env` left alone; undo, backup, merge and delete. For the team: a separate folder for each agent, merging good work, and turning back work that fails the tests or conflicts.
- **Not tested yet in this English version:** a full night, a real team of subagents, the scheduled messages, reading the usage page, and Windows or macOS.

Not affiliated with Anthropic. Claude is a trademark of Anthropic.

## Author and license

Made by [Yağız Tüylü](https://github.com/Yagiz-Tyl).

Required Notice: Copyright 2026 Yağız Tüylü (https://github.com/Yagiz-Tyl)

You may use, change and share this skill for noncommercial purposes under the [PolyForm Noncommercial License 1.0.0](LICENSE.md). Keep the notice above with every copy. **Commercial use needs the author's permission:** contact the author through the GitHub profile first.
