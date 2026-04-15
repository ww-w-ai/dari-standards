# 6 Principles for Question Generation

## WHY

Unstructured questions produce ambiguous, non-actionable answers. Without systematic questioning principles, analysis stays at the surface and misses root causes, hidden assumptions, and unexplored alternatives.

## SOURCE

| Evidence ID | Evidence | Type | Source |
|-------------|----------|------|--------|
| E-IS-016 | MECE classification framework | INDUSTRY_STD | McKinsey & Company |
| E-IS-017 | Jobs-to-be-Done framework | INDUSTRY_STD | Clayton Christensen, Competing Against Luck (2016) |
| E-IS-018 | 5 Whys root cause analysis | INDUSTRY_STD | Taiichi Ohno, Toyota Production System |
| E-IS-019 | Socratic method | INDUSTRY_STD | Classical philosophy, adapted to modern analysis |

## Scope

Any skill or workflow that uses AskUserQuestion or conducts structured analysis.

---

## 1. Stepwise Refinement

**Principle**: Break complex problems into smaller units one step at a time, reducing each step to a manageable size.

### Application

- Follow **abstract-to-concrete** order
- First question: "What is the one core problem this project is trying to solve?"
- Follow-up question: pick the least clear part of the previous answer and refine further
- At the end of each step, verify the answer is concrete enough to be actionable

### Example Question Flow

```
Level 0: "Why does this project exist?"
Level 1: "To achieve that purpose, what core experience must be delivered to the user?"
Level 2: "To implement that core experience, what data flow is required?"
Level 3: "What failure or exception scenarios could arise in that data flow?"
```

### Notes

- Do not skip more than 2 levels at once
- If the answer at the previous level is still ambiguous, ask again at the same level
- If the user says "not sure", offer 2-3 options and proceed

## 2. MECE (Mutually Exclusive, Collectively Exhaustive)

**Principle**: Organize the classification so categories do not overlap (ME) and together cover the whole (CE).

### Application

- Verify MECE every time you classify features, user segments, risks, etc.
- Self-check after classification: "Is there anything that does not fit any of these categories?"
- Self-check after classification: "Does something in A also belong to B?"

### Question Pattern

```
"I classified [X] as follows:
 A: ...
 B: ...
 C: ...
Is any category missing? (CE check)
Is there overlap between A and B? (ME check)"
```

### MECE Verification Checklist

