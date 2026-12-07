# Proposal

## Why

`FakeDriverStatusUpdateEventProducer` and `FakeCustomerRequestEventProducer` are unconditional
`@Service` beans, so they publish synthetic Kafka traffic every 5 seconds in every run: local
development, the `@SpringBootTest` integration test, and any future staging or production
deployment. Fake data is useful during local development, but it must be possible to turn it off,
it must never appear in an explicitly configured environment such as `staging` or `production`,
and it should not interfere with integration test assertions.

Fake data is also the first of several optional development features expected in the future (e.g.
detailed test scenarios, demo authentication). The mechanism should therefore support a *bundle* of
features that are on by default during development, so a typical developer can run the
application with no arguments.

## What Changes

- Introduce a `dev` profile group that is activated only when no profile is explicitly selected.
  Initially the group contains a single feature profile, `fake`.
- The fake event producers are only created when the `fake` profile is active.
- Explicitly selecting any profile (e.g. `default`, `staging`, `production`) replaces the `dev`
  default, so no development features are active unless they are also listed.
- Developers may still combine development features with an explicit environment profile when
  needed (e.g. `dev,production` or `fake,production`) to test production-only behavior locally.
- The integration test runs under a dedicated `test` profile, so no development features (and no
  fake traffic) are active during tests. This also provides a home for test-only property tuning
  in the future.

Expected behavior:

| Invocation                                   | Active profiles      | Fake producers |
|----------------------------------------------|----------------------|----------------|
| `java -jar app.jar`                          | `dev` -> `fake`      | on             |
| `--spring.profiles.active=default`           | `default`            | off            |
| `--spring.profiles.active=staging`           | `staging`            | off            |
| `--spring.profiles.active=production`        | `production`         | off            |
| `--spring.profiles.active=fake,production`   | `fake`, `production` | on             |
| `--spring.profiles.active=dev,production`    | `dev` -> `fake`, `production` | on    |
| Integration test (`@ActiveProfiles("test")`) | `test`               | off            |

Note: because any explicit profile selection replaces the default, a developer whose shell sets
`SPRING_PROFILES_ACTIVE` will also not receive the default development features.

## Capabilities

### New Capabilities
- `dev-feature-profiles`: How optional development-only features (starting with fake Kafka event
  generation) are enabled by default when no profile is selected, how developers opt out, and how
  they combine with explicitly selected environment and test profiles.

### Modified Capabilities

None.

## Impact

- `src/main/resources/application.properties`: new profile default and profile group settings.
- `FakeDriverStatusUpdateEventProducer`, `FakeCustomerRequestEventProducer`: gated by the `fake`
  profile.
- `SurgePricingApplicationTests`: runs under the `test` profile; no longer receives fake traffic.
- No API, Kafka topic, or dependency changes. Default local developer experience is unchanged.
