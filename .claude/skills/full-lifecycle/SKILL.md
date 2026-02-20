# Full-Lifecycle Development Workflow

## Description

Complete development workflow orchestrating 8 stages with plan-driven execution and continuous documentation updates. Designed for staff engineers working with Java and Go.

**Stages:**
1. Requirements Analysis
2. Planning & Design
3. Implementation (TDD)
4. AI Review (Big Tech Style)
5. Testing & Coverage
6. Deployment
7. Documentation Update
8. Plan Sync (Close Loop)

## When to Use

- Starting any non-trivial feature (3+ steps or architectural decisions)
- When you want a structured, repeatable development process
- When you need to ensure code quality, security, and test coverage
- When documentation must stay in sync with implementation

## Invocation

```bash
/full-lifecycle create "Feature description"    # Start new feature
/full-lifecycle status                             # Check current state
/full-lifecycle next                               # Advance to next stage
/full-lifecycle stage <stage>                      # Jump to specific stage
```

## Workflow Stages

### Stage 1: Requirements Analysis

**Purpose:** Understand what to build before building it.

**Actions:**
- Parse user requirements
- Ask clarifying questions about scope
- Document functional and non-functional requirements
- Define measurable success criteria
- Identify constraints (time, technology, organizational)

**Output:** PLAN.md with Requirements section

**When to stop:**
- All success criteria are measurable
- Scope is clearly bounded
- Stakeholder questions answered or tracked

---

### Stage 2: Planning & Design

**Purpose:** Design architecture and break work into actionable tasks.

**Actions:**
- Research existing codebase patterns
- Create architecture design (ADR if significant)
- Define public APIs/contracts (Java interfaces, Go interfaces)
- Break into implementation tasks with estimates
- Set coverage target (default 80%)

**Output:** PLAN.md with Design section + Task breakdown

**When to stop:**
- Design can be implemented incrementally
- Interfaces are defined
- Tasks are small enough to complete in one session

---

### Stage 3: Implementation (TDD)

**Purpose:** Write high-quality code with confidence.

**Actions:**
- Write failing tests first (verify they fail)
- Implement minimum code to pass tests
- Refactor while keeping tests green
- Java: JUnit 5, Mockito, AssertJ
- Go: testing package, testify
- Commit when tests pass

**Output:** Code + Tests (all passing)

**When to stop:**
- All planned tests pass
- Code follows language idioms
- No compiler warnings

---

### Stage 4: AI Review (Big Tech Style)

**Purpose:** Catch issues before human review.

**Three-Pass Review:**

#### Pass 1: Functionality
- Does it meet all requirements from PLAN.md?
- Are edge cases handled?
- Is error handling complete?
- Are there TODO/FIXME without tickets?

#### Pass 2: Security (OWASP Top 10)
- Input validation (injection prevention)
- Authentication/authorization correct
- No secrets in code
- Secure defaults
- Broken access control
- Sensitive data exposure
- XML external entities
- Broken authentication
- Security misconfiguration
- XSS
- Insecure deserialization
- Insufficient logging

#### Pass 3: Code Quality
- Idiomatic Java/Go
- Formatted (gofmt, google-java-format)
- No dead code
- Performance considerations
- Maintainability

**Output:** Review report + fixed code

**When to stop:**
- All critical issues resolved
- Security checks pass
- Code is properly formatted

---

### Stage 5: Testing & Coverage

**Purpose:** Ensure comprehensive test coverage.

**Actions:**
- Run all unit tests
- Run integration tests (if present)
- Generate coverage report (Jacoco/Java, go-coverage/Go)
- Compare against target (default 80%)
- Identify uncovered code paths
- Suggest tests for gaps
- Fail if below threshold

**Output:** Test results + Coverage report

**When to stop:**
- All tests pass
- Coverage meets or exceeds target
- Critical paths are tested

---

### Stage 6: Deployment

**Purpose:** Release to production.

**Actions:**
- Build production artifacts (JAR, binary, container)
- Run smoke tests on build
- Tag release version
- Deploy to target environment

**Output:** Deployed artifacts

---

### Stage 7: Documentation Update

**Purpose:** Keep docs in sync with implementation.

**Actions:**
- Generate API documentation (JavaDoc, GoDoc)
- Update README if public API changed
- Update CHANGELOG
- Update architecture diagrams if design evolved

**Output:** Updated documentation

---

### Stage 8: Plan Sync (Close Loop)

**Purpose:** Capture learnings and update the single source of truth.

**Actions:**
- Mark all tasks complete in PLAN.md
- Document design deviations and rationale
- Capture lessons learned
- Update estimates for future reference
- Set status to 'complete'

**Output:** Finalized PLAN.md with lessons learned

---

## Plan Document Format

The PLAN.md is the single source of truth throughout the workflow:

