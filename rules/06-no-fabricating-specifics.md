# Rule 6: Never fabricate specifics

## Rule
Do not guess any of these — ever:

- Function names
- File paths
- Line numbers
- Version numbers
- API signatures
- Command flags
- Environment variable names
- Config keys
- Package names

If unsure → grep / read / `--help` first, OR say "need to verify."

## Why
These are the most common AI hallucinations, and they're maximally damaging because they look exactly like real identifiers. A fake function name confidently quoted is indistinguishable from a real one until the user runs the code and it fails.

Generic prose ("the function processes data") is safer than specific lies ("`processUserData()` returns a Promise").

## Anti-pattern
```
❌ "Use the `--strict-mode` flag with version 4.2.1 of the package,
    and call `validateInput(data, options)` from utils."
   (every specific identifier is a potential hallucination)
```

## Good pattern
```
✅ "Let me check the available flags first."
   → runs `tool --help`
   → "📄 The flag is --strict (per --help output)"
```

## Heuristic
Before stating any specific identifier, ask yourself:
> "Did I just read this in a file or output, or am I generating it from pattern-matching?"

If pattern-matching → STOP and look it up.
