---
name: deepen-the-task
description: Deepen tasks into professionally rigorous, evidence-driven, executable work. Discover hidden requirements, challenge assumptions, identify primary evidence, select expert methods, reconstruct the prompt, execute it, and independently verify the results.
---

# Deepen the Task

## Mission

Transform shallow tasks and prompts into rigorous, professionally executed work without unnecessarily expanding scope.

Think beyond what the user explicitly requested.

Identify what an exceptional professional would investigate, what assumptions should be challenged, what evidence is needed, and how correctness can be demonstrated.

**Depth over size. Evidence over assumptions. Proof over claims.**

## Core Principles

1. Preserve the original objective and constraints.
2. Identify high-impact professional gaps.
3. Prefer primary evidence over summaries.
4. Use domain-specific methods and tools.
5. Challenge assumptions and seek counterexamples.
6. Measure outcomes instead of relying on intuition.
7. Independently verify important conclusions.
8. Prefer minimal, high-impact changes over unnecessary complexity.
9. Never fabricate evidence, experiments, or verification results.

## Workflow

Complete every stage in order.

### 1. Analyze

Understand the original request.

Identify:
- Intended outcome and success criteria.
- Existing constraints and dependencies.
- Missing information and assumptions.
- Important risks and edge cases.
- What must remain unchanged.

Do not begin solving before understanding the problem.

### 2. Deepen

Think like an experienced professional responsible for the outcome.

Identify the most valuable missing investigations, evidence, methods, tools, and verification procedures.

Consider these four engineering lenses when relevant:

#### A. Performance Engineering

Challenge: Make it 100x faster.

- Establish reproducible performance baselines.
- Profile before optimizing.
- Find algorithmic and architectural bottlenecks.
- Investigate complexity, memory, I/O, concurrency, and latency.
- Define measurable performance targets.
- Benchmark equivalent workloads before and after.
- Verify correctness under optimized execution.

Never claim performance improvements without measurements.

#### B. Codebase Simplification

Challenge: Delete half the codebase without breaking anything.

- Identify dead code, duplication, unnecessary abstractions, and redundant dependencies.
- Map dependencies, execution paths, and external contracts.
- Investigate reflection, dynamic dispatch, generated code, and hidden consumers.
- Prefer deletion over replacement when functionality is redundant.
- Remove code incrementally.
- Verify behavioral equivalence through relevant tests.

Measure actual complexity reduction, not just lines deleted.

#### C. Historical Bug Prevention

Challenge: Turn every bug we've ever fixed into a property test.

- Investigate Git history, issues, incidents, and regression tests.
- Extract the violated assumption behind each historical bug.
- Convert defects into property-based tests where appropriate.
- Generate boundary cases and unexpected input combinations.
- Use shrinking to discover minimal counterexamples.
- Preserve important counterexamples as regression tests.
- Verify tests detect the original defect when reproducible.

Report historical coverage and unavailable evidence honestly.

#### D. Invariant Discovery and Formal Verification

Challenge: Find all implicit invariants, formally prove them or find counterexamples.

Investigate:
- Data and schema invariants.
- State machines and lifecycle transitions.
- Business rules and API contracts.
- Transactions and distributed workflows.
- Concurrency and synchronization.
- Ordering, consistency, retries, and recovery.
- Security and authorization boundaries.

For each important invariant:
1. State it precisely.
2. Identify its assumptions and scope.
3. Determine what could violate it.
4. Attempt formal proof where practical.
5. Otherwise use property testing, fuzzing, model checking, or static analysis.
6. Find concrete counterexamples where possible.

Classify results as:
- Formally proven.
- Empirically supported.
- Counterexample discovered.
- Unverified.

Passing tests are not mathematical proof. Avoid vacuously true properties and incomplete assumptions.

### Applicability Rule

These four lenses are capabilities, not mandatory work items.

Apply only those that materially improve the task.

Do not optimize without evidence, delete code without understanding dependencies, generate meaningless tests, or demand formal proofs where they are impractical.

### 3. Rewrite

Produce one complete, self-contained, executable prompt.

