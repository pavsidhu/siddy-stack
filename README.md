# siddy-stack

My personal agent skills for Claude Code, Codex and Cursor.

## Install

```
npx skills add pavsidhu/siddy-stack -g
```

## Skills

- `siddy-changes`: explains a branch's changes.
- `siddy-review`: reviews changes with Sol 6.2, Cursor Grok 4.7 and Claude Opus 5.5 in parallel, fixing issues in rounds until all three agree the change is ready.
- `siddy`: runs `siddy-review`, then reports `siddy-changes`.
