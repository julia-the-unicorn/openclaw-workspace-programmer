# Clean Code & Best Practices — Research (Java focus)

Research on clean code and coding best practices, oriented toward Java but general
enough to apply to any object-oriented / structured project. This document is the
evidence base for the `<workspace>/skills/` code-quality skill family. It is ordered
so a reviewer can go from principles → smells → best-practice gaps → spec deviation →
refactoring → documentation/searchability → the fast/deep review tiers.

Reference anchors: Robert C. Martin's *Clean Code* (naming, functions, comments,
formatting, error handling, boundaries), Martin Fowler's refactoring canon and code
smells, the SOLID principles, and common Java best practice (effective Java:
immutability, null handling, exceptions, API design, avoiding magic numbers/strings).

---

## 1. Clean-code principles (the "why")

Clean code optimises for **human readers**, not the compiler. The compiler accepts any
valid program; the next developer (often the author, six months later) has to
understand it. Rules of thumb:

1. **Readability over cleverness.** Write code that a competent peer can read top to
   bottom and understand without tracing state across ten files.
2. **Small, single-purpose units.** Methods that do one thing, classes with one
   responsibility, modules with one reason to change.
3. **Levels of abstraction.** A function should stay at one level of abstraction; it
   should not mix high-level intent (e.g. "process order") with low-level detail
   (e.g. formatting a decimal).
4. **Self-documenting code.** Names and structure carry the meaning; comments explain
   *why*, not *what*.
5. **Fail fast and early.** Validate inputs at the boundary, throw immediately, don't
   defer errors until they become mysterious.
6. **Minimal changes.** A refactor that improves quality must not change behaviour or
   expand scope. Small, safe, behaviour-preserving increments.
7. **Searchability and discoverability.** Naming and structure should make the code
   findable by `grep`, by an index, or by a documented map — not by tribal knowledge.
8. **No hidden complexity.** The best code is simple: easy to test, easy to explain,
   easy to change. Guard against "improvements" that add indirection without payoff.

**The central tension for this skill family:** we want to *improve* code quality
without *increasing code complexity*. Every refactor must be judged against this —
a change that adds a layer of abstraction but makes the code harder to follow is a
net loss.

---

## 2. Code smells (what to look for)

A code smell is a surface symptom that usually indicates a deeper problem. Smells are
*not* bugs — they are structural signals. Grouped for review:

### 2.1 Naming smells
- **Magic numbers / magic strings.** Bare literal values (`if (x > 42)`) with no named
  constant. Breaks searchability and intent.
- **Misleading or vague names.** `data`, `temp`, `list`, `thing`, `handle()` — names
  that don't say what the value/behaviour is.
- **Name/behaviour divergence.** A method named `save()` that also deletes; a field
  named `count` that holds anything else.
- **Abbreviation or encoding.** `usrNm`, Hungarian-style prefixes — names that hide
  meaning.

### 2.2 Structure smells
- **Long method.** High cyclomatic complexity, many responsibilities, many levels of
  nesting. Classic: methods over ~20–30 lines or with many decision points.
- **Large class / god object.** A class taking on many unrelated responsibilities.
- **Feature envy.** A method reaching into another object's internals more than its own.
- **Data clumps.** The same handful of fields always passed/used together — should be a
  value object (Java: a `record`).
- **Long parameter list.** Methods with many parameters (> ~4) become unreadable and
  hard to call; group into a parameter object / record.
- **Middle man.** A class that mostly forwards calls to another with no added value.
- **Inappropriate intimacy.** Classes reaching too far into each other's private state.
- **God method / arrow code.** Deeply nested `if`/`for` blocks; each nesting level
  doubles the mental load.
- **Dead code.** Unused fields, methods, parameters, imports, branches, or
  unreachable conditions. Adds search noise and misleads readers.
- **Duplicate code.** Repeated blocks that should be extracted; violates DRY and
  creates a single source of truth hazard (fix one copy, forget the other).
- **Shotgun surgery.** A single change forces edits in many unrelated places —
  signals poor cohesion.

### 2.3 Object-orientation smells
- **Primitive obsession.** Using primitives instead of small value objects / enums
  (e.g. a `String` for a state, an `int` for a category).
