# Independent Review Subagent

The point: **the actor that generated the code must not be the actor that reviews it.**
Ask the model that just wrote a change whether the change is good and it will agree
with itself. Give a fresh subagent only the diff and a checklist, with no memory of
how the code was written, and it starts finding real problems.

## How I run it

1. Fetch the change (diff) from the merge-request system.
2. Spawn a **separate** subagent whose entire context is: the diff + the checklist
   below. It does **not** see the original task prompt or the author's reasoning.
3. It reports findings as line-level comments, each tagged by severity.
4. Only then do I (or the original agent) act on the findings.

This mirrors how human review works — a second pair of eyes that wasn't in your head
when you wrote it.

## Review checklist

**Correctness**
- [ ] Edge cases and error paths handled, not just the happy path
- [ ] Nil / empty / boundary inputs considered
- [ ] Concurrency: shared state, races, ordering assumptions
- [ ] Backward compatibility for existing callers / stored data

**Interfaces & data**
- [ ] Public interface changes are intentional and documented
- [ ] Enum / status mappings are exhaustive (no silent fallthrough to a zero value)
- [ ] Defaults are safe for older clients

**Operability**
- [ ] Failure of a downstream dependency is handled, not assumed away
- [ ] Logs / metrics enough to debug this in production
- [ ] No secrets, internal hostnames, or credentials in code or logs

**Scope & clarity**
- [ ] The change does only what it claims; no unrelated edits
- [ ] Names and structure match the surrounding code
- [ ] Dead code / leftover debugging removed

## Why a checklist, not just "review this"

A bare "review this" gets a bare review. A checklist turns review into something
repeatable and comparable across changes — and it encodes the failure modes you've
actually been bitten by, so the same class of bug doesn't slip through twice.
