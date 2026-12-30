# Agents

Personal agent instructions (`AGENTS.md`) and skills for AI assistants (Kimi Code, Claude Code, and compatible tools).

## Contents

- `AGENTS.md` — personal instructions: answer style, Clean Code rules, naming rules, STE writing rules.
- `skills/` — the skills listed below.

## Skills

### General

| Skill | What it does |
|---|---|
| `grill-me` | Entry point: a relentless interview to sharpen a plan. Calls `grilling`. |
| `grilling` | The interview engine behind `grill-me`. |
| `i-have-adhd` | Shape output for a reader with ADHD. |
| `teach` | Teach the user a topic over multiple sessions. |

### Coding

| Skill | What it does |
|---|---|
| `code-review` | Review a diff on two axes: standards and spec. |
| `codebase-design` | Shared vocabulary for module design: depth, seams, interfaces. |
| `contract-stubs` | Write contracts (DTOs, interfaces, stubs) in code before TDD. |
| `cut-fluff` | Remove filler from docs and comments, write in STE. |
| `docblocks` | Write docblocks that tell intent, like manual entries. |
| `explain` | Explain a topic in plain words, with pictures and examples. |
| `guideme` | Guide the user to write the code themselves: an implementation guide, not code. |
| `implement` | Implement work from a spec or tickets. Uses `tdd`, `docblocks`, `cut-fluff`, `code-review`. |
| `tdd` | Test-driven development, the red phase. Uses `contract-stubs`, `codebase-design`, `code-review`. |

### Finances

| Skill | What it does |
|---|---|
| `analyze-bond` | Analyze a bond for purchase on the Belarusian market: profitability, issuer, registry checks, pitfalls. |

## Install

Symlink this repo to the places where the tools read it:

```bash
ln -s ~/dev/agents ~/.agents
ln -s ~/.agents/skills ~/.claude/skills
ln -s ~/.agents/AGENTS.md ~/.claude/CLAUDE.md
```

To update, pull this repo. The symlinks do not change.

## Credits

Some skills come from other authors. They are referenced here with their source. The original skills can contain local edits.

| Skill | Source |
|---|---|
| `code-review` | [mattpocock/skills](https://github.com/mattpocock/skills) by Matt Pocock |
| `codebase-design` | [mattpocock/skills](https://github.com/mattpocock/skills) by Matt Pocock |
| `grill-me` | [mattpocock/skills](https://github.com/mattpocock/skills) by Matt Pocock |
| `grilling` | [mattpocock/skills](https://github.com/mattpocock/skills) by Matt Pocock |
| `guideme` | [sem-skills](https://github.com/SemyonSinchenko/sem-skills) by Semyon Sinchenko |
| `i-have-adhd` | [ayghri/i-have-adhd](https://github.com/ayghri/i-have-adhd) by Ayoub Ghriss |
| `implement` | [mattpocock/skills](https://github.com/mattpocock/skills) by Matt Pocock |
| `tdd` | [mattpocock/skills](https://github.com/mattpocock/skills) by Matt Pocock |
| `teach` | [mattpocock/skills](https://github.com/mattpocock/skills) by Matt Pocock |