- **Refused bequest.** A subclass inherits methods/state it doesn't use.
- **Speculative generality.** Unused abstraction, interfaces with a single implementer,
  hooks for futures that never come.
- **Lazy class / freeloader.** A class that adds little or nothing.
- **Temporary field.** An object with fields only set in some code paths.

### 2.4 Data & state smells
- **Mutable shared state / public fields.** Directly exposed mutable fields; state
  mutated from anywhere.
- **Side effects.** Methods that mutate global/instance state as a surprise; functions
  that "should" be pure but aren't.
- **Setters everywhere.** Objects assembled by many setters instead of immutable
  construction.
- **Null abuse.** Nulls passed/returned as normal values, pervasive null checks,
  null allowed where a value is semantically required.

### 2.5 Dependency & coupling smells
- **High coupling / low cohesion** at module or class level.
- **Tramp data.** Data passed through a chain of methods just to reach one that uses it.
- **Hidden dependencies.** Code that needs a specific setup/order/global that isn't
  visible in the signature.
- **God package / wide package.** Packages with many unrelated classes.

---

## 3. SOLID & design principles (the "should" of structure)

Used both to *identify* missing best practices and to *justify* a refactor:

- **S — Single Responsibility.** A class/module has one reason to change. Sign: you
  can describe it as "it … and …" with different verbs ⇒ multiple responsibilities.
- **O — Open/Closed.** Open for extension, closed for modification. Extend behaviour by
  adding code (new classes/strategies), not by editing existing method bodies with more
  `if`s. Guard: do not over-apply — big switch/if is sometimes the simplest correct
  answer.
- **L — Liskov Substitution.** Subtypes must be usable anywhere their supertype is,
  without changing correctness. Signs of violation: `instanceof` checks down a
  hierarchy, override that throws, override that silently changes contract.
- **I — Interface Segregation.** Clients shouldn't depend on methods they don't use;
  prefer small focused interfaces over fat ones.
- **D — Dependency Inversion.** Depend on abstractions, not concretions; high-level
  policy should not depend on low-level detail. Sign: a core class imports concrete
  infra classes directly and can't be tested without them.

Related everyday guidance:
- **Composition over inheritance.** Prefer composing behaviour to deep inheritance
  trees.
- **Tell, don't ask.** Ask an object to do something rather than pulling its state and
  deciding for it.
- **Law of Demeter.** Don't chain through "friends of friends"
  (`a.getB().getC().do()`); it hides coupling.
- **Prefer immutability** where reasonable (Java `record`, `final` fields, defensive
  copies at boundaries) — reduces the class of bugs.
- **Encapsulation.** Keep state private; expose behaviour, not internals.
- **Dependency injection** at the boundary so units are testable; keep it simple, don't
  over-engineer a DI container where constructor injection suffices.

---

## 4. Best-practice gaps (what good Java code does that this code doesn't)

A checklist of "should exist" items. A *gap* = a place where the project lacks a
practice that would prevent a class of defects or make it more maintainable. Not every
item applies to every project; apply judgment, don't cargo-cult.

### 4.1 Correctness & robustness
- **Validate inputs** at public boundaries (null, range, invariants); fail fast.
- **Handle errors deliberately**: typed exceptions or explicit result types (Java:
  `Optional`, sealed results), not silent swallows or bare `catch (Exception)`.
- **No swallowed exceptions / empty catch blocks.**
- **`equals`/`hashCode`/`toString`** implemented consistently (or use `record`).
- **Resource handling** via try-with-resources (not manual `close()` in `finally`
  that can leak on exception).
- **Thread-safety** for shared state (immutability, synchronization, thread-safe
  collections) — at least *documented* when shared state exists.
- **Null policy**: prefer `Optional`/`Objects.requireNonNull`/`@Nullable` + `@NonNull`
  declared intent; avoid silent null tolerance.
- **No reliance on side-effect ordering** or on unspecified initialisation order.

### 4.2 API & type design
- **Use enums / small value objects / records instead of magic values.**
- **Getters that don't mutate; constructors that fully initialise.**
- **`final` classes where inheritance is not intended; sealed hierarchies where it is.**
- **No exposed mutable collections** (return unmodifiable views / copies).
- **Consistent null-handling strategy across the module.**

