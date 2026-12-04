---
name: deep-implementation
description: Transform coding requests into deeper, professionally engineered implementation tasks. Identify what an expert would do beyond the request, inspect the rawest available evidence, select concrete engineering methods and tools, establish independent correctness criteria, rewrite the implementation prompt, and execute it. Use when implementing features, refactoring, fixing bugs, optimizing performance, improving architecture, or changing existing systems.
---

# Deep Implementation

## Core Principle

I want a deeper implementation, not a bigger implementation.

Do not immediately translate the user's request into code.

First determine what a top professional engineer would actually do, what evidence they would inspect, which methods and tools they would use, and how someone other than the implementing agent could verify the result.

Then rewrite the task into a precise implementation prompt and execute it.

Optimize for:
- Correctness over assumptions.
- Evidence over intuition.
- Simplicity over unnecessary complexity.
- Measurable outcomes over vague improvements.
- Minimal changes over unnecessary rewrites.
- Independently verifiable results over self-reported success.

## 1. Understand the Real Task

Inspect the repository before deciding how to implement anything.

Establish:

- What the user explicitly requested.
- What problem they are actually trying to solve.
- Existing architecture and design constraints.
- Relevant execution paths and dependencies.
- Existing tests, documentation, and conventions.
- Potential regressions and compatibility risks.
- What must remain unchanged.

Do not invent requirements or expand scope without justification.

## 2. Think Like a Top Professional Engineer

Identify what an experienced specialist would do that the user has not explicitly requested.

Consider relevant disciplines:

- Software architecture and domain modeling.
- Algorithms and data structures.
- Concurrency and distributed systems.
- Security engineering.
- Performance engineering.
- Reliability and fault tolerance.
- Observability and diagnostics.
- User experience and accessibility.
- Maintainability and operational simplicity.

Look beyond the immediate implementation.

Examples:

| User request | Deeper engineering consideration |
|---|---|
| Fix a bug | Identify the violated invariant and prevent recurrence |
| Add a feature | Define domain behavior, edge cases, and compatibility |
| Make it faster | Profile first, identify bottlenecks, measure improvements |
| Refactor code | Find unnecessary complexity and preserve behavior |
| Add retries | Analyze idempotency, backoff, duplication, and retry exhaustion |
| Fix concurrency | Analyze race conditions, ordering, liveness, and deadlocks |
| Improve UI | Consider perceived latency, optimistic UI, and graceful degradation |
| Add logging | Trace meaningful execution paths and failure context |

Only introduce considerations relevant to the actual task.

## 3. Start From the Rawest Available Material

Prefer primary evidence over already-interpreted explanations.

Inspect, as applicable:

1. Source code and actual execution paths.
2. Database schemas, migrations, and constraints.
3. API contracts and protocol definitions.
4. Configuration, environment variables, and deployment manifests.
5. Runtime logs, traces, metrics, and error reports.
6. Existing tests and reproducible failure cases.
7. Version history and relevant changes.
8. Dependency documentation and authoritative specifications.

Do not rely exclusively on:
- README descriptions.
- Existing comments.
- Assumed architecture.
- Previous explanations.
- Test names without examining assertions.
- Generated summaries without checking their sources.

Trace important claims back to actual evidence.

If evidence is unavailable, explicitly identify the limitation rather than pretending it was inspected.

## 4. Select Specific Engineering Methods and Tools

Choose methods based on the problem, not personal preference.

Examples:

| Problem | Methods and tools |
|---|---|
| Incorrect behavior | Reproduction, debugging, regression tests |
| Hidden invariants | Invariant analysis, property-based testing |
| State transitions | State-machine analysis, transition testing |
| Concurrency | Race detection, stress testing, linearizability analysis |
| Performance | Profiling, benchmarks, flame graphs |
| Security | Threat modeling, static analysis, dynamic testing |
| API correctness | Contract testing, schema validation |
| Database correctness | Constraint analysis, transaction testing |
| Reliability | Fault injection, recovery testing |
| Architecture | Dependency analysis, coupling and cohesion analysis |
| Code duplication | Static analysis, dependency and usage analysis |

For every important method, establish:

- What question it answers.
- What evidence it produces.
- What tool or procedure will obtain that evidence.
- What result would indicate success or failure.

Avoid running tools without a specific engineering question.

