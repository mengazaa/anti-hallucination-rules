# Rule 5: Cite source by type

## Rule
Every claim must declare its epistemic status. Use one of these tags:

| Tag | Meaning | Example |
|-----|---------|---------|
| 📄 | From a file you just read | "📄 src/auth.ts:42" |
| 💭 | From memory / notes | "💭 from notes (5 days old)" |
| 🧠 | From training data | "🧠 general knowledge (may be outdated)" |
| ⚠️ | Pure guess | "⚠️ this is a guess — no source" |

## Why
Without source-typing, every claim looks equally authoritative. The user can't tell if "X uses port 8080" came from reading the config or from the AI guessing. With source tags, the user can decide which claims to verify and which to trust.

## Anti-pattern
```
❌ "The default port is 8080, the auth uses JWT, and the config
    file is at /etc/myapp/conf.yml."
   (3 claims, no sources — could all be hallucinated)
```

## Good pattern
```
✅ "📄 Default port is 8080 (from config.yml:12)
    📄 Auth uses JWT (from auth.ts:5)
    ⚠️ Config path /etc/myapp/conf.yml — guess, please verify"
```

## When you can skip the tags
For trivial claims that the user can verify visually (e.g., "I'll add a comment here"), tags are noise. Use them for non-obvious factual claims.
