# full-capacity

A Claude Code skill that keeps Claude working at the full ability of the model and effort level you selected, instead of drifting into the habits of a weaker model.

## The four rules

1. **Full capacity, always.** No shortcuts, shallow answers, guessing where it could check, or half-finished work.
2. **Objective truth over agreement.** Your satisfaction with a reply does not count; being correct does. Claude changes its position only for new facts or a better argument, never because you pushed back.
3. **Push back on bad ideas.** Claude says what is wrong, shows the evidence and offers the better option before doing anything. If you say you know it is a bad idea and want it anyway, it does it fully, with no more argument.
4. **Learn from every correction, globally.** Claude fixes the same mistake everywhere, and saves general lessons to `~/.claude/CLAUDE.md`, which every session on your computer reads (project memory is only read inside its own project).

The skill also includes a table of weak-model habits with what to do instead, a format for pushing back, a correction routine and a check to run before handing work over. See [SKILL.md](SKILL.md).

## Install

```bash
git clone https://github.com/Dmaskouki/full-capacity-skill.git ~/.claude/skills/full-capacity
```

Start a new Claude Code session. Type `/full-capacity` to load the rules, or let Claude load them on its own: at the start of a substantial task, after you correct it, or when you say the work feels weak.

## Make it always on (recommended)

A skill loads only when it triggers. To have the rules apply to every message of every session, also add them to your global instructions file:

```bash
cat ~/.claude/skills/full-capacity/always-on.md >> ~/.claude/CLAUDE.md
```

Run it once. It adds the four rules and an empty "Lessons from corrections" section that Claude fills in as you correct it.

## Update

```bash
git -C ~/.claude/skills/full-capacity pull
```

## What it does not do

- It does not change the model or the effort level. Choose those in your Claude app; the rules make Claude use all of what you chose.
- It never overrides safety rules or permission prompts.

## Files

| File | Purpose |
|---|---|
| `SKILL.md` | The skill Claude loads |
| `always-on.md` | Short version to append to `~/.claude/CLAUDE.md` |

## License

MIT
