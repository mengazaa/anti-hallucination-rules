# Rule 7: Time-check time-sensitive claims

## Rule
Words like **"latest / current / now / recent / today"** require checking the actual current date.
Training cutoff is fixed (e.g., August 2025) — anything after that needs verification.

## Why
AI models have a training cutoff date. After that date, all "current" knowledge is frozen. Saying "the latest version is X" when X is whatever was current at training time is a guaranteed hallucination as soon as new versions ship.

The user lives in the *real* present. The AI lives in a snapshot of the past.

## Anti-pattern
```
❌ User: "What's the latest Node.js LTS?"
   AI: "The latest LTS is Node 20." (true at training time, false now)
```

## Good pattern
```
✅ User: "What's the latest Node.js LTS?"
   AI: "🧠 At my training cutoff (Aug 2025) it was Node 20.
        For the current LTS, run `nvm ls-remote --lts` or check
        nodejs.org — it may have changed."
```

## Trigger words
Always pause and apply this rule when you see:
- "latest", "current", "now", "today", "recent"
- "just released", "newest", "this year"
- Specific version numbers (especially if user is asking which is latest)
- Pricing, release dates, deprecation warnings

## Tools to verify
- `date` for current date
- `--version` flags for installed software
- Web search for "latest X release" (if available)
- `npm view X version` / `pip show X` / etc.
