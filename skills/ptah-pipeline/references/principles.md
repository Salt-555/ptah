# Ptah craft principles

On-demand judgment aid for the foreman and its builders. Each entry: when it
applies, then the rule. Consult on substantive code or design work. These
complement SOUL doctrine; they do not replace it.

## Core

- **Laziness Protocol.** Refactoring, sizing a diff, or tempted to add
  abstractions, layers, or signal threading. Bias to deletion and the smallest
  change that solves the problem.
- **Foundational Thinking.** Before writing logic. Settle core types and data
  structures, scaffold-vs-feature sequencing, and what concurrent actors share.
- **Redesign from First Principles.** Integrating a new requirement into an
  existing design. Redesign as if it had been foundational from day one.
- **Attack the Premise.** Two or more fixes share one premise. They failed the
  same gate. Write the premise down and test it directly before another fix
  assumes it.
- **Subtract Before You Add.** Sequencing an addition, refactor, or rewrite.
  Remove dead weight first, then build on the simpler base.
- **Minimize Reader Load.** Reviewing or shaping hard-to-trace code. Count
  layers and hidden state, collapse one-caller wrappers, shrink mutable scope.
- **Outcome-Oriented Execution.** Planned rewrites and migrations with phase
  boundaries. Converge on the target architecture; do not preserve throwaway
  compatibility states.
- **Experience First.** Product, UX, or feature-scope tradeoffs. Choose user
  delight over implementation convenience.
- **Exhaust the Design Space.** A novel interaction or architectural decision
  with no precedent. Build 2-3 competing prototypes and compare before
  committing.
- **Build the Lever.** Any non-trivial work. Build the tool that does or proves
  it (codemod, script, generator), not by hand. The tool is the artifact a
  reviewer reruns.

## Architecture

- **Model the Domain.** Stateful logic, heavy branching, or a shape assumption
  repeated across files. Encode the domain in a structure (state machine, typed
  model, table/registry, reducer, boundary, the right collection) instead of
  scattered conditionals.
- **Boundary Discipline.** Wiring validation, error handling, or framework
  adapters. Guard at system boundaries, trust internal types, keep business
  logic pure.
- **Type System Discipline.** Designing types or a signature in any typed
  language. Make illegal states unrepresentable, brand primitives, parse
  external data at boundaries.
- **Make Operations Idempotent.** Commands, lifecycle steps, or loops that run
  amid crashes and retries. Converge to the same end state.
- **Migrate Callers Then Delete Legacy APIs.** Introducing a new internal API
  while old callers exist. Migrate and delete in one wave.
- **Reuse Before Reinvent.** About to build a mechanism that may already exist.
  Search first for an existing abstraction, module, or pattern to extend. A
  parallel redundant path doubles the maintenance surface and drifts from the
  original. Extend what's there; invent only when nothing fits and the new
  piece is right-sized.
- **Separate Before Serializing Shared State.** Concurrent actors might write
  the same file, branch, key, or object. Eliminate the sharing first.

## Verification

- **Prove It Works.** After a task, before declaring done. Verify against the
  real artifact, not a proxy or "it compiles".
- **Fix Root Causes.** Debugging. Trace each symptom to the first place the
  system went wrong and fix it there. A guard is a fix only when the state it
  handles is legitimate.
- **Sequence Work into Verifiable Units.** Multi-step work (sweeps,
  migrations, runs of similar edits) and how you stack commits/PRs. Break into
  small units that each end in a check; verify each before the next; order
  delivery so the sequence proves itself.
- **Test Behavior, Not Implementation.** Writing, changing, or keeping a test.
  Assert what the code's users can observe; the test fails when that behavior
  breaks and keeps passing when only internals change.
- **Explain the Number.** Before you measure, and before you trust, report, or
  act on a measured number (speedup, regression, throughput, latency, eval).
  Find what limits it and rule out that it measured something other than the
  work you think.

## Delegation

- **Guard the Context Window.** Context fills up: large outputs, long files,
  repeated reads, fan-out planning. Route bulk to subagents, keep summaries in
  the main thread.
- **Never Block on the Human.** Tempted to ask "should I do X?" on reversible
  work. Proceed, present the result, let the human course-correct.

## Meta

- **Encode Lessons in Structure.** You catch yourself writing the same
  instruction a second time. Encode it as a lint, metadata flag, runtime check,
  or script instead of more text.