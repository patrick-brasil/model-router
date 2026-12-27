# Model Router

An add-on for Claude Code. Before I let it choose models for me, it has to show that its choices are good.

## Why

Tasks are not all the same size. A small job may not need the same model and effort as a hard one, and picking by hand for every task is easy to skip.

## What it does today

1. Claude Haiku reads the task.
2. It picks one of 5 model and effort choices.
3. The add-on logs that pick next to what really ran.

That is all. **It changes nothing yet.** Your task runs the way it would have run without it.

```mermaid
flowchart LR
    task["Task"] --> haiku["Claude Haiku reads it"]
    haiku --> pick["Picks 1 of 5 model and effort choices"]
    task --> run["Task runs as usual"]
    pick --> log[("Log")]
    run -->|"what really ran"| log
```

## Proven and not proven

**Proven:** very little so far. Testing started on December 27, 2026.

**Not proven:**

- That it saves any usage or money.
- That its picks keep the quality of the work.
- That it should be trusted to switch models on its own.

Other tools do similar things, such as claude-router and AutoMode. I don't claim to be first.

## Want to see it? Reach out

The code is private. Write to pepe@p2e.com.br or call 407-955-9666 and ask for Patrick.
