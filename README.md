# Beyond Writing Code: Rebuilding an Engineering Workflow Around AI Agents

Most discussion of AI in software engineering stops at code generation. In my day-to-day work as a backend engineer on large-scale microservices, code generation turned out to be the smallest part of it. Over the past while I've reorganised almost my entire workflow — development, quality, operations, and collaboration — around AI agents, mostly using Claude Code. Here's what actually changed, and the few ideas that made it work.

## Give the agent the whole feature, not one repo

A real change rarely lives in a single repository. One feature often spans an interface-definition (IDL) repo plus three or four service repos. If you point an agent at one repo at a time, it has no idea how they relate.

So the first thing I do for a new task isn't writing code — it's creating a *feature workspace*: a directory with a single context file describing the whole change (the goal, the repos involved, the branch in each, and a separate git worktree per repo). The agent reads that one file and understands the full picture before touching anything. Each feature gets its own agent session, so I can run several unrelated changes in parallel without them bleeding into one another.

## Inject domain knowledge so the agent orchestrates, not just types

A generic agent waits. An agent that knows your environment plans.

I encode reusable knowledge as "skills" the agent loads on demand. A small but telling example: our code-generation step for interface definitions takes 60–90 seconds. Once the agent knows that, it stops idling — it kicks off the codegen and, while waiting, writes the business logic that doesn't depend on the generated output. That's the difference between an agent that generates text and one that *orchestrates work*.

## Separate generation from evaluation

If you ask the same model that just wrote the code to review it, it will tell you the code is excellent. Of course it will.

For review I dispatch an independent subagent that doesn't know who wrote the diff — it sees only the diff and a checklist. It pulls the change from our merge-request system, reviews against the checklist, and leaves line-level comments. Generation and evaluation have to be different actors before review finds anything real. This single idea — separating the roles — does more for quality than any clever prompt.

## Collapse multi-step rituals into one command

A lot of engineering is rote: build, commit, push, open a merge request. Every manual step is a chance to get it wrong. I've wrapped these into single commands — one that takes finished code through a remote build, commit, push and merge-request creation; another that handles the merge. The rule I follow: let the agent try and let it fail loudly — guardrail hooks catch mistakes before they ever leave my machine.

## Knowledge that compounds

The last piece is making the system improve itself: lessons get archived back into skills, useful skills get shared with the team, and the next task starts from a slightly better baseline than the last. The workflow isn't static — it accrues.

## Takeaways

The leverage was never in generating code faster. It was in three structural ideas: give the agent the full context of a change, inject the environment-specific knowledge it needs to plan, and keep generation and evaluation as separate roles. Code generation is table stakes; the workflow built around it is where the real gain is.
