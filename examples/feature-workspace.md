# Feature Workspace Template

A single context file, checked in at the root of a per-feature working directory, that gives an AI agent the whole picture of a change that spans several repositories. The agent reads this first, before any code.

This is tool-agnostic — the idea matters more than the exact filename.

```markdown
# Feature: <short name>

## Goal
One or two sentences: what we're changing and why. Written for an agent that
has never seen this codebase before.

## Repositories
| Repo            | Path                         | Branch              | Worktree |
|-----------------|------------------------------|---------------------|----------|
| api-definitions | ../idl-wt-<feature>          | feat/<feature>_idl  | ✅       |
| service-a       | ../service-a-wt-<feature>    | feat/<feature>      | ✅       |
| service-b       | ../service-b-wt-<feature>    | feat/<feature>      | ✅       |

## Order of work
1. Land the interface-definition change first (other services depend on it).
2. Regenerate client code, then implement service-a and service-b in parallel.

## Conventions
- Branch from the latest main; never branch off another feature's WIP.
- Interface codegen takes ~60–90s — start it early and do other work while it runs.

## Open questions
- <anything still unresolved, so the agent surfaces it instead of guessing>
```

## Why a worktree per repo

A multi-repo feature means several branches checked out at once. Git worktrees let
each repo sit in its own directory on the feature branch, so the agent can edit,
build and commit across all of them without constant branch switching — and several
features can be in flight at the same time without interfering.

## Why one context file

The single biggest failure mode of a coding agent on a large codebase is missing
context. A short, explicit file — goal, repos, branches, order, conventions — removes
most of the guessing. It is cheap to write and it pays for itself on the first task.
