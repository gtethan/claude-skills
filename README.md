# claude-skills

A small collection of skills for Claude. A skill is a folder of instructions that Claude loads when a task calls for it.

## Skills

| Skill | What it does |
|---|---|
| [deturboencabulate](skills/deturboencabulate/SKILL.md) | Rewrites dense, jargon-heavy text so that someone with none of the context understands it on the first read. |

## Installing a skill in Claude Code

Clone this repository once on each device, then copy the skill you want into your personal skills folder:

```bash
git clone https://github.com/gtethan/claude-skills.git ~/claude-skills
mkdir -p ~/.claude/skills
cp -R ~/claude-skills/skills/deturboencabulate ~/.claude/skills/
```

The skill is available from the next Claude Code session you start. To pick up later changes, run `git -C ~/claude-skills pull` and copy the folder again.

## deturboencabulate

Named for the Turbo Encabulator, the spoof technical description in which every word sounds meaningful and the listener learns nothing. Writing produced at the end of long, deep work often reads the same way to anyone who was not there.

Say "deturboencabulate that" or "say that in English" after a response you could not get through. It also works on pasted text or a file. The rewrite puts the point first, replaces each term with ordinary words or explains it where it first appears, and spells out names that were invented during the work. It keeps every fact and number. Where it cannot tell what something means, it says so in a short note after the text and does not guess.

### Writing this way by default

A skill acts only when it is called. To have Claude write plainly from the start, add the short set of standing rules in [always-on.md](skills/deturboencabulate/assets/always-on.md) to your personal instructions file. Run this once on each device:

```bash
cat ~/claude-skills/skills/deturboencabulate/assets/always-on.md >> ~/.claude/CLAUDE.md
```

For chats on claude.ai, paste the same text into your personal instructions in Settings.

### Tests

The skill's test cases are in [skills/deturboencabulate/evals](skills/deturboencabulate/evals). Each one is a dense text to rewrite, the reader it is for, and a list of checks on the result.
