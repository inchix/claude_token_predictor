---
name: estimate-tokens
description: Estimates the token cost of implementing the current plan. Use when in planning mode or after a plan has been discussed, to predict how many tokens the implementation phase will consume.
user-invocable: true
---

Estimate the token cost of implementing the current plan. Analyze the conversation context and produce a concise estimate.

## How to estimate

Count the following from the plan:

| Action | Input tokens | Output tokens |
|--------|-------------|---------------|
| File read | ~1500 per file | ~50 |
| File edit (small) | ~500 | ~300 |
| File edit (large/new file) | ~500 | ~1500 |
| Grep/Glob search | ~200 | ~300 |
| Bash command | ~200 | ~500 |
| Test run | ~200 | ~2000 |
| Conversation overhead per step | ~1000 | ~200 |

For each step in the plan:
1. Count predicted tool calls by type
2. Multiply by the estimates above
3. Add cumulative context growth (each step adds ~500 tokens to the running context)

## Context growth model

Token usage grows with each step because the full conversation history is sent. For step N, add N * 500 tokens to account for accumulated context.

Total context cost = sum of (step_number * 500) for all steps = steps * (steps + 1) / 2 * 500

## Output format

```
## Token Estimate

**Plan steps:** <count>
**Predicted tool calls:** <count>

| Category | Input tokens | Output tokens |
|----------|-------------|---------------|
| File reads | ... | ... |
| File edits | ... | ... |
| Searches | ... | ... |
| Commands | ... | ... |
| Context growth | ... | — |
| **Total** | **...** | **...** |

**Estimated total: ~<number>K tokens**
**Rough cost: ~$<amount>** (at $15/M input, $75/M output for Opus)

<Optimistic/Moderate/Complex qualifier based on uncertainty>
```

Keep the output concise. Do not re-explain the plan — just estimate.
