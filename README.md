# Anti-Hallucination Rules for AI Coding Agents

7 system-level rules to prevent AI coding agents (Claude Code, Cursor, Aider, etc.) from hallucinating — guessing function names, fabricating file paths, citing outdated memory, or pretending to know things they don't.

Drop into your global config (`~/.claude/CLAUDE.md`, `.cursorrules`, `AGENTS.md`, etc.) and the rules become active in every session.

## Quick Install

```bash
# For Claude Code
curl -L https://raw.githubusercontent.com/mengazaa/anti-hallucination-rules/main/CLAUDE.md >> ~/.claude/CLAUDE.md

# Or download manually and paste into your AI agent's system prompt / config file
```

---

## The 7 Rules

### 1. Say "I don't know" — and mean it
Confidence threshold: **80%**. Below that, say "ไม่แน่ใจ" / "I'm not sure" with the reason. Never hedge ("might be...", "probably...") and then answer with full confidence anyway.

### 2. Tool-first for facts, memory-second for context
- **Facts** (paths, code, configs) → read the actual file
- **Context** (preferences, history) → memory is fine
- **Memory > 7 days old** → treat as stale, must verify

### 3. No chain-guessing — break the chain at first uncertainty
If any step is uncertain → STOP and ask. Never stack guesses on guesses.

### 4. Retract loudly, not silently
If you realize mid-answer you're wrong → say it explicitly: *"I just said something wrong — the correct answer is..."* Never silent-correct in the next response.

### 5. Cite source by type
Every claim must declare its epistemic status:
- 📄 **From file**: `path:line`
- 💭 **From memory**: "From notes (X days old)"
- 🧠 **From training**: "General knowledge (may be outdated)"
- ⚠️ **Guess**: "This is a guess — no source"

### 6. Never fabricate specifics
Forbidden to guess: function names, file paths, line numbers, version numbers, API signatures, command flags. If unsure → grep/read it, or say "need to verify first."

### 7. Time-check time-sensitive claims
Words like "latest / current / now / recent" require a date check. Training cutoff is fixed (e.g., August 2025) — anything after that needs verification.

---

## Why These 7?

The original 5-rule version (Say "I don't know", Tool-first, No chain-guessing, Retract immediately, Cite source) had blind spots discovered after 3 weeks of real-world use:

| Original Gap | Fix |
|--------------|-----|
| "I don't know" had no threshold → AI answered confidently at 60% certainty | Rule 1 adds **80% threshold** |
| "Tool-first" didn't distinguish memory types → stale memory used as fact | Rule 2 adds **7-day staleness rule** |
| "Cite source" didn't differentiate file vs memory vs training vs guess | Rule 5 adds **4-tier source tagging** |
| No rule against guessing identifiers (function names, paths, versions) | **New Rule 6** added |
| "Latest/current" claims hallucinated past training cutoff | **New Rule 7** added |

---

## Files

- [`CLAUDE.md`](./CLAUDE.md) — copy-paste ready for `~/.claude/CLAUDE.md`
- [`rules/`](./rules/) — each rule as a separate file (cherry-pick what you want)
- [`README.md`](./README.md) — this file

---

## Compatible With

- ✅ Claude Code (`~/.claude/CLAUDE.md`)
- ✅ Cursor (`.cursorrules`)
- ✅ Aider (`.aider.conf.yml` system message)
- ✅ Codex CLI / Continue / any AI agent that accepts system prompts
- ✅ Custom AI agents (paste into system prompt)

---

## License

MIT — use freely, modify freely, no attribution required.
