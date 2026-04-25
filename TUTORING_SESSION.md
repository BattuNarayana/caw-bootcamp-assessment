# Conceptual Tutoring Session Log

## Learner-provided state

- Skill: Problem solving with AI assistance
- Module: Initial Task understanding
- Step: CONTEXT
- DECIDE: Not yet made
- Learner progress:
  - reviewed `skill.md` instructions
  - attempted CLI setup but blocked by environment restrictions
  - chose conceptual progression focused on understanding before implementation

## CONTEXT step (current turn only)

### Step objective
Create a precise, engineering-ready problem statement before choosing an approach.

### Why this matters
Poor task understanding causes downstream errors: wrong scope, wrong assumptions, and misleading AI prompts.

### Practical framing for this module
Before implementation, define:
1. Goal (what must be true when done)
2. Inputs/context (what information is available)
3. Constraints (time, tools, non-goals)
4. Output format (what artifact/result is expected)
5. Acceptance criteria (how success is verified)

### Coaching question asked this turn
"In one sentence each, what are your goal, constraints, and acceptance criteria for this task?"

## Learner response (CONTEXT)

- Goal: Clearly define the problem requirements and structure before starting implementation to ensure correct understanding.
- Constraints: Limited environment (no CLI access), must rely on conceptual reasoning and AI guidance without executing full setup workflows.
- Acceptance criteria: A well-defined problem statement including inputs, outputs, constraints, and success criteria that can guide further design and implementation steps.

## Instructor strengthening (CONTEXT)

Stronger version:
- Goal: Produce a single, testable problem brief that removes ambiguity before any design choice is made.
- Constraints: No runtime validation (CLI blocked), so assumptions must be explicitly listed and reviewed for risk.
- Acceptance criteria: The brief must include scope boundaries, concrete input/output definitions, non-goals, and objective success checks that another engineer could execute without clarification.

What was improved and why it matters:
I added testability, assumption tracking, and handoff clarity so the problem definition is usable in real team workflows, not just personally understandable.

## Next coaching question (still CONTEXT)

"List the exact inputs, expected outputs, and two explicit non-goals for this task."

## Learner response (CONTEXT: inputs/outputs/non-goals)

- Inputs:
  - Instructions from `skill.md`
  - Current environment constraints (CLI blocked)
  - AI guidance and responses during interaction
- Expected outputs:
  - A clearly structured problem definition including scope, inputs, outputs, constraints, and acceptance criteria
  - A documented understanding that can guide further design and implementation
- Non-goals:
  - Implementing the final solution at this stage
  - Performing full CLI-based setup or executing environment-dependent commands

## Instructor strengthening (CONTEXT: problem definition draft)

Refined problem definition:
- Problem: Build an implementation-ready specification for the current module without relying on runtime tooling.
- Scope: Clarify what should be built and how success will be judged; exclude coding and environment setup.
- Inputs: `skill.md` protocol, known environment limitations, and iterative tutor-learner reasoning.
- Outputs: A written spec containing objective, scope boundaries, constraints, non-goals, and measurable acceptance criteria.
- Constraints: No UPSK CLI execution, no install path, and no environment-dependent verification.
- Success criteria: Another engineer can read the spec and start DECIDE/BUILD planning without additional clarification.

What improved and why:
I converted your bullets into a handoff-grade specification format (problem/scope/inputs/outputs/constraints/success), which reduces ambiguity before design decisions.

## Next coaching question (still CONTEXT)

"What are the top 3 risks or ambiguity points that could still cause misunderstanding during DECIDE or BUILD?"

## Learner response (CONTEXT: top risks)

1. Ambiguity in problem scope: Since the exact problem is not explicitly defined yet, there is a risk of framing an incorrect or incomplete problem statement, which can lead to wrong design decisions in later stages.
2. Misinterpretation of AI guidance: Relying on AI responses without critically validating them may introduce incorrect assumptions or suboptimal approaches, especially during decision and implementation phases.
3. Lack of execution validation: Due to environment constraints (no CLI execution), there is a risk that decisions made conceptually may not fully align with real-world execution behavior or system constraints.

## Instructor strengthening (CONTEXT: risk register)

Stronger version:
- Risk 1 — Scope drift / under-specification: Mitigate with explicit in-scope vs out-of-scope statements and acceptance criteria traceability.
- Risk 2 — AI suggestion quality risk: Mitigate with assumption tagging (`assumed`, `verified`, `unknown`) and a decision log that records rationale.
- Risk 3 — Execution-reality gap: Mitigate with a later validation plan that lists which assumptions must be runtime-tested once CLI access is restored.

