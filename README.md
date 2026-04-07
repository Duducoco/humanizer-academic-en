# Humanizer Academic English Edition

A Claude Code skill that detects and removes AI-generated writing traces from English academic prose. Lightweight, token-efficient, and ready to use out of the box.

## What This Is

A concise set of editing rules that guide an LLM to identify and eliminate AI writing patterns in academic papers. The rules are built around patterns recognized by AIGC detectors: the goal is to change the *patterns*, not the content.

This project prioritizes **brevity, accuracy, and token economy** — no lengthy examples or scoring systems, just the rules that work directly. Paste and use; no wasted context.

## File Guide

| File | Format | Description |
|---|---|---|
| [`SKILL.md`](SKILL.md) | Claude Code Skills | YAML frontmatter, installable to `~/.claude/skills/` |
| [`SYSTEM_PROMPT.md`](SYSTEM_PROMPT.md) | System Prompt | Plain prompt text, works with any LLM |

Both files contain the same core content. Pick the format that fits your workflow.

---

## Installation

### Claude Code Skills

#### Option 1: Via npx skills (recommended)

[npx skills](https://github.com/vercel-labs/agent-skills) is an AI agent skill manager supporting Claude Code, Cursor, Codex, and 40+ AI coding assistants. Install with one command:

```bash
npx skills add Duducoco/humanizer-academic-en
```

After installation, the skill is automatically linked to your AI coding assistant. Verify:

```bash
npx skills list
```

Update to the latest version:

```bash
npx skills update Duducoco/humanizer-academic-en
```

Uninstall:

```bash
npx skills remove Duducoco/humanizer-academic-en
```

#### Option 2: Manual install

1. Download or clone this repository:

   ```bash
   git clone https://github.com/Duducoco/humanizer-academic-en.git
   ```

2. Copy `SKILL.md` to Claude Code's skills directory:

   - **macOS / Linux**: `~/.claude/skills/`
   - **Windows**: `%USERPROFILE%\.claude\skills\`

   ```bash
   cp humanizer-academic-en/SKILL.md ~/.claude/skills/humanizer-academic-en.md
   ```

3. Restart Claude Code or reload skills. Verify by typing:

   ```
   /humanizer-academic-en
   ```

#### Option 3: Direct download

Only the `SKILL.md` file is needed — no need to clone the full repository:

```bash
curl -o ~/.claude/skills/humanizer-academic-en.md \
  https://raw.githubusercontent.com/Duducoco/humanizer-academic-en/main/SKILL.md
```

---

### As a System Prompt (any LLM)

Copy the entire contents of `SYSTEM_PROMPT.md` and paste it into the System Prompt field of Claude, ChatGPT, DeepSeek, or any other LLM. The skill activates in any conversation.

No installation required — paste and go.

---

## Usage

### Claude Code Skills

After activating the skill, paste your paper excerpt directly:

```
/humanizer-academic-en Please polish the following passage:

[paste your text here]
```

You can also omit the prefix in skill-activated sessions:

```
Please polish the following passage:

[paste your text here]
```

### System Prompt

After setting the system prompt, send any text directly — no additional commands needed.

---

## What Gets Fixed

The skill targets 29 distinct AI writing patterns, including:

- **Inflated significance language** ("pivotal", "underscores the broader significance")
- **Promotional adjectives** ("groundbreaking", "remarkable", "compelling")
- **Formulaic scaffolding** ("not only... but also...", rule-of-three compulsion)
- **Vague attribution** ("studies show", "scholars argue" without citations)
- **Fake-depth sentence endings** ("thereby advancing the field...")
- **Overused AI vocabulary clusters** ("moreover", "notably", "showcase")
- **Em dash abuse** (banned in academic prose)
- **Excessive hedging or hedging stacks**
- **Passive-voice saturation**
- **Nominalization stacking** and heavy noun-based phrasing
- **Sentence-length and clause-depth overload**
- **Synonym cycling** to avoid repetition
- **Chatbot residue** ("I hope this helps", "as of [date]")
- **Generic optimistic conclusions**

The output preserves meaning, citations, and disciplinary register while restoring natural authorial voice.

---

## Style Modes

- **Hard mode** (default): shorter sentences, minimal modifiers, strict de-hype
- **Soft mode**: preserves more stylistic texture while still removing AI traces

---

## Acknowledgments

- [npx skills](https://clawhub.ai/cangtianhuang/humanizer-academic-en) — package distribution
- [Wikipedia: Signs of AI writing](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing) (WikiProject AI Cleanup)
- [blader/humanizer](https://github.com/blader/humanizer)
- [op7418/Humanizer-zh](https://github.com/op7418/Humanizer-zh)
- [redbaronyyyyy-eng/humanizer-zh-academic](https://github.com/redbaronyyyyy-eng/humanizer-zh-academic)

## License

MIT License