| Check | Question |
|-------|----------|
| ME (no overlap) | "Could something in A simultaneously belong to B?" |
| CE (no gap) | "Is there anything that does not belong to A, B, or C?" |
| Appropriate granularity | "Are there between 3-7 categories?" (Miller's law) |

### Notes

- Do not let the pursuit of perfect MECE stall the analysis
- If MECE is ~80%, proceed and fill gaps in a subsequent phase
- MECE is a tool, not a goal

## 3. 5 Whys (Root Cause Tracing)

**Principle**: Repeat "why?" to dig past surface symptoms to the root cause.

### Application

- Ask "why?" up to 5 times for the problem the user presents
- Stop if each "why?" yields a verifiable fact; keep digging if it yields speculation
- Once the root cause is revealed, adopt it as the project's core problem definition

### Example Question Flow

```
Problem: "Customer churn is high"
  Why 1: "Why do they churn?" -> "The onboarding process is too complex"
  Why 2: "Why is it complex?" -> "There are 12 setup items"
  Why 3: "Why 12?" -> "All users are forced through the same setup flow"
  Why 4: "Why is it forced?" -> "There is no branching logic by user type"
  Why 5: "Why is there no branching?" -> "User-type classification criteria have never been defined"

Root cause: Absence of a user-type classification system
```

### Notes

- 5+ consecutive "why?" tires the user. Provide an interim summary at the 3rd iteration
- If the answer reaches a generic cause like "lack of resources", further decomposition is meaningless -- stop
- If the root cause is out of project scope, record it and redefine the problem within an addressable range

## 4. Jobs-to-be-Done (User Task Framework)

**Principle**: Define problems and solutions around the job a user "hires" the product to accomplish. Focus on the goal the user wants to achieve, not product features.

### Application

- Before feature lists, first define "the task the user wants to accomplish with this product"
- Classify the task into functional, emotional, and social jobs
- For each job, identify current solutions (existing alternatives) and pain points

### Question Pattern

```
"When a user wants to accomplish [task] in [situation],
  - what method do they currently use?
  - what is their biggest frustration with that method?
  - how does our product solve that task better?"
```

### Job Definition Template

```
When [situation/context],
I want to [motivation/task],
so that I can get [expected outcome].

Example:
When organizing action items after a team meeting,
I want to automatically extract to-dos from the meeting content,
so that I can get straight to execution without manual organization time.
```

### Notes

- Focus on excavating the hidden job behind a user's feature request ("I want this feature")
- Identify cases where one feature fulfills multiple jobs
- Cross-analyze job importance with current satisfaction to find opportunity areas

## 5. Constraints First

**Principle**: First confirm the solvable scope, then design the best approach within it. Drawing an ideal solution without constraints produces infeasible plans.

### Application

- Before brainstorming ideas, first confirm constraints (time, budget, technology, personnel, regulation)
- Classify identified constraints into Hard (absolutely immovable) and Soft (conditionally relaxable)
- Explore solutions within Hard constraints; evaluate cost/benefit when relaxing Soft constraints

### Question Pattern

```
"What are the absolutely immovable constraints on this project?"
  -> Budget: [amount], schedule: [deadline], tech: [required stack], regulation: [applicable laws]

"Which of these can be relaxed with additional resources?"
  -> Schedule can be shortened by 2 weeks with additional headcount

"What is the best possible scope within these constraints?"
  -> MVP includes only features A and B; C deferred to v1.1
```

### Constraint Classification Template

| Constraint | Type | Detail | Relaxable |
|------------|------|--------|:---------:|
| Budget | Hard | 50M KRW cap | No |
| Schedule | Soft | 3-month target | Yes, with added headcount |
| Tech | Hard | Must keep existing Python stack | No |
| Regulation | Hard | Privacy Act/GDPR compliance required | No |

### Notes

- Finding constraints late forces discarding completed designs. Confirm constraints first
- Be skeptical of "no constraints" answers. At minimum, time and money are always constraints
- Interpreting constraints too narrowly blocks innovation. The Hard/Soft distinction is key

## 6. Socratic Method

**Principle**: Systematically place 6 question types to reveal hidden assumptions and ensure depth of thinking.

### 6 Question Types

| Type | Purpose | Example |
|------|---------|---------|
| Clarification | Pinpoint exact meaning | "You said X -- what specific situation does this refer to?" |
| Assumption probing | Uncover hidden premises | "This approach assumes [Y]. What happens if that assumption is wrong?" |
| Evidence questioning | Verify evidence and reasoning | "What data supports the judgment that this market is large enough?" |
| Perspective shifting | Apply different viewpoints | "If a competitor's PM evaluated our product, what weaknesses would they point out?" |
| Consequence exploration | Trace ripple effects | "How will this decision affect operating costs 6 months from now?" |
| Meta-questioning | Check the questions themselves | "Is there a perspective we have been overlooking in this discussion?" |

### Question Type Distribution per Phase

| Phase | Primary Question Types | Rationale |
|-------|------------------------|-----------|
| Phase 1 (idea parsing) | Clarification + assumption probing | Stage for revealing the idea's outline and hidden premises |
| Phase 2 (research) | Evidence questioning + perspective shifting | Verifies reliability of collected information and applies multiple interpretations |
| Phase 3 (C-Suite) | All 6 types | Balanced exploration across 10 perspectives to prevent bias |
| Phase 4 (YAGNI) | Consequence exploration + meta-questioning | Evaluates long-term impact of including/excluding features and checks for gaps |

### Notes

- Do not tire the user with a barrage of consecutive questions. Present only 1-2 questions per turn
- Generate the next question only after receiving an answer. Do not dump the full question list at once
- Delegate 5+ consecutive "why?" to the 5 Whys principle; here, balance the 6 question types

## DEPENDS

None

## Exceptions

Not applicable to methodology rules
