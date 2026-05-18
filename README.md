# humanizer

Claude Code skill that removes AI-writing signals from text. **Near 1:1 fork of [blader/humanizer](https://github.com/blader/humanizer) v2.5.1**, with targeted calibrations for **non-native English speakers**.

## Why the fork

Non-native English speakers (French, German, Spanish, Italian, Dutch, etc.) write differently from natives. Their keyboards do not type em-dashes by default. They do not type curly quotes by default. They rarely reach for fluent-English idioms like "at the end of the day" or "kick the can down the road". They default to sentence case in headings.

So when an LLM produces these things inside a non-native writer's text, the AI tell is **doubly strong**: the pattern is rare for any human, and even rarer for a non-native one. This fork elevates those patterns to **hard rules** rather than soft preferences.

## Differences from blader/humanizer v2.5.1

Everything from blader's v2.5.1 is preserved verbatim (29 rules, the personality section, voice calibration, the full example). The fork adds:

1. **Interactive AI-detection target prompt at the start.** The skill asks the user (via `AskUserQuestion`) what detection score to target: Under 50% (Standard), Under 25% (Strict), Under 10% (Aggressive), or 0% (not recommended, with an explanation of why). Aggressiveness adjusts per target — strict runs the final anti-AI pass twice and forces opening-sentence diversity; aggressive adds human-noticeable detail per paragraph; 0% warns about overcorrection tells before applying.
2. **Non-native English calibration section** near the top — explains the elevated enforcement.
3. **Rule 14 (em / en dash overuse)** marked HARD RULE for non-native writers.
4. **Rule 17 (title case in headings)** marked HARD RULE for non-native writers.
5. **Rule 19 (curly quotation marks)** marked HARD RULE for non-native writers.
6. **New rule 30: Native-only idioms** — flags "at the end of the day", "the elephant in the room", "low-hanging fruit", "moving the needle", etc.
7. **New rule 31: Mixed-contraction patterns** — non-natives and LLMs both produce "it is" + "you're" + "I am" in the same paragraph; pick a register and hold it.

Nothing has been removed. Nothing has been restructured.

## Install

```bash
mkdir -p ~/.claude/skills/humanizer
cp SKILL.md ~/.claude/skills/humanizer/SKILL.md
```

Or project-scoped:

```bash
mkdir -p .claude/skills/humanizer
cp SKILL.md .claude/skills/humanizer/SKILL.md
```

Restart Claude Code. The skill auto-registers.

## Use

```
/humanizer
```

Paste the text, get a humanized rewrite. Same output format as blader/humanizer: draft rewrite, audit ("what makes this still AI"), final rewrite, summary of changes.

### Voice calibration

```
Humanize this text. Here's a sample of my writing for voice matching: [paste sample]
```

Or:

```
Humanize this text. Use my writing style from /path/to/my-old-essay.md as a reference.
```

## Attribution

- **blader/humanizer** v2.5.1 — MIT — https://github.com/blader/humanizer
- Wikipedia "Signs of AI writing" — CC BY-SA 3.0 — https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing
- Non-native English calibration, rules 30 and 31 — Edmond Yvanovich, 2026

## License

MIT. See `LICENSE`.
