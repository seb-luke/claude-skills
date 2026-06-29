# Java LTS reference

> ⚠️ **Versions and dates drift.** This file is an anchor, not the source of
> truth. When the skill runs, **verify the current latest LTS and EoL dates**
> (`WebSearch`/`WebFetch` if available, vendor roadmaps, or your own up-to-date
> knowledge) before presenting options to the user.

## The LTS model

- Since Java 9, the JDK ships a **feature release every 6 months**.
- An **LTS (Long-Term Support)** release is designated every **2 years**.
- LTS line: **8 → 11 → 17 → 21 → 25 → 29 → …**
- Non-LTS feature releases (18, 19, 20, 22, 23, 24, …) get only ~6 months of
  updates — fine for experiments, **not** for a long-lived service. Default to
  an LTS unless the user explicitly insists otherwise.

## Version anchors (as of a 2025–2027 timeframe — re-verify!)

| Version | Type | GA | Notes on vendor support |
|--------:|------|----|-------------------------|
| 8  | LTS | 2014 | Legacy; extended/paid support only. Avoid as a target. |
| 11 | LTS | 2018 | Older baseline; many vendors winding down free updates. |
| 17 | LTS | 2021-09 | Still vendor-supported (Oracle premier ~2026, extended later; Temurin/Corretto/Azul longer). Conservative target. |
| 21 | LTS | 2023-09 | Widely adopted; supported well into the 2030s. |
| 25 | LTS | 2025-09 | **Latest LTS** in this window; longest runway. Recommended default. |
| 29 | LTS | 2027-09 (planned) | Next LTS — only if GA when the skill runs. |

**Picking the three options to show the user:** the latest GA LTS (recommended)
+ the two LTS releases below it, provided each is still **pre-EoL with at least
one major vendor** (Oracle, Eclipse Temurin/Adoptium, Amazon Corretto, Azul
Zulu, Microsoft, BellSoft Liberica, Red Hat). Drop an option down the list if it
has fully reached EoL everywhere, and pull the next LTS up.

## Spring Boot ↔ JDK compatibility (verify exact patch lines)

**Guiding rule:** don't hard-code a Spring line. Pick the **latest GA Spring Boot
release whose baseline officially supports the chosen JDK** — not an older line
that merely happens to run on it. A new LTS JDK usually arrives alongside (or
just before) a new Spring generation; reach for the current one.

Spring generations (re-verify the exact GA/patch versions at run time):

| Spring Boot | Spring Framework | Java baseline | Namespace / era | Notes |
|------------:|------------------|--------------:|-----------------|-------|
| 2.7.x | 5.3.x | Java 8–17 | `javax.*` | Legacy; EoL/commercial-only. Migration *source*, not a target. |
| 3.x (e.g. 3.3 / 3.4 / 3.5) | 6.x | **Java 17+** | `jakarta.*` | Adds newer JDK support each minor (3.5 reaches Java 24/25). Good for Java 17/21. |
| **4.0.x** | **7.0.x** | **Java 17+** | `jakarta.*` | Current generation; built for Java 21/25 (JSpecify null-safety, API versioning, etc.). Preferred for **Java 25**, also fine on 17/21. |

So, depending on the chosen JDK:

- **Java 25** → target the newest GA generation (Spring Boot **4.0.x** /
  Framework 7.x). Don't migrate onto an about-to-be-superseded 3.x line if 4.x is
  GA and supports it.
- **Java 21** → either the latest 3.x **or** 4.0.x is valid; prefer the newest GA
  unless the project has a reason to stay on 3.x.
- **Java 17** → 3.x or 4.0.x (both baseline Java 17).

Two distinct, large workstreams can hide inside "upgrade Spring":

- **2.x → 3.x:** the **`javax.*` → `jakarta.*`** namespace flip, config-property
  renames, and removed/relocated APIs. A first-class workstream, not a bump.
- **3.x → 4.x:** Framework 6 → 7 (e.g. JSpecify null-safety annotations, RestClient
  /HTTP-interface changes, API versioning, dropped deprecations). Smaller than the
  jakarta flip but still review the Spring Boot 4 migration guide.

When the jump crosses **both** (e.g. Spring Boot 2.7 on Java 11 → Spring Boot 4
on Java 25), plan and ideally sequence the two flips rather than doing everything
in one undifferentiated change.

## Spring Cloud ↔ Spring Boot (the other half of the version equation)

In most enterprise services **Spring Cloud is a core dependency** (config,
discovery/Eureka, gateway, OpenFeign, resilience, stream, sleuth/micrometer
tracing, etc.). It is **not** versioned like Spring Boot — it ships as a
**release train** with its own calendar-style id (`2023.0.x`, `2024.0.x`,
`2025.0.x`, …, historically also code names), and **each train is locked to a
specific Spring Boot line**. Mismatching them is one of the most common upgrade
failures, because Spring Cloud pulls in and overrides large swathes of the
transitive graph.

**Rules:**

- Manage it through the **`org.springframework.cloud:spring-cloud-dependencies`
  BOM**, not pinned per-artifact versions. (This is also a perfect BOM example
  for the "≥2 dependencies benefit from the BOM" requirement — a single Spring
  Cloud train governs Feign, Gateway, Config, Resilience4j, etc. at once.)
- **First decide Spring Boot, then pick the matching Spring Cloud train** — never
  the reverse, and never bump one without the other.
- Verify the exact train for the chosen Boot line in the official Spring Cloud
  compatibility matrix at run time (it is published and updated by the Spring
  team). The mapping below is an anchor and **must be re-verified**:

  | Spring Boot | Spring Cloud release train | Java |
  |------------:|----------------------------|-----:|
  | 2.6.x / 2.7.x | 2021.0.x (Jubilee) | 8–17 |
  | 3.0.x / 3.1.x | 2022.0.x (Kilburn) | 17+ |
  | 3.2.x / 3.3.x | 2023.0.x (Leyton) | 17+ |
  | 3.4.x | 2024.0.x | 17+ |
  | 3.5.x | 2025.0.x (Northfields) | 17+ |
  | **4.0.x** | the matching newer train (verify the current id) | 17+ |

- Don't forget Spring Cloud's **own ecosystem hops** across trains: the
  Netflix-stack retirements (Ribbon/Hystrix/Zuul → Spring Cloud LoadBalancer,
  Resilience4j, Spring Cloud Gateway), Sleuth → **Micrometer Tracing**, and
  bootstrap-config changes. Surface these in the plan as code-level work, not
  just a version bump.

## What the target choice implies

- **Bigger jumps = more breakage.** 11→25 crosses the `javax`→`jakarta` flip,
  multiple removed JDK APIs, strong encapsulation of internal modules
  (`--add-opens` fallout), and several Spring Boot majors. Plan accordingly.
- Always confirm that **build plugins, annotation processors (Lombok,
  MapStruct), and agents/bytecode libs** support the target JDK — these are the
  most common hard blockers.