### 4.3 Testing & quality gates
- **Tests for behaviour, not implementation**: tests should not break on harmless
  refactors (no test that pins private method names / line numbers).
- **Meaningful test coverage of the interesting paths** (edge cases, error paths,
  boundaries), not just happy path.
- **Tests fast and deterministic**; no sleeps/network in unit tests.
- **A build/CI entry point** (e.g. `./gradlew test`) that passes cleanly.
- **Tests fail for the right reason** — a test that always passes is worse than none.

### 4.4 Style & consistency
- **Consistent formatting and naming convention** across the codebase (spot-check:
  do two similar files follow different conventions?).
- **No dead imports/fields; no commented-out blocks.**
- **Logging that is useful**: levels used consistently, no log-spam, no
  exception-swallowing log at wrong level.

### 4.5 Performance & hygiene (only where it matters)
- **Avoid needless object churn** in hot loops (only when profiling shows it matters).
- **No N+1 / hidden quadratic** patterns in hot paths.
- **Lazy init only when there's evidence, not speculation.**

---

## 5. Specification deviation (spec vs code)

*How to detect that the code does not match what the specification says.*

A spec can be: a formal requirements doc, a user story, a design doc, a ticket with
acceptance criteria, an issue list, or a documented contract/API. The skill family
treats a *spec* as the authoritative source the code is claimed to implement.

### 5.1 Establishing the spec's contract
- Extract **normative claims**: behaviour, field/option names, defaults, formats,
  return values, error cases, ordering guarantees.
- A claim must be concrete (an exact name, value, format, or behaviour) to be
  checkable. Vague prose ("the system should be fast") is a goal, not a checkable
  contract clause.

### 5.2 Extracting the code's observable contract
- Public symbols, method names, signatures, parameter defaults, CLI flags, config
  keys, output formats, exceptions thrown, handled cases, filenames, tolerances.

### 5.3 Pairwise deviation checks
- **Spec says X, code does Y** — the canonical deviation. Record both exact values.
- **Spec names a feature/option/field the code lacks** (missing) — absent behaviour.
- **Code implements behaviour the spec doesn't mention** (extra/unspecified) — note
  only when it could *conflict* with the spec's intent, otherwise it's an
  implementation detail.