What improved and why:
I converted each risk into an actionable mitigation pattern so your CONTEXT work directly reduces downstream DECIDE and BUILD failure probability.

## Next coaching question (still CONTEXT)

"For each of the 3 risks, name one concrete mitigation artifact you will produce now (e.g., scope table, assumption log, validation checklist)."

## Learner response (CONTEXT: mitigation artifacts)

1. Risk: Ambiguity in problem scope
   - Mitigation artifact: A detailed problem scope document defining boundaries, inputs, outputs, and exclusions.
2. Risk: Misinterpretation of AI guidance
   - Mitigation artifact: An assumption log where all decisions and AI suggestions are recorded and validated before implementation.
3. Risk: Lack of execution validation
   - Mitigation artifact: A validation checklist outlining expected behaviors and test scenarios to ensure correctness despite conceptual development.

## Instructor strengthening (CONTEXT: artifact quality)

Review: **Strong (9/10)**

Stronger version:
- Scope document must include: in-scope, out-of-scope, dependencies, and acceptance-criteria mapping.
- Assumption log must include: assumption statement, source (AI/user), confidence level, and validation plan.
- Validation checklist must include: scenario ID, expected result, failure signal, and later runtime verification owner.

What improved and why:
I added operational fields so each artifact can be executed by a team member, audited during DECIDE, and reused in BUILD without reinterpretation.

## Next coaching question (still CONTEXT)

"Which one artifact will you draft first, and what are its first 4 fields?"

## Learner response (CONTEXT: first artifact + first 4 fields)

Chosen artifact: Scope document (problem definition brief)

First 4 fields:
1. Goal (objective of the task)
2. Inputs (available data/context)
3. Outputs (expected result)
4. Constraints (limitations and boundaries)

## Instructor strengthening (CONTEXT: artifact schema quality)

Review: **Good (8.5/10)**

Stronger version:
- Keep those 4 fields, and add two required fields for execution quality:
  5. Non-goals (what we will explicitly not do now)
  6. Success checks (measurable acceptance criteria)

What improved and why:
I added non-goals and measurable success checks so scope stays controlled and completion can be judged objectively.

## Next coaching question (still CONTEXT)

"Draft one sentence for each of the 6 fields (Goal, Inputs, Outputs, Constraints, Non-goals, Success checks)."

## Learner response (CONTEXT: 6-field draft)

- Goal: Define a clear, unambiguous problem statement that accurately captures the task requirements before any implementation begins.
- Inputs: Instructions from `skill.md`, current environment constraints (CLI blocked), and ongoing AI-guided interaction context.
- Outputs: A structured problem definition document including goal, inputs, outputs, constraints, non-goals, and success criteria.
- Constraints: No CLI or environment execution available, must rely on conceptual reasoning and AI interaction, and avoid premature implementation.
- Non-goals: Writing or executing final solution code, setting up full environment workflows, or optimizing performance at this stage.
- Success checks: The problem definition is complete, unambiguous, and detailed enough that another engineer can proceed to design and implementation without additional clarification.

## Instructor strengthening (CONTEXT: completion check)

Review: **Strong (9.5/10)**

Polished CONTEXT spec:
1. Objective: Produce a handoff-ready problem definition before design or implementation.
2. Inputs: `skill.md` guidance, environment constraints, and validated tutor-learner reasoning.
3. Deliverable: A scope-controlled specification with explicit requirements, boundaries, and acceptance checks.
4. Constraints: CLI/runtime unavailable; reasoning must be evidence-based and assumption-tracked.
5. Exclusions: No coding, no setup workflows, no premature optimization.
6. Completion bar: Another engineer can begin DECIDE/BUILD from this spec without clarification.

What improved and why:
I tightened wording around handoff readiness and assumption discipline so this can function as a real engineering artifact, not just a learning note.

## Next coaching question (CONTEXT closeout)

"Do you want to freeze this as the final CONTEXT spec and move to DECIDE next turn?"

## Learner confirmation

Learner confirmed: freeze final CONTEXT specification and proceed to DECIDE.

## DECIDE step (current turn only)

Decision prompt:
- **A — Spec-first path:** Finalize decision criteria and assumption validation before any solution drafting.
- **B — Draft-first path:** Produce a rough solution outline first, then refine/validate assumptions afterward.

