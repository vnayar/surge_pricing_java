# dev-feature-profiles Specification

## Purpose

Controls which optional development-only features, such as fake Kafka event generation, are
active at startup. They are on by default for local development and off whenever an environment
or test profile is explicitly selected.

## Requirements

### Requirement: Development features are active when no profile is selected
When the service starts without any explicitly selected profile, it SHALL activate the `dev`
profile, which in turn SHALL activate every development feature profile in the `dev` bundle. The
`dev` bundle SHALL contain at least the `fake` feature profile.

#### Scenario: Start with no arguments
- **WHEN** the service is started with no profile selected on the command line, in the environment, or in configuration overrides
- **THEN** the active profiles SHALL include `dev` and `fake`

### Requirement: Explicit profile selection replaces the development defaults
When one or more profiles are explicitly selected, the service SHALL activate only the selected
profiles (plus any profiles they bundle) and SHALL NOT activate the `dev` bundle unless `dev` is
among them.

#### Scenario: Opt out with the default profile
- **WHEN** the service is started with `--spring.profiles.active=default`
- **THEN** neither `dev` nor `fake` SHALL be active

#### Scenario: Staging environment
- **WHEN** the service is started with `--spring.profiles.active=staging`
- **THEN** neither `dev` nor `fake` SHALL be active

#### Scenario: Production environment
- **WHEN** the service is started with `--spring.profiles.active=production`
- **THEN** neither `dev` nor `fake` SHALL be active

#### Scenario: Profile selected through the environment
- **WHEN** the service is started with the `SPRING_PROFILES_ACTIVE` environment variable set to `production` and no profile on the command line
- **THEN** neither `dev` nor `fake` SHALL be active

### Requirement: Development features can be combined with explicit profiles
The service SHALL allow development feature profiles, individually or as the `dev` bundle, to be
explicitly selected alongside any other profile, including `staging` and `production`.

#### Scenario: Single feature with production
- **WHEN** the service is started with `--spring.profiles.active=fake,production`
- **THEN** both `fake` and `production` SHALL be active

#### Scenario: Whole development bundle with production
- **WHEN** the service is started with `--spring.profiles.active=dev,production`
- **THEN** `dev`, `fake`, and `production` SHALL all be active

### Requirement: Fake event generation requires the fake feature
The service SHALL publish fake driver status update events and fake customer request events to
Kafka if and only if the `fake` profile is active.

#### Scenario: Fake profile active
- **WHEN** the service is running with the `fake` profile active
- **THEN** it SHALL periodically publish fake events to the `DriverStatusUpdateEvents` and `CustomerRequestEvents` topics

#### Scenario: Fake profile inactive
- **WHEN** the service is running without the `fake` profile active
- **THEN** it SHALL NOT publish any fake events to the `DriverStatusUpdateEvents` or `CustomerRequestEvents` topics

### Requirement: Integration tests run without development features
Integration tests that start the full application SHALL run under the `test` profile, so that no
development feature profiles, and therefore no fake events, are active during the test.

#### Scenario: Full-application integration test
- **WHEN** the full-application integration test starts the service
- **THEN** the `test` profile SHALL be active
- **AND** neither `dev` nor `fake` SHALL be active
- **AND** the only events consumed by the service SHALL be those published by the test itself