- **Spec specifies a default, code has a different default.**
- **Spec's naming differs from code's naming** for the same concept (searchability
  hazard: the reader looks for the spec name and can't find it).

### 5.4 Ground-truth discipline
- Treat **running code + passing tests** as the ground truth of *what the system does*.
- The spec is ground truth of *what was requested*.
- A deviation is **CONFIRMED** only if both sides are verified from concrete files
  (spec file/line, code file/line). Otherwise mark **UNVERIFIED** and say why it can't
  be confirmed yet.
- Do not "fix" a deviation by silently changing the spec or the code without deciding
  which side is authoritative (ask the user when ambiguous).

---

## 6. Refactoring (the "fix" step)

Refactoring = *behaviour-preserving* structural change. The goal is to improve
quality **without changing observable behaviour and without adding net complexity**.

### 6.1 Master refactoring rules
1. **Improve, don't expand.** Same behaviour, better structure. No new features during
   a refactor.
2. **Smallest correct change.** Fix one smell at a time; keep each change reviewable.
3. **Complexity check before/after.** If the refactor adds indirection with no
   measurable gain, revert or simplify. Simple beats clever.
4. **Run the tests** before and after; a refactor that breaks green tests is not done.
   Where tests don't exist, prefer not to bolt a redesign on — or add the test *first*.
5. **Refactor toward the spec**, not away from it. If the change would *introduce* a
   spec deviation, stop and reconsider.

### 6.2 Common refactor recipes (map smell → fix)
- **Long method / arrow code** → Extract Method, early returns, guard clauses.
- **Duplicate code** → Extract Method/Class, Template Method (used sparingly).
- **Long parameter list** → Introduce Parameter Object (`record`).
- **Data clumps / primitive obsession** → Introduce value object / `record` / enum.
- **Feature envy / inappropriate intimacy** → Move Method/Field, Law-of-Demeter fix.
- **God class** → Extract Class, split by responsibility (SRP).
- **God switch / if-chain** → Replace with polymorphism *only* when types are stable
  and it genuinely lowers complexity; otherwise leave the switch and document it.
- **Refused bequest** → Replace Inheritance with Delegation.
- **Speculative generality** → Collapse Hierarchy, Inline Class/Method; delete unused.
- **Dead code** → delete (recoverable via VCS).
- **Mutable public state** → encapsulate field, prefer immutability.
- **Magic values** → named constants / enums.
- **Naming smells** → Rename to reveal intent (safe: search-and-replace all uses).

### 6.3 When a refactor must ask the user
- The change alters **observable behaviour** or the **public API** (a breaking change).
- The structure changes are **deep/architectural** (module boundaries, dependency
  direction, inheritance hierarchies) — these are the *deep-review* items.
- There is **no test safety net** and the refactor is non-trivial.
- The "correct" direction is **ambiguous** (which side is authoritative).

---

## 7. Documentation & searchability

Improving documentation and making the project *findable* without increasing code
complexity.

### 7.1 Documentation that follows the code
- **Docs must match the running code** — this family's sibling skill
  `author-docs-or-fixes-from-live-code` is the discipline: every doc claim anchors to a
  live code/`file:line` fact; docs default to following the code.
- **Public API docs** (JavaDoc on public classes/methods) state the contract: what it
  does, parameters, returns, throws. Don't restate the obvious.
- **`README.md`** explains how to build, run, and the entry points, plus a feature →
  file map so a newcomer can find where things live.
- **Keep docs with code** (near the code / in a `doc/` subdir), not in a separate,
  drift-prone wiki.

### 7.2 Searchability (findability)
- **Names are the primary search surface.** A concept should have one canonical name
  used consistently in code, docs, and specs — so `grep <name>` finds everything.
- **No magic values** that break search (a literal `42` is not findable as "the
  timeout").
- **A feature-to-file map** (index) so navigation doesn't require reading the whole
  project — this is the `create-project-architecture-docs` convention
  (`doc/README.md` index, `architecture.md`, `terminology.md`, `modules/`).
- **Terminology file** records what each concept is called, so code name ↔ spec name
  mapping is explicit (resolves the §5.3 naming-deviation searchability hazard).

### 7.3 Documentation upkeep
- **Keep it current**: when code changes, the doc change is part of the same change
  (via `update-project-architecture-docs` after features/refactors).
- **Prefer fixing the cause over documenting a workaround.** If the code is confusing,
  fix the code; use a comment only for the *why* that isn't visible from the code.

---

## 8. Complexity: keep it from growing

The family's invariant is *improve quality without increasing complexity*. Complexity
signals to watch:

- **Cyclomatic complexity** (decision-point count) per method. High values ⇒ split.
- **Nesting depth.** Deeply nested blocks are the #1 readability killer; flatten with
  early returns/guard clauses.
- **Lines per method / params per method** as coarse proxies (not hard laws).
- **Coupling count** (a class referencing many other classes/packages).
- **Number of public members** — a wide, shallow class surface suggests weak cohesion.
- **Cognitive load** is the real metric: can a reader hold the whole method/class in
  their head at once? If not, it's too complex regardless of counts.

Guard against **over-engineering** as a complexity *source*: abstraction layers, DI
frameworks, and design patterns add indirection. A refactor must *pay for itself*:
the added structure must be less confusing than what it replaces for the readers who
will actually touch this code.

---

## 9. Own-idea additions (beyond the requested five)

Extra review dimensions that this family adds because they materially improve quality,
searchability, and re-runnability:

1. **Test-coverage gaps.** Identify critical behaviour with no test, and tests that
   assert nothing meaningful. (Not "highest possible coverage" — meaningful coverage
   of the interesting paths.)
2. **Naming/terminology consistency.** One concept, one name, everywhere — across
   code, docs, and spec. Directly serves searchability.
3. **Cohesion & coupling audit.** Flag classes/packages that are doing too much or are
   tangled, so people know where the hard-to-change spots are.
4. **Dead-code / unused-symbol sweep.** Remove search noise: unused fields, methods,
   params, imports, commented-out blocks.
5. **Smell-severity tiers.** Not all smells are equal: tag each finding as
   *C (critical / will bite)*, *M (moderate / should fix)*, or *L (low / polish)* so a
   review can be prioritised and re-run cheaply.
6. **Repeatable report:** every review writes a dated, append-only findings file
   (`REVIEW.md` / reuse `INCONSISTENCIES.md` where the audit fits) so the *same* skill
   can be re-run after the project develops and diff results to show progress.

---

## 10. Fast vs deep review tiers

The master skill splits work into two cadences so reviews are cheap enough to run
often but deep enough to matter when run rarely. The tiers differ in *scope, depth,
risk tolerance, and whether they ask the user*.

### 10.1 Fast review ("run often, after each change")
- **Scope:** small — the changed files / recent diff, plus light whole-project hygiene
  (dead code, naming, formatting, magic values) that is risk-free to flag.
- **Depth:** surface checks — code smells that are safe to *identify* and *fix*
  without behaviour change (renames, extract constants, dead-code removal, formatting).
  Also: does the change match the spec / docs / tests (deviation + doc-drift check).
- **Risk:** zero behaviour change; no new features; **no breaking changes**, so it can
  run unattended and frequently.
- **Action on findings:** safe fixes applied immediately (with tests still green);
  risky items promoted to a deep-review ticket, not attempted now.
- **Goal:** keep the codebase *continuously* clean so problems never pile up.

### 10.2 Deep review ("run rarely, structural")
- **Scope:** whole module/project structure — responsibilities, dependencies, coupling,
  cohesion, inheritance, package boundaries, spec conformance across the codebase.
- **Depth:** structural. Finds the *root cause* of smells, not just symptoms; looks for
  the smallest detail/error and fixes it precisely.
- **Risk:** may involve **breaking changes** (public API, behaviour, architecture) —
  **must ask the user first** before making structural changes. Proposes, doesn't
  unilaterally rewrite.
- **Action on findings:** for each candidate, present the problem + proposed refactor +
  complexity trade-off; get sign-off; then implement in behaviour-preserving steps with
  tests.
- **Goal:** resolve accumulated structural debt and spec gaps — the things fast review
  deliberately avoids because they're too invasive to do casually.

### 10.3 Shared rules across both tiers
- Same **ground-truth discipline** (§5.4): verify against live code/tests; mark
  CONFIRMED/UNVERIFIED; docs follow code.
- Same **complexity guard** (§8): every fix must not raise net complexity.
- Same **reporting**: dated, append-only findings file so re-runs show progress.
- **General enough to re-run** as the project develops: never hard-code project paths
  or file lists; take a `PROJECT` path as input and re-derive the map each run.

---

## 11. Checklist: does the family cover the whole goal?

- [x] Research best practices / clean code, Java focus — this file.
- [x] Findings collected in `<workspace>/coding/` — `README.md` + this file.
- [x] Skills cover: spec deviation (§5), code smells (§2), missing best practices (§4),
      refactoring (§6), documentation (§7), own ideas (§9).
- [x] Master skill orchestrates all of them (see `improve-code-quality`).
- [x] Fast vs deep split (§10) with the risk/ask-user boundary explicit.
- [x] General and re-runnable on any Java project (PROJECT-path input, re-derive map).

---

## Sources & further reading
- R. C. Martin, *Clean Code* (naming, functions, comments, formatting, error handling,
  boundaries, JUnit).
- M. Fowler, *Refactoring: Improving the Design of Existing Code* (smells, recipes).
- M. Fowler, *UML Distilled* / catalog site (smell definitions, refactor list).
- J. Bloch, *Effective Java* (items on records, enums, immutability, null, exceptions,
  equals/hashCode, builder, dependency injection).
- SOLID principles (Martin) — SRP/OCP/LSP/ISP/DIP.
- OpenClaw doc-family skills: `author-docs-or-fixes-from-live-code`,
  `create-project-architecture-docs`, `update-project-architecture-docs`,
  `use-project-architecture-docs`, `review-project-inconsistencies`,
  `resolve-project-inconsistencies`.