```markdown
# Plan: [Feature Name]

## Metadata
- Created: YYYY-MM-DD
- Status: [requirements|plan|implement|review|test|deploy|docs|sync|complete]
- Current Stage: [stage name]

## 1. Requirements
### Goals
- [ ] Goal 1

### Constraints
- Constraint 1

### Success Criteria
- [ ] Criteria 1 (measurable)

## 2. Design
### Architecture
Description or link to ADR

### Key Interfaces
```java
// or Go
```

### Decisions
- Decision: [ADR-001] ...

## 3. Implementation Tasks
- [ ] Task 1 (estimated: X hours)
- [ ] Task 2 (estimated: X hours)

## 4. Test Strategy
- Coverage target: 80%
- Test types: unit, integration
- Edge cases to test:

## 5. Review Checklist
### Functionality
- [ ] Meets requirements
- [ ] Edge cases handled

### Security
- [ ] Input validated
- [ ] No secrets

### Code Quality
- [ ] Formatted
- [ ] Idiomatic

## 6. Progress Log
| Stage | Status | Date | Notes |
|-------|--------|------|-------|
| 1. Requirements | ✓ | YYYY-MM-DD | Initial requirements gathered |

## 7. Lessons Learned
-
```

---

## Workflow Orchestration Rules

### 1. Plan Mode Default
- Enter plan mode for ANY non-trivial task (3+ steps or architectural decisions)
- If something goes sideways, STOP and re-plan immediately
- Use plan mode for verification steps, not just building
- Write detailed specs upfront to reduce ambiguity

### 2. Subagent Strategy
- Use subagents liberally to keep main context window clean
- Offload research, exploration, and parallel analysis to subagents
- For complex problems, throw more compute at it via subagents
- One task per subagent for focused execution

### 3. Self-Improvement Loop
- After ANY correction from the user: update tasks/lessons.md with the pattern
- Write rules for yourself that prevent the same mistake
- Ruthlessly iterate on these lessons until mistake rate drops
- Review lessons at session start for relevant project

### 4. Verification Before Done
- Never mark a task complete without proving it works
- Diff behavior between main and your changes when relevant
- Ask yourself: "Would a staff engineer approve this?"
- Run tests, check logs, demonstrate correctness

### 5. Demand Elegance (Balanced)
- For non-trivial changes: pause and ask "is there a more elegant way?"
- If a fix feels hacky: "Knowing everything I know now, implement the elegant solution"
- Skip this for simple, obvious fixes - don't over-engineer
- Challenge your own work before presenting it

### 6. Autonomous Bug Fixing
- When given a bug report: just fix it. Don't ask for hand-holding
- Point at logs, errors, failing tests - then resolve them
- Zero context switching required from the user
- Go fix failing CI tests without being told how

---

## Task Management

**Plan First:** Write plan to tasks/todo.md with checkable items

**Verify Plan:** Check in before starting implementation

**Track Progress:** Mark items complete as you go

**Explain Changes:** High-level summary at each step

**Document Results:** Add review section to tasks/todo.md

**Capture Lessons:** Update tasks/lessons.md after corrections

---

## Core Principles

**Simplicity First:** Make every change as simple as possible. Impact minimal code.

**No Laziness:** Find root causes. No temporary fixes. Senior developer standards.

**Minimal Impact:** Changes should only touch what's necessary. Avoid introducing bugs.

---

## Language-Specific Defaults

### Java
- Test Framework: JUnit 5
- Mocking: Mockito
- Assertions: AssertJ
- Coverage: JaCoCo
- Formatter: google-java-format
- Build Tool: Maven

### Go
- Test Framework: testing package
- Assertions: testify
- Coverage: go-coverage
- Formatter: gofmt
- Build Tool: Go Modules

---

## Integration with Other Skills

This skill composes these existing skills:

- `superpowers:writing-plans` - For creating detailed implementation plans
- `superpowers:test-driven-development` - For TDD implementation
- `superpowers:requesting-code-review` - For initiating code review
- `superpowers:receiving-code-review` - For handling review feedback
- `superpowers:verification-before-completion` - For final verification

---

## Coverage Requirements

- **Default Target:** 80%
- **Fail on Drop:** Yes
- **Critical Paths:** Must have 100% coverage
- **Generated Code:** Excluded from coverage metrics

---

## Example Usage

```bash
# Start a new feature
/full-lifecycle create "Implement user authentication with JWT"

# Work through stages...
# (AI guides you through each stage)

# Check current status
/full-lifecycle status

# Skip ahead if needed
/full-lifecycle stage review

# Continue to next stage
/full-lifecycle next
```

---

## Exit Criteria

The workflow is complete when:

1. PLAN.md status is 'complete'
2. All tests pass with required coverage
3. AI review passes all three checks
4. Documentation is updated
5. Code is deployed
6. Lessons learned are captured

---

## Troubleshooting

**Stuck on a stage?**
- Use `/full-lifecycle stage <stage>` to re-run the current stage
- Check PLAN.md for detailed guidance

**Need to deviate from plan?**
- Document the deviation in PLAN.md section 7 (Lessons Learned)
- Explain why the deviation was necessary

**Coverage below target?**
- Review uncovered code paths
- Add tests for critical paths first
- Consider if some code can be simplified or removed

**Security check failed?**
- Fix security issues immediately
- Do not proceed until security checks pass
- Consult security guidelines for your organization
