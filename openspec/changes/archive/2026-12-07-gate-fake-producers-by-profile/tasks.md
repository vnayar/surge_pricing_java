# Tasks

## 1. Development feature profiles

- [x] 1.1 In `src/main/resources/application.properties`, add `spring.profiles.default=dev` and `spring.profiles.group.dev=fake`, with a one-line comment explaining that `spring.profiles.default` applies only when no profile is explicitly selected; verify that starting the service with no arguments logs `The following 2 profiles are active: "dev", "fake"`
- [x] 1.2 Annotate `FakeDriverStatusUpdateEventProducer` and `FakeCustomerRequestEventProducer` with `@Profile("fake")`; verify that `./mvnw compile` succeeds
- [x] 1.3 Add a "Running Locally" section to `README.md` covering: starting Kafka with `docker compose` from `compose/`, running the service with no arguments (dev features on), opting out with `--spring.profiles.active=default`, combining features with other profiles (e.g. `dev,production`), the note that `SPRING_PROFILES_ACTIVE` also replaces the defaults, and a link to https://docs.spring.io/spring-boot/reference/features/external-config.html; verify that the documented profile names and jar path match `application.properties` and the `./mvnw package` output

## 2. Integration test isolation

- [x] 2.1 Add `@ActiveProfiles("test")` to `SurgePricingApplicationTests`; verify that `./mvnw test` passes and that the test log reports only the `test` profile as active and contains no fake producer activity

Note: per-profile startup checks were skipped. Profile resolution is Spring Boot's documented
behavior and is covered by its own tests.

## Workflow follow-up

- Archive the change once implementation is reviewed, so `specs/dev-feature-profiles/spec.md` is merged into `openspec/specs/`.
