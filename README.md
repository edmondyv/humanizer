# humanizer

Claude Code skill that removes AI-writing signals from text. Auto-detects the writing context (academic / enterprise / email / casual / technical / marketing / social) and applies the right rule profile for that mode.

Targets below 50% on ZeroGPT, GPTZero, and Turnitin AI when run in `academic` mode. Other modes optimise for "reads like a real person wrote it" rather than a detector score.

## What's new in v3 vs prior skills

This skill merges two existing toolkits:

- **blader/humanizer** v2.5.1 (Wikipedia "Signs of AI writing" patterns, 29 rules)
- A hardened academic / business-prose preset with non-negotiable rules (no em-dashes, no curly quotes, no inline-header lists, no emojis, banned AI vocabulary)

…and adds:

- **Mode detection** — the skill picks one of seven writing contexts and applies a tailored rule profile
- **6 new rules** filling gaps neither source covered:
  - LinkedIn-isms ("Thrilled to announce", emoji-bulleted lists, "what a journey")
  - Email artifacts ("I hope this email finds you well", "Just bumping this to the top of your inbox")
  - Marketing clichés ("Unlock the power of", "Transform your X", "Game-changer")
  - Number specificity (humans give awkward true numbers; AI rounds)
  - Citation discipline (named / dated / hedged citations replace "experts say…")
  - Abstract-noun substitution (replace `landscape` / `ecosystem` / `framework` with concrete nouns)
- **Mode-specific output contracts** — academic mode returns a silent rewrite; marketing mode returns 2-3 alternate openings; social mode returns an alternate first sentence

## Install

Drop `SKILL.md` into your Claude Code skills directory:

```bash
mkdir -p ~/.claude/skills/humanizer
cp SKILL.md ~/.claude/skills/humanizer/SKILL.md
```

Or, project-scoped:

```bash
mkdir -p .claude/skills/humanizer
cp SKILL.md .claude/skills/humanizer/SKILL.md
```

Restart your Claude Code session. The skill auto-registers.

## Use

In any Claude Code session:

```
/humanizer
```

Then paste the text. The skill will:

1. Detect the mode (academic / enterprise / email / casual / technical / marketing / social) or ask you if ambiguous
2. Apply the universal 35-rule pass
3. Apply the mode profile
4. Run the 10-point anti-AI checklist
5. Return the rewrite per the mode's output contract

### Explicit mode

```
/humanizer mode=academic
/humanizer mode=email
/humanizer mode=social
```

### Voice calibration

```
Humanize this text. Here's a sample of my writing for voice matching: [paste sample]
```

Or:

```
Humanize this text. Use my writing style from /path/to/my-old-essay.md as a reference.
```

## Modes at a glance

| Mode | Use for | Output |
|---|---|---|
| `academic` | Thesis, essay, paper, research note | Silent rewrite. Just the prose. <50% AI detection target. |
| `enterprise` | Board pack, white paper, internal memo, pitch deck | Rewrite + one-line audit note |
| `email` | Any email to a named recipient | Rewrite + one line on what was changed |
| `casual` | Chat messages, DMs, personal notes | Rewrite. No commentary. |
| `technical` | README, API doc, postmortem, technical blog | Rewrite + inline `// note:` for unclear sections |
| `marketing` | Landing page, ad copy, tagline, sales email | Rewrite + 2-3 alternate openings |
| `social` | LinkedIn / X / Threads / Mastodon post | Rewrite + alternate first sentence |

## Why mode matters

A LinkedIn post and a doctoral thesis fail AI detection for completely different reasons. Each mode has its own dead giveaways. Each mode also has its own license to break "rules" that would matter elsewhere. The job is to apply the right strictness to the right text — not a single universal pass that flattens everything to the same register.

## Attribution

- **blader/humanizer** v2.5.1 — MIT — https://github.com/blader/humanizer
- Wikipedia "Signs of AI writing" — CC BY-SA 3.0 — https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing
- Mode profiles, hard rules, and the 6 gap-fill rules — Edmond Yvanovich, 2026

## License

MIT. See `LICENSE`.
