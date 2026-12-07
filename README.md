# Surge Pricing Service

This is a java implementation of the Surge Pricing Service design.

## Initial Setup

This project was created using https://start.spring.io/ selecting dependencies for:
- Spring Web
- Lombok
- Spring Boot DevTools
- Spring for Apache Kafka

## Running Locally

The service needs a Kafka broker on `localhost:9092`. Start one with Docker Compose:

```sh
cd compose
docker compose up -d
```

Then build and run the service from the project root:

```sh
./mvnw spring-boot:run
# or
./mvnw package -DskipTests
java -jar target/surge_pricing-0.0.1-SNAPSHOT.jar
```

An example API request is shown below which requests surge multipliers around an [H3
Cell](https://h3geo.org/) located in Berlin.

```sh
curl http://localhost:8080/api/surge-price-multipliers -H 'Content-Type: application/json' \
    -d '{"h3Cells": ["871f1d48affffff"]}'

{"881f1d48a7fffff":3.541808730538666,"881f1d48a3fffff":2.8279869419610932,"881f1d48abfffff":3.4464415334332132,"881f1d48adfffff":3.5483267302270542,"881f1d48a5fffff":3.6422164901414407,"881f1d48a9fffff":3.4978111036710553,"881f1d48a1fffff":3.437514483002834}
```

### Development Features

When no profile is selected, the service activates the `dev` profile, which is a group of
optional development features. Currently it contains:

- `fake`: Publishes fake driver status updates and customer requests to Kafka every 5 seconds
  around [Berlin Tiergarten](https://karte.openstreetmap.de/#map=14/52.51592/13.35932).

Selecting any profile explicitly replaces `dev`, so no development features are active unless
they are listed. For example:

```sh
# No development features (no fake data).
java -jar target/surge_pricing-0.0.1-SNAPSHOT.jar --spring.profiles.active=default
./mvnw spring-boot:run -Dspring-boot.run.profiles=default

# Test production-only behavior locally, with all development features.
java -jar target/surge_pricing-0.0.1-SNAPSHOT.jar --spring.profiles.active=dev,production

# Test production-only behavior locally, with only fake data.
java -jar target/surge_pricing-0.0.1-SNAPSHOT.jar --spring.profiles.active=fake,production
```

Note: setting the `SPRING_PROFILES_ACTIVE` environment variable also selects profiles explicitly,
so it replaces the `dev` default too.

For how Spring Boot combines command-line arguments, environment variables, and
`application.properties` files, see
[Externalized Configuration](https://docs.spring.io/spring-boot/reference/features/external-config.html).

## Basic Guidance

A very basic introduction to setting up a Spring MVC project can be found at:
https://spring.io/guides/gs/serving-web-content
