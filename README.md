# 🛟 beginner-mode

**A skill that makes AI coding agents safe for people who can't read the code yet.**

Millions of people now build apps and games with Claude, Codex or Cursor without knowing how to code. The agent is fast — and nobody is checking its work. One "small refactor" later, the thing that worked yesterday is gone.

`beginner-mode` turns the agent into a careful partner:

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

**Claude Code**
```bash
git clone https://github.com/Ncg0659/beginner-mode.git
cp -r beginner-mode/skills/beginner-mode ~/.claude/skills/
```

**claude.ai** — zip the `skills/beginner-mode` folder and upload it as a custom skill.

It triggers when you say things like *"I'm a beginner"*, *"I don't know how to code"* or *"kodlama bilmiyorum"*, and answers in your language.

## Who is this for?
- Career switchers learning to code by building
- Designers, founders and makers doing "vibe coding"
- Teachers running AI-assisted coding classes
- Anyone who wants their agent to be a bit more careful

## Contributing
Issues and PRs welcome — especially real "the agent broke my project" stories that this skill should have prevented.

## License
MIT
