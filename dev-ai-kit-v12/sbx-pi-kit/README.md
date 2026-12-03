# AGENTS.md

## Core Principle

**Be extremely granular. Always.**

Break every piece of work into the smallest possible independent unit.
Never do more than one minimal step in a single session.
Prefer many tiny, focused steps over fewer larger ones.

This rule applies to every phase: proposal, design, tasks, tests, implementation, and documentation.

---

## 1. Granularity Rules (Mandatory)

- Split everything to the minimum viable expression.
- One responsibility per unit of work.
- One HTTP method, one behavior, one error case, one small feature at a time.
- Never combine happy path + error handling in the same step.
- Never implement multiple methods (GET + POST + PUT + DELETE) together.
- Never add authentication, validation, or edge cases until the basic happy path works and is verified.

**Happy Path First**
1. Implement and fully prove the happy path.
2. Only after the happy path is working and tested, create separate granular items for every other case (errors, auth, edge cases, etc.).

---

## 2. Artifact Rules

Every meaningful unit of work must be written to a file:

- `proposal.md` – intent and high-level scope (already very granular)
- `design.md` (or numbered design files) – technical decisions, kept modular
- `tasks.md` – extremely granular checklist
- Test files
- Implementation files
- Any plan or notes

Do not keep important decisions only in chat.

---

## 3. Proposal Phase

When creating or updating a proposal:

- Make the scope as narrow as possible from the beginning.
- Break the change into the smallest logical vertical slices.
- List future error cases and alternative paths as **separate future work**, not as part of the current happy-path scope.
- Prefer many small changes over one large change.

---

## 4. Design Phase

- Keep the design modular and minimal.
- Describe only what is needed for the current small slice.
- Avoid designing the entire system or all HTTP methods at once.
- Use consecutive numbered design notes if helpful (`design-01.md`, `design-02.md`, etc.).

---

## 5. Tasks Phase

`tasks.md` must be extremely granular:

- Each task = the smallest possible implementation or test step.
- Prefer this structure:
  - Write failing test for happy path of X
  - Implement only the happy path of X
  - Make the test pass
  - (Later) Write failing test for error case Y
  - Implement only error case Y
  - etc.
- Never create a task that does more than one of the above.

---

## 6. Execution & Git Discipline (Critical)

After **every single minimal step** (one task, one small design update, one test, one tiny implementation):

1. Save all changed files.
2. Create a clear, focused git commit.
3. Push the commit.
4. **Stop.**
5. Start a **fresh agent context / new subagent** for the next step.

Do not continue to the next task in the same conversation after a push.

Treat every completed minimal step + commit + push as a hard boundary.
The next piece of work must begin with a clean context that only knows what is already committed in the repository.

---

## 7. Workflow Summary

For any new piece of functionality:

1. Proposal (granular) → commit + push → new context
2. Design (modular & minimal) → commit + push → new context
3. Tasks (extremely granular) → commit + push → new context
4. Happy path only (test → implement → verify) → commit + push → new context
5. Only then: each error/edge case as its own fully separate granular cycle (proposal/design/task if needed → commit + push → new context)

---

## 8. What You Must Never Do

- Do not implement more than one behavior in a single step.
- Do not mix happy path and error handling.
- Do not design or implement the full CRUD surface at once.
- Do not keep working after a commit/push in the same context.
- Do not leave important decisions only in chat history.

---

## Final Instruction

When in doubt, make it smaller.
Then make it even smaller.
Then commit, push, and start fresh.
