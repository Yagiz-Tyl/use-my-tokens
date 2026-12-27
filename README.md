# Use My Tokens

A Claude skill that keeps improving your project while you sleep and leaves you a short report for the morning. It is for the night before your weekly limit resets, when unused usage would be lost anyway.

## Install

**Claude Code (macOS, Linux):**

```bash
git clone https://github.com/Yagiz-Tyl/use-my-tokens ~/.claude/skills/use-my-tokens
```

On Windows, clone it into `%USERPROFILE%\.claude\skills\use-my-tokens`. Start a new session afterwards.

**Claude app:** download this repository as a ZIP, rename the folder inside to `use-my-tokens`, zip it again and upload it as a skill in the settings.

## Use

Before you go to bed, write **"use my tokens"** in the chat where you work on the project. You can add a time or a priority: "Use my tokens until 7. Fix the login first."

Claude then:

1. opens a separate copy, so your original files stay as they are,
2. works in small steps, tests each one and undoes what does not work,
3. leaves `NIGHT_REPORT.md` with what changed and how to try it. You answer "merge" or "delete".

Where subagents are available, it works as a small team, which uses your limit faster. To turn that off, add "no subagents".

## Good to know

- **What it never does while you sleep:** spend money, use a free limit reset or other offers, publish, message anyone, merge into your main branch, delete permanently, or change accounts and passwords. The most it may push is its own night branch.
- **When it stops:** at your usage limit or the end time. If the reset is more than a day away, it uses at most a quarter of what is left. If extra paid usage is on, it stops at 95%, or at 90% with a team.
- **These are instructions, not a technical lock.** Keep your normal permission settings and backups.
- **It needs** Git and a Claude that can open your project files and run commands. To continue after the 5-hour limit it also needs a tool that can schedule messages, and to see your remaining usage it needs a browser signed in to your account.
- **Tested so far:** the original Turkish version on real projects overnight, and the main steps of this English version on small samples on Linux. Not tested yet in English: a full night, a real team of subagents, scheduled messages, reading the usage page, Windows and macOS.

## Files

| File | What it is |
|---|---|
| [SKILL.md](SKILL.md) | The skill itself: the instructions Claude follows |
| [LICENSE.md](LICENSE.md) | The full license |
| [NOTICE.txt](NOTICE.txt) | The copyright notice to keep with every copy |

## License

Free to use, change and share for noncommercial purposes under the [PolyForm Noncommercial License 1.0.0](LICENSE.md). Keep this notice with every copy:

Required Notice: Copyright 2026 Yağız Tüylü (https://github.com/Yagiz-Tyl)

**Commercial use needs the author's permission.** Contact [Yağız Tüylü](https://github.com/Yagiz-Tyl) first.

Not affiliated with Anthropic. Claude is a trademark of Anthropic.

Contact: yagizztuylu@gmail.com
