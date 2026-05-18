# humanizer

Claude Code skill that removes AI-writing signals from text. Strictly grounded in two source prompts:

- **[blader/humanizer](https://github.com/blader/humanizer) v2.5.1** — 29 rules from Wikipedia's "Signs of AI writing"
- **Edmond's academic / business-prose humanizer prompt** — hard rules, voice samples, sentence-rhythm targets, citation discipline, number specificity, escalation checklist

Nothing has been invented on top of those two sources.

## What the skill does at runtime

1. **Step 0 — asks for a detection target** (`AskUserQuestion`): Under 50% (Standard) / Under 25% (Strict) / Under 10% (Very strict) / 0% (Not advised). The target determines how many iterations to spend per flagged sentence. Lower targets = more time per sentence, not more eccentric writing.

2. **Step 1 — detects or asks the writing purpose**: academic / enterprise / email / casual / technical / marketing / social. Academic triggers the Academic Overlay (Edmond's full academic preset).

3. **Step 2 — non-native English calibration**: em-dashes, curly quotes, and title-case headings are elevated to hard rules because non-native keyboards don't type them by default, making them doubly strong AI tells when they appear.

4. **Step 3 — sentence-level iteration**: if the user pastes a detector report (ZeroGPT, GPTZero, Turnitin AI, Originality.ai, etc.) along with the text, the skill rewrites **only the flagged sentences** and iterates each one until it stops looking AI. The number of attempts per sentence scales with the target chosen in Step 0.

5. **Step 4 — universal rules**: all 29 blader rules apply, plus the Academic Overlay if the purpose is academic.

6. **Step 5 — final anti-AI pass**: "What makes the below so obviously AI generated?" → answer → "Now make it not obviously AI generated." Repeated 1× / 2× / 3× per target.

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

Paste the text. The skill asks for target + purpose, then rewrites.

### With detector output

If your text has been scored by an AI detector, paste the report alongside. The skill will pick out the flagged sentences and rewrite each one iteratively until it stops scoring AI.

```
Humanize this. ZeroGPT flagged these sentences as AI:
1. "The pivotal moment came when..."
2. "This serves as a testament to..."
...
```

### Explicit target / purpose

Bypass the questions by specifying in the prompt:

```
Humanize this to under 25% for an academic paper.
Humanize this for a LinkedIn post.
Humanize this email.
```

### Voice calibration

Provide a sample of your own writing:

```
Humanize this text. Here's a sample of my writing for voice matching: [paste sample]
```

Or:

```
Humanize this text. Use my writing style from /path/to/old-essay.md as a reference.
```

## Attribution

- **blader/humanizer** v2.5.1 — MIT — https://github.com/blader/humanizer
- Wikipedia "Signs of AI writing" — CC BY-SA 3.0 — https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing
- Academic Overlay, non-native English calibration, detection-target prompt, purpose detection, sentence-level iteration — Edmond Yvanovich, 2026

## License

MIT. See `LICENSE`.
