# Code modernization catalog

After the build is green on the target JDK, bring the **source** up to the new
language level. This catalog is a starting point — **not a limit.** Consider all
possibilities so the result reads as genuinely modern code. Apply only what
preserves behavior and what the target JDK actually supports, and keep the test
suite green after each batch of edits.

> Two intertwined goals: (1) **remove deprecations / removed APIs** so the code
> compiles and runs cleanly on the new JDK, and (2) **adopt modern idioms** that
> make the code clearer and safer.

## 1. Remove deprecations & removed-API usage (correctness first)

- Replace APIs deprecated-for-removal and anything removed in the target JDK
  (resolve every `deprecation` and `removal` compiler warning).
- `javax.*` → `jakarta.*` where the dependency migration (Spring Boot 3+) moved
  the namespace.
- Security-manager-dependent code (deprecated for removal in recent JDKs),
  `Thread.stop`/`Runtime` legacy calls, `finalize()` → `Cleaner`/try-with-
  resources, etc.
- `new Integer(...)`/boxing ctors → `Integer.valueOf(...)`; `new Date()` heavy
  usage → `java.time`.
- Resolve **startup-log deprecation warnings** from frameworks (Spring/Hibernate
  property renames, etc.) — these count as modernization too.

## 2. Modern language idioms

### Strings & text
- Multi-line concatenated strings → **text blocks** (`"""…"""`) — Java 15+.
- Manual concatenation in loops → `String.join`, `Collectors.joining`, or
  `StringBuilder` where appropriate. Formatted strings → `String.format`/
  `formatted`.

### Streams & collections
- `.collect(Collectors.toList())` → **`.toList()`** (Java 16+, returns an
  unmodifiable list — confirm callers don't mutate it).
- `Collectors.toUnmodifiableList/Set/Map`, `Stream.toList`, `mapMulti`,
  `Stream.ofNullable`, `takeWhile`/`dropWhile` where they simplify.
- `List.of`/`Map.of`/`Set.of` immutable factories instead of
  `Arrays.asList`/manual puts.

### Pattern matching & switch
- `instanceof` + cast → **pattern matching for `instanceof`** (Java 16+).
- Old `switch` statements → **switch expressions** with arrows and exhaustive
  arms (Java 14+).
- **Pattern matching for `switch`** and **record patterns** (Java 21+) to
  destructure sealed hierarchies / records; replace verbose `if/else if` type
  ladders.

### Types & data carriers
- Immutable DTOs / value classes → **`record`** types (Java 16+).
- Closed hierarchies → **`sealed` classes/interfaces** (Java 17+) to make
  `switch` exhaustive and intent explicit.
- **`var`** for local variables where the RHS already makes the type obvious
  (don't overuse where it hurts readability).

### Optional, null & misc
- Nested null checks → `Optional` chains (`map`/`flatMap`/`or`/`ifPresentOrElse`)
  where it reads better — not as a field type.
- `Objects.requireNonNullElse`, `Objects.requireNonNull(msg)` for boundary
  validation.
- Enhanced `NullPointerException` messages are on by default on modern JDKs — no
  code change, but stop hand-rolling "which thing was null" plumbing.

### Concurrency (only if it genuinely fits)
- On Java 21+, consider **virtual threads** for blocking I/O fan-out and
  `StructuredTaskScope` for structured concurrency — but only where the workload
  matches; don't rewrite working thread pools speculatively.

## 3. How to apply safely

- Modernize in **small, reviewable batches by category**, running tests after
  each batch.
- Prefer **semantics-preserving** rewrites; flag anything that changes behavior
  (e.g. `toList()` immutability) for review.
- Lean on IDE/inspection tooling and OpenRewrite recipes where available
  (`org.openrewrite.java.migrate.UpgradeToJava21`, Spring Boot migration
  recipes) to do bulk, mechanical transforms — then review the diff.
- Keep modernization commits **separate** from the dependency/version commits so
  the PR is easy to review and bisect.

## 4. Track it for the final report

Count modernization edits **by category** (text blocks, `toList()`, switch
expressions, records, pattern matching, deprecations removed, warnings cleared,
…) so they can go into the Phase 4 statistics.