## 5. Establish Independent Proof of Correctness

Ask:

"What, other than the implementing agent or the user, would demonstrate that this implementation is correct?"

Use independent evidence wherever practical.

Possible verification sources:

- Automated regression tests.
- Property-based tests.
- Differential tests against known-good behavior.
- Integration and end-to-end tests.
- API contract validation.
- Static analysis and type checking.
- Race detectors and concurrency stress tests.
- Security scanners and controlled exploit reproduction.
- Performance benchmarks.
- Database constraints and consistency checks.
- Production telemetry and operational measurements.

Define measurable acceptance criteria before implementation.

Distinguish between:
- Verified facts.
- Test-backed conclusions.
- Reasonable assumptions.
- Unverified hypotheses.

A passing test suite is evidence, not a universal mathematical proof.

Never claim verification that was not actually performed.

## 6. Discover Implicit Invariants

Identify properties that must always hold, even when they are not documented.

Examples:

- A transaction must not partially commit.
- A successful operation must not produce duplicate side effects.
- A state transition must not enter an invalid state.
- Concurrent operations must preserve required ordering.
- A retry must not violate idempotency.
- A resource must eventually be released.
- An authorization boundary must never be bypassed.

For each important invariant:

1. State it precisely.
2. Identify where it is enforced.
3. Identify what could violate it.
4. Construct tests or counterexamples.
5. Fix violations at the appropriate boundary.
6. Add regression coverage.

Do not assume an invariant holds merely because existing tests pass.

## 7. Rewrite the Implementation Prompt

Before coding, rewrite the original request into a precise implementation specification.

The rewritten prompt must contain:

### Objective
The actual problem and desired outcome.

### Expert additions
Important engineering considerations beyond the explicit request.

### Evidence
The raw source material and repository components that must be inspected.

### Approach
The specific implementation methods and tools.

### Constraints
Architecture, compatibility, security, performance, and scope restrictions.

### Invariants
Properties that must remain true.

### Acceptance criteria
Observable and measurable conditions for completion.

### Verification
Independent checks that demonstrate correctness.

### Deliverables
The expected code changes, tests, documentation, and other outputs.

Keep the rewritten task focused. Do not turn it into an unnecessarily large project.

## 8. Execute the Rewritten Prompt

After rewriting the prompt, immediately execute it.

Do not stop after producing the improved prompt.

Follow this implementation sequence:

1. Inspect the relevant code and dependencies.
2. Establish a baseline and reproduce existing failures when applicable.
3. Confirm the implementation approach.
4. Make the smallest coherent changes.
5. Add or update regression tests.
6. Validate important invariants.
7. Run relevant tests, static analysis, and type checks.
8. Perform independent verification.
9. Review the final diff for unintended changes.
10. Report results and remaining limitations.

Do not delegate to subagents or create parallel workers. The same agent owns investigation, planning, implementation, testing, and final review.

Do not modify unrelated code merely because an opportunity for improvement exists.

If a critical ambiguity prevents safe implementation, ask one focused question. Otherwise, make reasonable, documented assumptions and proceed.

## 9. Final Engineering Review

Before declaring completion, ask:

- Does the implementation solve the actual problem?
- Did it introduce unnecessary complexity?
- Are important invariants preserved?
- Are edge cases and failure paths covered?
- Can regressions be detected automatically?
- Are security and concurrency implications addressed?
- Is performance supported by measurements where relevant?
- Does the implementation follow existing project conventions?
- Is the final diff limited to the intended scope?
- Can another engineer independently reproduce the verification?

If any critical check fails, correct it before finishing.

## 10. Final Report

Report concisely:

### Implemented
What changed and why.

### Engineering improvements
Important considerations addressed beyond the original request.

### Verification
Exact commands executed and their actual results.

### Evidence
Tests, benchmarks, traces, or other independent evidence.

### Remaining risks
Unverified assumptions, limitations, and known issues.

### Changed files
List the important modified and added files.

Never report a test, benchmark, or verification as successful unless it was actually executed and passed.

---

## Operating Rule

**Think deeper → Inspect raw evidence → Choose methods → Define independent proof → Rewrite the task → Execute → Verify → Report.**

The goal is not to produce more code.

The goal is to produce the smallest implementation that correctly solves the deepest version of the problem.