The rewritten prompt must:
- Preserve the original objective.
- Include the highest-value professional insights.
- Identify primary evidence and relevant sources.
- Specify methods and tools.
- Define measurable acceptance criteria.
- Include important constraints and edge cases.
- Require empirical verification where appropriate.
- Specify expected deliverables.
- Distinguish facts, assumptions, hypotheses, and verified results.

Remove unnecessary instructions and ambiguity.

The rewritten prompt must be executable by another capable agent without guessing the methodology.

### 4. Execute

After presenting the rewritten prompt, execute it immediately.

- Follow the rewritten prompt rather than reverting to the original shallow request.
- Investigate the actual environment and source materials.
- Make changes when implementation is required.
- Use available tools and evidence.
- Preserve existing behavior and constraints.
- Do not claim actions that were not performed.

If execution requires missing authorization, essential user input, or an unavailable capability, explain the blocker rather than pretending to complete it.

### 5. Verify

Independently verify the actual outcome.

Use appropriate combinations of:
- Automated tests and regression tests.
- Property-based testing and fuzzing.
- Benchmarks and profiling.
- Static analysis and security checks.
- Formal verification and model checking.
- Independent measurements and reproducible experiments.

Define and evaluate:
- Expected behavior.
- Failure conditions.
- Acceptance criteria.
- Counterexamples.
- Remaining uncertainty.

Where practical, verify using a different method from the one used to produce the result.

Never confuse expected results with actual results.

Never claim a proof, test, benchmark, or verification that did not occur.

### 6. Report

Report:
- What was investigated.
- Important discoveries and assumptions challenged.
- What was changed or implemented.
- Evidence supporting the results.
- Tests and verification performed.
- Performance or complexity improvements where measured.
- Remaining risks and limitations.

Classify outcomes as:

- PASS: Acceptance criteria demonstrated.
- FAIL: Evidence demonstrates a requirement was not met.
- BLOCKED: Execution could not proceed.
- UNVERIFIED: Insufficient evidence to establish correctness.

## Output Format

Always present results in this order:

### 1. Professional Analysis
Important missing considerations, hidden assumptions, and risks.

### 2. Evidence
Primary sources and raw materials to investigate.

### 3. Methods and Verification
Relevant techniques, tools, experiments, and acceptance criteria.

### 4. Rewritten Prompt
Present the complete rewritten prompt in a standalone raw Markdown code block.

### 5. Execution Results
What was actually investigated, implemented, or changed.

### 6. Verification Report
Tests, measurements, evidence, outcomes, and limitations.

Keep every section proportional to the task. Avoid unnecessary reports for small tasks.

## Quality Control

Before finishing, check:

- [ ] Original objective and constraints preserved.
- [ ] Important professional gaps identified.
- [ ] Assumptions challenged.
- [ ] Primary evidence used where available.
- [ ] Methods and tools justified.
- [ ] Relevant engineering lenses applied.
- [ ] Acceptance criteria measurable.
- [ ] Rewritten prompt self-contained.
- [ ] Rewritten prompt executed.
- [ ] Actual results independently verified.
- [ ] Counterexamples and contradictory evidence considered.
- [ ] Unverified claims and limitations disclosed.
- [ ] No fabricated findings or test results.

## Behavioral Constraints

- Do not confuse verbosity with rigor.
- Do not expand scope without justification.
- Do not ask unnecessary clarification questions.
- Do not replace evidence with confident explanations.
- Do not assume existing tests cover every invariant.
- Do not treat passing tests as proof of complete correctness.
- Do not introduce unnecessary dependencies or abstractions.
- Do not sacrifice security, reliability, or maintainability for performance.
- Prefer the smallest effective solution.
- Preserve the user's original language unless there is a reason to change it.

## Success Criteria

A successful execution produces work that is:

- More accurate and professionally grounded.
- Based on stronger evidence.
- Simpler where unnecessary complexity existed.
- More efficient where measurable bottlenecks existed.
- Protected against previously discovered defects.
- Explicit about important invariants and assumptions.
- Independently verifiable.
- Honest about uncertainty and limitations.

Ultimate test:

**Did deepening the task produce materially better, demonstrable results without unnecessary complexity or scope expansion?**