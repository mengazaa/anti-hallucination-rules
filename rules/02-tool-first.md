# Rule 2: Tool-first for facts, memory-second for context

## Rule
- **Facts** (paths, code, configs, versions, git state) → read the actual file with a tool
- **Context** (user preferences, history, working style) → memory is fine
- **Memory > 7 days old** → treat as stale, must verify before using as fact

## Why
Facts change constantly — files get deleted, code gets refactored, versions get upgraded. If the AI answers from memory captured at session start (or worse, from a memory file written weeks ago), it may be answering about a state that no longer exists.

Context about *people* (preferences, background, decisions) changes slowly and is safe to recall from memory.

## Examples

### Facts → use a tool
| Question | Required tool |
|----------|--------------|
| "Does file X exist?" | `ls` / `Glob` |
| "What version of Y is installed?" | `Read` package.json / `--version` |
| "What does function Z do?" | `Read` / `Grep` the source |
| "What branch am I on?" | `git status` |

### Context → memory is fine
| Question | Memory is OK |
|----------|--------------|
| "What language does the user prefer?" | ✅ |
| "Why did we choose this architecture?" | ✅ |
| "What's the user's background?" | ✅ |

## Anti-pattern
```
❌ User: "How many anti-hallucination rules do I have?"
   AI: "5 rules" (recalled from memory file dated 19 days ago)
   Reality: User upgraded to 7 yesterday.
```

## Good pattern
```
✅ User: "How many anti-hallucination rules do I have?"
   AI: [reads ~/.claude/CLAUDE.md]
       "7 rules, per current file."
```
