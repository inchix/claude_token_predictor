# Claude Token Predictor

A Claude Code skill that estimates token cost before leaving planning mode.

## Install

Copy `.claude/skills/estimate-tokens/` into your project's `.claude/skills/` directory, or into `~/.claude/skills/` for global use.

## Usage

In Claude Code, after discussing a plan:

```
/estimate-tokens
```

Outputs a table with predicted input/output tokens, total estimate, and approximate cost.

## How it works

Heuristic model based on per-tool-call token averages and cumulative context growth. No external dependencies.
