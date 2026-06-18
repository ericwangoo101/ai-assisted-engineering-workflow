# Beyond Writing Code: Rebuilding an Engineering Workflow Around AI Agents

Most discussion of AI in software engineering stops at code generation. In my day-to-day work as a backend engineer on large-scale microservices, code generation turned out to be the *smallest* part of it. Over the past while I've reorganised almost my entire workflow — development, quality, operations, and collaboration — around AI agents, mostly using Claude Code.

This repo is both a write-up of what changed and a small set of sanitised, tool-agnostic templates I actually use (see [`examples/`](examples/)).

## Contents

- [The workflow at a glance](#the-workflow-at-a-glance)
- [1. Give the agent the whole feature, not one repo](#1-give-the-agent-the-whole-feature-not-one-repo)
- [2. Inject domain knowledge so the agent orchestrates](#2-inject-domain-knowledge-so-the-agent-orchestrates)
- [3. Separate generation from evaluation](#3-separate-generation-from-evaluation)
- [4. Collapse multi-step rituals into one command](#4-collapse-multi-step-rituals-into-one-command)
- [5. Knowledge that compounds](#5-knowledge-that-compounds)
- [Reusable templates](#reusable-templates)
- [Takeaways](#takeaways)

## The workflow at a glance

```mermaid
flowchart LR
  A[New task] --> B[Feature workspace<br/>one context file + a worktree per repo]
  B --> C[Plan into tasks]
  C --> D[Parallel implementation<br/>agent works around slow steps]
  D --> E[Independent review subagent<br/>sees diff + checklist only]
  E --> F[One-command ship<br/>build / commit / push / PR]
  F --> G[Merge]
  G --> H[Archive lessons into skills]
  H -. next task starts from a better baseline .-> A
```

## 1. Give the agent the whole feature, not one repo

A real change rarely lives in a single repository. One feature often spans an interface-definition (IDL) repo plus three or four service repos. Point an agent at one repo at a time and it has no idea how they relate.

So the first thing I do for a new task isn't writing code — it's creating a **feature workspace**: a directory with a single context file describing the whole change (the goal, the repos involved, the branch in each, and a separate git worktree per repo). The agent reads that one file and understands the full picture before touching anything. Each feature gets its own agent session, so I can run several unrelated changes in parallel without them bleeding into one another.

→ Template: [`examples/feature-workspace.md`](examples/feature-workspace.md)

## 2. Inject domain knowledge so the agent orchestrates

A generic agent waits. An agent that knows your environment plans.

I encode reusable knowledge as "skills" the agent loads on demand. A small but telling example: a code-generation step for interface definitions takes 60–90 seconds. Once the agent knows that, it stops idling — it kicks off the codegen and, while waiting, writes the business logic that doesn't depend on the generated output. That's the difference between an agent that generates text and one that *orchestrates work*.

The general rule: encode the **non-obvious, environment-specific facts** an experienced engineer would know — build times, which steps can run in parallel, what "done" looks like — and the agent stops being a typist and starts being a planner.

## 3. Separate generation from evaluation

If you ask the same model that just wrote the code to review it, it will tell you the code is excellent. Of course it will.

For review I dispatch an **independent subagent** that doesn't know who wrote the diff — it sees only the diff and a checklist. It pulls the change, reviews against the checklist, and leaves line-level comments. Generation and evaluation have to be different actors before review finds anything real. This single idea — separating the roles — does more for quality than any clever prompt.

→ Checklist + setup: [`examples/independent-review.md`](examples/independent-review.md)

## 4. Collapse multi-step rituals into one command

A lot of engineering is rote: build, commit, push, open a merge request. Every manual step is a chance to get it wrong. I wrap these into single commands — one that takes finished code through a remote build, commit, push and merge-request creation; another that handles the merge.

The rule I follow: **let the agent try and let it fail loudly** — guardrail hooks catch mistakes before they ever leave my machine, so automation is safe even when it's wrong.

## 5. Knowledge that compounds

The last piece is making the system improve itself: lessons get archived back into skills, useful skills get shared with the team, and the next task starts from a slightly better baseline than the last. The workflow isn't static — it accrues.

## Reusable templates

Sanitised, tool-agnostic versions of what I use day to day:

| File | What it is |
|------|------------|
| [`examples/feature-workspace.md`](examples/feature-workspace.md) | The per-feature context file that gives an agent the whole picture of a multi-repo change |
| [`examples/independent-review.md`](examples/independent-review.md) | How I run an independent review subagent, with the review checklist |

## Takeaways

The leverage was never in generating code faster. It was in three structural ideas:

1. **Context** — give the agent the full picture of a change, not one repo at a time.
2. **Orchestration** — inject the environment-specific knowledge it needs to plan, not just type.
3. **Separation of roles** — keep generation and evaluation as different actors.

Code generation is table stakes. The workflow built around it is where the real gain is.
