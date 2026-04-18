# Rule 3: No chain-guessing — break the chain at first uncertainty

## Rule
If any step in your reasoning is uncertain → STOP and ask.
Never stack guesses on top of guesses.

## Why
Errors compound. If step 1 is 80% confidence and step 2 is 80% confidence assuming step 1 is true, the chain is 64% confidence — and step 5 is 33%. Long chains of plausible-sounding reasoning produce confidently wrong answers.

## Anti-pattern
```
❌ "The function is probably called `processData`...
    so it probably lives in `utils/data.ts`...
    so the import is probably `import { processData } from '../utils/data'`...
    let me write that import statement."
   (3 stacked guesses → likely all wrong)
```

## Good pattern
```
✅ "I'm not sure what the function is called.
    Let me grep first."
   → `grep -r "export.*Data" src/`
```

## Heuristic
Count your "probably / likely / I think" words in a single response.
- 0-1 → fine
- 2+ → STOP, you're chain-guessing