Tradeoff framing:
- A reduces rework and ambiguity risk but can feel slower up front.
- B increases early momentum but risks revisiting decisions if assumptions are wrong.

## Next coaching question (DECIDE)

"Choose A or B, and give your reasoning in 2-4 sentences based on your constraints and risk profile."

## Learner response (DECIDE: choice + reasoning)

- Choice: A — Spec-first
- Reasoning: Given the ambiguity in the problem and the inability to validate decisions due to environment constraints, defining clear decision criteria and validating assumptions first is essential. This reduces the risk of building an incorrect solution and ensures all subsequent steps are grounded in a stable and well-defined problem understanding.

## Instructor strengthening (DECIDE)

Review: **Strong (9.5/10)**

Stronger version:
"We choose A (Spec-first) because high ambiguity + no runtime validation makes early assumption control the highest-leverage risk reducer. By locking decision criteria first, we prevent downstream rework and keep BUILD aligned to verified constraints instead of speculative implementation."

What improved and why:
I made the tradeoff explicit (risk reduction vs speed) so the decision is auditable and easier to defend during implementation handoff.

## Next coaching question (DECIDE closeout)

"List the 3 decision criteria you will use to approve or reject any proposed BUILD approach."

## Learner response (DECIDE closeout: decision criteria)

1. Alignment with defined problem scope: The approach must strictly adhere to the problem definition, including inputs, outputs, constraints, and non-goals, without introducing unnecessary assumptions.
2. Assumption clarity and validation: All assumptions made by the approach must be explicitly stated and logically validated to avoid hidden errors, especially given the lack of runtime verification.
3. Feasibility under constraints: The approach must be implementable within the current limitations (no CLI execution, conceptual workflow) and still allow clear reasoning about correctness and behavior.

## Instructor strengthening (DECIDE: criteria quality)

Review: **Strong (9.5/10)**

Strengthened criteria (operational form):
- C1 Scope compliance: Every BUILD step maps to at least one approved requirement and no non-goal is violated.
- C2 Assumption traceability: Each assumption is tagged (`assumed/validated`), with rationale and planned validation method.
- C3 Constraint-feasible execution: The approach can be reasoned through end-to-end without runtime dependencies and includes a correctness argument.

What improved and why:
I converted your criteria into checkable gates so BUILD decisions can be approved/rejected consistently instead of subjectively.

## Next coaching question (transition to BUILD)

"Ready to start BUILD planning? If yes, describe your first implementation slice in 3-5 bullet points."

## Learner response (BUILD: first implementation slice)

- Define a clear problem specification structure (goal, inputs, outputs, constraints, non-goals, success criteria) as a reference artifact.
- Identify and document key assumptions and decision criteria to guide implementation.
- Outline the high-level solution flow (input → processing → output) without going into detailed code.
- Break the solution into smaller components/modules that can be implemented incrementally.
- Establish a basic validation approach to verify correctness conceptually before execution.

## Instructor strengthening (BUILD)

Review: **Strong (9/10)**

Stronger BUILD slice ordering:
1. Lock the reference spec and assumption log (prevents downstream drift).
2. Define component boundaries and interfaces (what each module consumes/produces).
3. Sequence one vertical slice from input to output using minimal scope.
4. Attach conceptual validation checks to that slice before expanding.
5. Expand incrementally only when slice checks pass.

What improved and why:
I added ordering and interface-first decomposition so implementation can proceed in controlled increments with lower rework risk.

## Next coaching question (BUILD)

"Which single vertical slice will you implement first, and what are its input, processing step, and output in one line each?"

## Learner response (BUILD: first vertical slice)

- Vertical slice: Problem Definition Pipeline
- Input: Raw instructions and context from `skill.md` along with environment constraints.
- Processing step: Structuring and refining the problem into a clear specification by defining goal, inputs, outputs, constraints, non-goals, and success criteria.
- Output: A finalized and well-structured problem definition document that can guide further design and implementation.

## Instructor strengthening (BUILD: slice quality)

Review: **Strong (9.5/10)**

Stronger version:
- Slice name: Spec Compiler (Context -> Structured Brief)
- Input contract: source instructions + constraint profile + prior decisions.
- Processing contract: normalize requirements, resolve ambiguity, and tag assumptions (`assumed/validated`).
- Output contract: versioned problem brief + acceptance criteria + open-questions list.

What improved and why:
I converted your slice into explicit contracts (input/process/output), which makes handoff and later verification much more reliable.

## Next coaching question (BUILD)

"What are the 3 modules inside this slice, and what does each module own?"
