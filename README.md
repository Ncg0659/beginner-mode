# 🛟 beginner-mode

**A skill that makes AI coding agents safe for people who can't read the code yet.**

More and more people build apps and games with Claude, Codex or Cursor without knowing how to code. The agent is fast — and nobody is checking its work. One "small refactor" later, the thing that worked yesterday is gone.

`beginner-mode` turns the agent into a careful partner:

![Side by side: without the skill the agent rewrites six files and says done; with it the agent makes one change and says what was checked](assets/demo.png)

*Illustration of the behavior the skill asks for.*

| Without | With `beginner-mode` |
|---|---|
| Rewrites 6 files to fix one button | One change at a time, safety point first |
| "Done ✅" (never ran it) | ✅ Checked / 🔍 Reviewed only / 📱 Needs you |
| "Fixed the race condition in the useEffect hook" | "The score now survives a page refresh" |
| Installs packages and adds API keys on its own | Asks first — with the safer alternative |
| Tries a 5th guess at the same bug | Stops after two and asks for the missing info |

## The five promises

1. **Nothing that works gets broken silently.**
2. **No surprises** — big or irreversible steps wait for a "yes".
3. **No jargon without a translation.**
4. **No fake progress** — "done" means it ran and worked.
5. **You stay in control.**

## Example report

> **What you asked for:** The high score should stay after closing the game.
> **What changed:** `game.js` — the score is now saved in the browser's storage (a small memory the browser keeps for each site).
> **What I checked:**
> ✅ Played, refreshed the page, score was still there.
> 📱 Needs you: open it on your phone, play once, close and reopen.
> **How to undo:** `game.backup.js` holds the previous version.
> **Next small step:** add a "reset score" button.
>
> 💡 *Did you know?* Browser storage is per device — your phone and laptop keep separate high scores.

## Install

**Claude Code** (plugin, two commands in your terminal)
```bash
claude plugin marketplace add Ncg0659/beginner-mode
claude plugin install beginner-mode@beginner-mode
```

**Codex, Cursor and other agents that read `SKILL.md`**
```bash
npx skills add Ncg0659/beginner-mode
```

**claude.ai**: zip the `skills/beginner-mode` folder and upload it as a custom skill.

<details>
<summary>Manual install</summary>

```bash
git clone https://github.com/Ncg0659/beginner-mode.git
mkdir -p ~/.claude/skills
cp -r beginner-mode/skills/* ~/.claude/skills/
```
</details>

It triggers when you say things like *"I'm a beginner"*, *"I don't know how to code"* or *"kodlama bilmiyorum"*, and answers in your language.

## Who is this for?
- Career switchers learning to code by building
- Designers, founders and makers doing "vibe coding"
- Teachers running AI-assisted coding classes
- Anyone who wants their agent to be a bit more careful

## What it can't do
It is a set of instructions, not a lock. It steers the agent toward careful habits but can't guarantee them, so keep backups of anything you care about.

## Contributing
Issues and PRs welcome — especially real "the agent broke my project" stories that this skill should have prevented.

If it saves you from one bad "small refactor", a ⭐ helps the next beginner find it.

## License
MIT
