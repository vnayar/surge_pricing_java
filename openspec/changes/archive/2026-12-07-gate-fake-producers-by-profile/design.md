# Design

## Context

See `proposal.md` (Why) for motivation and `specs/dev-feature-profiles/spec.md` for the required
behavior.

Current state relevant to the approach:

- `FakeDriverStatusUpdateEventProducer` and `FakeCustomerRequestEventProducer` are plain `@Service`
  beans with `@Scheduled(fixedRate = 5_000)` methods. No other bean depends on them, so removing
  them from the context has no knock-on effects.
- `@EnableScheduling` on `SurgePricingApplication` is shared with `SurgePriceComputer`
  (`@Scheduled(fixedRate = 30_000)`), so scheduling itself must stay enabled.
- `application.properties` sets no profiles today. There are no profile-specific property files.
- `SurgePricingApplicationTests` is a `@SpringBootTest` with `@EmbeddedKafka` and no
  `@ActiveProfiles`, so it currently loads the fake producers.

## Goals / Non-Goals

**Goals:**
- Make the set of default-on development features a single, named, extensible bundle.
- Gate each development feature on its own profile, independent of how that profile was activated.
- Use only built-in Spring Boot profile mechanisms; add no code to resolve profiles.

**Non-Goals:**
- Defining the `staging` or `production` profiles or their property files.
- Creating `application-dev.properties` or `application-test.properties`; neither is needed yet.
- Changing what the fake producers generate (e.g. the latitude/bearing bug, hotspots).
- Making `SurgePriceComputer`'s scheduled recompute deterministic in tests.

## Decisions

### 1. `spring.profiles.default=dev` rather than `spring.profiles.active=...`

In `application.properties`:

```properties
spring.profiles.default=dev
spring.profiles.group.dev=fake
```

`spring.profiles.default` is Spring Boot's own "use these when nothing was chosen" setting. Any
explicit selection (command line, `SPRING_PROFILES_ACTIVE`, `@ActiveProfiles`) replaces it
entirely, which is exactly the opt-out behavior the spec requires.

- *Alternative: `spring.profiles.active=default,fake` in `application.properties`.* Produces the
  same outcomes, because command-line and environment settings override the file. Rejected because
  it marks `default` as an explicitly active profile (so a future `application-default.properties`
  would load during normal development too), and because putting `active` in the base file reads
  as "always", which is misleading once real environment profiles exist.

### 2. A `dev` profile group rather than a flat list of features

`spring.profiles.group.dev=fake` gives the bundle a name. Future features (e.g. demo
authentication) join by extending the group: `spring.profiles.group.dev=fake,demoauth`.

- *Alternative: `spring.profiles.default=fake,demoauth,...`.* Simpler by one line, but the bundle
  has no name, so "production plus the usual dev features" means typing every feature, and that
  list grows with each feature. A named group keeps it as `dev,production`. The group also gives a
  natural place, `application-dev.properties`, for dev-only settings if they are ever needed.

### 3. `@Profile("fake")` on each producer, with no exclusion guard

Both producers get `@Profile("fake")`. Beans check only their own feature profile and know
nothing about `dev`, so a feature behaves identically whether it was activated through the group
or directly.

- *Alternative: `@Profile("fake & !staging & !production")`.* Would prevent accidentally running
  fakes in an environment, but the spec explicitly allows `fake,production` for local testing of
  production-only behavior. Rejected.
- *Alternative: per-feature property switches (`@ConditionalOnProperty("features.fake.enabled")`).*
  Better for toggling one feature out of many, but it cannot express "an explicit environment
  profile turns all dev features off, while `fake,production` still turns one back on" without
  order-dependent overrides between property files. Revisit if the bundle grows large enough that
  listing the remaining features becomes painful.

### 4. `@ActiveProfiles("test")` on the integration test

`SurgePricingApplicationTests` gets `@ActiveProfiles("test")`. Because the selection is explicit,
`dev` (and therefore `fake`) is not activated. Spring does not require a matching properties file
to exist.

- *Alternative: `@ActiveProfiles("default")`.* Also turns the fakes off, but `default` is the
  profile developers use to opt out locally. Any future test tuning placed in
  `application-default.properties` would leak into those developers' runs, and the reverse. A
  dedicated `test` profile keeps the two apart and can later include individual features, e.g.
  `@ActiveProfiles({"test", "demoauth"})`.
- Future test-only properties belong in `src/test/resources/application-test.properties`, not in
  `src/test/resources/application.properties`, which would shadow the main file on the test
  classpath and silently drop the Kafka serializer settings and the `dev` default.

## Risks / Trade-offs

- [A developer has `SPRING_PROFILES_ACTIVE` set in their shell and is surprised that no fake data
  appears] -> Expected per spec. Mention it in the README alongside the opt-out instructions.
- [A future environment deployment forgets to select a profile and so runs with `dev` and fake
  data] -> Deployment configuration for `staging`/`production` must always set an explicit
  profile. Out of scope here; record it when those profiles are defined.
- [Someone adds `spring.profiles.include` or `spring.profiles.active` to `application.properties`
  later] -> That would change the default semantics. The comment next to the new settings should
  explain why `spring.profiles.default` is used.
- [The integration test still has `SurgePriceComputer`'s 30-second scheduled recompute running]
  -> Unchanged by this design; noted as a non-goal.

## Migration Plan

No data or deployment migration. Running with no arguments behaves exactly as today. Rollback is
reverting the commit.
