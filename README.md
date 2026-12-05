# Kafka Producer & Consumer Demo

Spring Boot + Apache Kafka demo: produce a record, consume it, store it in PostgreSQL. Live on justcallmepratt.dev.

**Live demo:** [justcallmepratt.dev/projects/kafka](https://justcallmepratt.dev/projects/kafka)

[![CI](https://github.com/justcallmepratt/Kafka-Producer-Consumer-Demo/actions/workflows/ci.yml/badge.svg)](https://github.com/justcallmepratt/Kafka-Producer-Consumer-Demo/actions/workflows/ci.yml)
[![CodeQL](https://github.com/justcallmepratt/Kafka-Producer-Consumer-Demo/actions/workflows/codeql.yml/badge.svg)](https://github.com/justcallmepratt/Kafka-Producer-Consumer-Demo/actions/workflows/codeql.yml)
[![Licence: MIT](https://img.shields.io/badge/licence-MIT-blue.svg)](LICENSE)

<!-- TODO(screenshot): add a screenshot or GIF of https://justcallmepratt.dev/projects/kafka
     showing a record being produced and appearing in the consumed list, saved under docs/
     (for example docs/demo.png), and reference it here. -->
> **TODO:** screenshot of the live demo goes here.

**What data flows through it:** only what visitors type into the demo — a short message
and an optional key — plus the id, timestamp and topic the app adds. No accounts, no
personal data is asked for. Records pass through a Kafka topic (kept by the broker for
24 hours in the live deployment) and are stored in a PostgreSQL table until they are
cleared. On the live site you only ever see the records produced from your own browser
session.

## Contents

- [What and why](#what-and-why)
- [Quick start](#quick-start)
- [Architecture](#architecture)
- [Key decisions](#key-decisions)
- [Tech stack](#tech-stack)
- [Run it locally](#run-it-locally)
- [Testing and quality](#testing-and-quality)
- [Data and services](#data-and-services)
- [Where to look](#where-to-look)
- [Limitations, lessons and what's next](#limitations-lessons-and-whats-next)
- [Licence](#licence)

## What and why

A small Spring Boot service that shows the whole Kafka round trip in one place: a REST
call produces a record to a topic, a `@KafkaListener` consumer reads it back, the
consumer stores it in PostgreSQL, and a second REST call returns what was stored. It
exists to demonstrate the producer/consumer pattern with a real broker rather than a
mock, and it backs the live demo on my site.

**Status:** working and deployed. The live demo runs this repository's `main` branch on
Railway behind the site's server-side relay. It is a personal demo project, not a
library or a product: one topic, one partition, one consumer group, and no user
accounts. Only the latest commit on `main` is supported ([SECURITY.md](SECURITY.md)).

## Quick start

Needs Docker and JDK 21. From the repository root:

```bash
docker compose up -d                                   # Kafka, ZooKeeper, PostgreSQL
./mvnw -q install -DskipTests                          # build all four modules
java -jar demo-app/target/demo-app-0.0.1-SNAPSHOT.jar  # start the app on :8080
```

No `.env` file is needed: the defaults in
[`application.properties`](demo-app/src/main/resources/application.properties) point at
the Compose services, and Hibernate creates the table on first start. In another
terminal, produce a record:

```bash
curl -X POST http://localhost:8080/api/kafka/produce \
  -H "Content-Type: application/json" \
  -d '{"message": "Hello Kafka!", "key": "test-key"}'
```

The app's log should then show the consumer picking it up and storing it:

```text
... - Consumed message: Hello Kafka! with key: test-key
... - Message saved to the database: Message{id='...', content='Hello Kafka!', key='test-key', ...}
```

and `curl http://localhost:8080/api/kafka/messages` returns it as JSON. There is also a
bundled browser UI at <http://localhost:8080>.

## Architecture

```mermaid
flowchart LR
    V["Visitor's browser"] -->|produce / read| S["Site relay<br/>justcallmepratt.dev"]
    S -->|"POST /api/kafka/produce + X-Demo-Token"| P[KafkaProducerService]
    P --> T[(Kafka topic<br/>demo-topic)]
    T --> C["KafkaConsumerService<br/>@KafkaListener"]
    C --> DB[(PostgreSQL<br/>kafka_demo_messages)]
    DB -->|"GET /api/kafka/messages (newest 100)"| S
    S -->|"only this session's records"| V
```

The application is a Maven multi-module build:

| Module | Holds |
|---|---|
| `demo-common` | The `Message` JPA entity and its repository |
| `demo-kafka` | Topic creation, producer and consumer services |
| `demo-api` | The REST controller, CORS config and the optional API-token filter |
| `demo-app` | The executable Spring Boot app, its properties and the bundled static UI |

Deeper reading: [docs/DEPLOYMENT.md](docs/DEPLOYMENT.md) (production layout, edge cases,
and the Railway setup) and [docs/MODULAR-ARCHITECTURE.md](docs/MODULAR-ARCHITECTURE.md)
(module structure). The site side of the demo lives in the
[personal-web-app](https://github.com/justcallmepratt/personal-web-app) repo under
`apps/kafka`.

## Key decisions

There is no `docs/decisions/` folder yet, so each decision is stated here in one line.

1. **The browser never calls this API.** The site's server-side relay holds the shared
   `DEMO_API_TOKEN`, validates input, rate-limits, and scopes records to a browser
   session; the API itself has no accounts ([SECURITY.md](SECURITY.md)).
2. **Consumed records are stored in PostgreSQL, in a schema of their own.** The store
   moved from MongoDB to Postgres; on Supabase the table sits outside the API-exposed
   `public` schema and the app runs with `JPA_DDL_AUTO=validate`.
3. **A single-node KRaft broker with no public address.** In production Kafka runs as a
   private Railway service (`apache/kafka`, no ZooKeeper), reachable only by the app, so
   it runs without broker authentication.

## Tech stack

| Choice | Version | Why |
|---|---|---|
| Java | 21 | The LTS release CI builds and tests on |
| Spring Boot | 4.1.2 (parent POM) | Auto-configures Kafka, JPA, web and Actuator from properties |
| Spring for Apache Kafka | managed by Spring Boot 4.1.2 | `KafkaTemplate` and `@KafkaListener` without hand-written client loops |
| Spring Data JPA + Hibernate | managed by Spring Boot 4.1.2 | Stores consumed records with a repository interface |
| PostgreSQL | 16 (`postgres:16-alpine` locally) | Durable store for consumed records; Supabase in production |
| Apache Kafka (local) | `confluentinc/cp-kafka:7.5.0` + ZooKeeper 7.5.0 | Bundled in `docker-compose.yml` for local runs |
| Apache Kafka (production) | `apache/kafka:3.9.1` | Single-node KRaft broker, no ZooKeeper to run |
| H2 | managed by Spring Boot 4.1.2 | In-memory database so tests need no broker or Postgres |
| Maven | 3.10.1 via wrapper 3.3.4 | Multi-module build; `./mvnw` needs no local Maven |
| Docker | `maven:3.9-eclipse-temurin-26` build, `eclipse-temurin:26-jre-alpine` run | Two-stage image used by Railway |

## Run it locally

**Prerequisites:** JDK 21, Docker with Compose. Maven is not needed (`./mvnw`). There is
no Makefile; the commands are below.

**Configuration.** Everything is read from environment variables with local defaults,
so a plain local run needs none. [`.env.example`](.env.example) lists every variable
with production-style placeholders. To override something locally:

```bash
cp .env.example .env.dev     # edit the values; .env* files are gitignored
export $(grep -v '^#' .env.dev | xargs)
```

| Variable | Default | Purpose |
|---|---|---|
| `PORT` | `8080` | HTTP port |
| `SPRING_DATASOURCE_URL` | `jdbc:postgresql://localhost:5432/postgres` | PostgreSQL JDBC URL |
| `SPRING_DATASOURCE_USERNAME` / `_PASSWORD` | `postgres` / `postgres` | Database credentials (Compose defaults) |
| `DB_POOL_SIZE` | `2` | Max database connections |
| `DB_SCHEMA` | `public` | Schema that holds `kafka_demo_messages` |
| `JPA_DDL_AUTO` | `update` | `update` creates the table; `validate` when you create it yourself |
| `KAFKA_BOOTSTRAP_SERVERS` | `localhost:9092` | Broker address |
| `KAFKA_TOPIC_NAME` | `demo-topic` | Topic (created on start, 1 partition) |
| `KAFKA_CONSUMER_GROUP_ID` | `demo-group` | Consumer group |
| `KAFKA_AUTO_OFFSET_RESET` | `earliest` | Where a new consumer group starts |
| `CORS_ALLOWED_ORIGINS` | `http://localhost:4200,http://localhost:3000,http://localhost:8080` | Origins allowed to call `/api/**` |
| `DEMO_API_TOKEN` | unset | If set, `/api/**` requires it in `X-Demo-Token` |
| `LOG_LEVEL` / `APP_LOG_LEVEL` | `INFO` / `DEBUG` | Root and `com.example.demo` log levels |
| `SPRING_PROFILES_ACTIVE` | unset | `dev` or `prod` overrides |

**Build and run:**

```bash
docker compose up -d                          # start Kafka, ZooKeeper and PostgreSQL
./mvnw clean install                          # build and test all modules
java -jar demo-app/target/demo-app-0.0.1-SNAPSHOT.jar
# or: SPRING_PROFILES_ACTIVE=dev java -jar demo-app/target/demo-app-0.0.1-SNAPSHOT.jar
docker build -t kafka-demo .                  # the production image
```

**Endpoints:**

| Method | Path | Does |
|---|---|---|
| `POST` | `/api/kafka/produce` | Body `{"message": "...", "key": "..."}`; key optional |
| `GET` | `/api/kafka/messages` | Newest 100 stored records with id, key, timestamp and topic |
| `GET` | `/api/kafka/consume` | Newest 100 stored records, content only |
| `DELETE` | `/api/kafka/consume` | Deletes every stored record |
| `GET` | `/actuator/health` | Health, including Kafka and the database |

## Testing and quality

```bash
./mvnw verify
```

- **Tests** run against in-memory H2, so no broker or database is needed.
  [`DemoApplicationTests`](demo-app/src/test/java/com/example/demo/DemoApplicationTests.java)
  checks that the context loads and that the repository stores, orders (newest first,
  at most 100) and clears records.
  [`DemoTokenFilterTest`](demo-api/src/test/java/com/example/demo/api/config/DemoTokenFilterTest.java)
  covers the API token: open when unset, 401 on a missing, wrong or partial token, and
  no token echoed in the rejection.
- **Not tested:** the produce → consume path against a broker. `spring-kafka-test` is a
  dependency of `demo-kafka`, but no test uses an embedded broker yet. No coverage tool
  is configured.
- **CI** ([`ci.yml`](.github/workflows/ci.yml)) runs `mvn -B verify` on JDK 21 for every
  push and pull request to `main`.
- **CodeQL** ([`codeql.yml`](.github/workflows/codeql.yml)) scans the Java code and the
  static JavaScript on pushes, pull requests and weekly.
- **Dependabot** ([`dependabot.yml`](.github/dependabot.yml)) opens weekly updates for
  Maven, GitHub Actions and the Docker base images.

There are no measured performance numbers for this project; see the limitations below.

## Data and services

| Service | Used for | Notes |
|---|---|---|
| [Railway](https://railway.com) | Runs the app (from this repo's `Dockerfile` and [`railway.toml`](railway.toml)) and the Kafka broker | Two always-on services; Railway bills for memory, so both heaps are capped at 256 MB. Broker retention is 24 hours / 100 MB |
| [Supabase](https://supabase.com) PostgreSQL | Stores consumed records in `kafka_demo.kafka_demo_messages` | Free plan; it pauses a project after about a week without database activity, which takes the demo's reads down |
| [Vercel](https://vercel.com) | Hosts the site and the relay (`apps/kafka` in personal-web-app) | The relay holds the API token and is the only public entry point |

The full production setup, every variable, the table SQL and the edge cases are in
[docs/DEPLOYMENT.md](docs/DEPLOYMENT.md). Exposure rules and secrets handling are in
[SECURITY.md](SECURITY.md).

## Where to look

| Feature | Source |
|---|---|
| Producing a record | [`KafkaProducerService.java`](demo-kafka/src/main/java/com/example/demo/kafka/service/KafkaProducerService.java) |
| Consuming and storing a record | [`KafkaConsumerService.java`](demo-kafka/src/main/java/com/example/demo/kafka/service/KafkaConsumerService.java) |
| Topic creation | [`KafkaTopicConfig.java`](demo-kafka/src/main/java/com/example/demo/kafka/config/KafkaTopicConfig.java) |
| REST endpoints | [`KafkaController.java`](demo-api/src/main/java/com/example/demo/api/controller/KafkaController.java) |
| API token check | [`DemoTokenFilter.java`](demo-api/src/main/java/com/example/demo/api/config/DemoTokenFilter.java) |
| CORS | [`CorsConfig.java`](demo-api/src/main/java/com/example/demo/api/config/CorsConfig.java) |
| Stored record and table | [`Message.java`](demo-common/src/main/java/com/example/demo/common/model/Message.java), [`MessageRepository.java`](demo-common/src/main/java/com/example/demo/common/repository/MessageRepository.java) |
| Configuration and profiles | [`demo-app/src/main/resources/`](demo-app/src/main/resources/) |
| Bundled browser UI | [`demo-app/src/main/resources/static/`](demo-app/src/main/resources/static/) |
| Local services | [`docker-compose.yml`](docker-compose.yml) |
| Container and deploy | [`Dockerfile`](Dockerfile), [`railway.toml`](railway.toml) |

## Limitations, lessons and what's next

**Limitations**

- `POST /api/kafka/produce` answers "sent successfully" as soon as the send is queued;
  a broker failure after that only shows up in the log.
- If the database is down, a consumed record is retried a few times by Spring Kafka's
  default error handler and then skipped. There is no dead-letter topic.
- One topic, one partition, one consumer group. Nothing here shows partitioning,
  ordering across partitions or consumer scaling.
- Stored records have no retention: they stay until `DELETE /api/kafka/consume`, which
  removes everyone's records. Only the newest 100 are returned.
- No performance measurements exist.
- The bundled static UI cannot send `X-Demo-Token`, so it only works where the token is
  unset (local development).
- Local and production brokers differ: ZooKeeper-based `cp-kafka` 7.5.0 locally, KRaft
  `apache/kafka` 3.9.1 in production. CI builds on JDK 21 while the Docker image builds
  and runs on JDK 26.
- Some older documents in `docs/` (for example `12-FACTOR-COMPLIANCE.md` and
  `REFACTORING-SUMMARY.md`) predate the move to PostgreSQL and still mention MongoDB.

**What I learned** (from building and deploying it)

- A public demo API without accounts needs a trusted relay in front of it; a shared
  token alone is not enough if the browser holds it.
- Supabase serves the `public` schema over its REST API, so a table that should not be
  public belongs in its own schema.
- Running Kafka on a platform volume has sharp edges: the volume root's `lost+found`
  breaks `log.dirs`, and volumes are mounted as root.
- An always-on consumer cannot sleep, so memory caps matter more than CPU for cost.

**What's next** (candidates, not commitments)

- An integration test of produce → consume → store with an embedded or Testcontainers
  broker.
- A dead-letter topic for records that fail to store.
- Report a failed send to the caller instead of always answering 200.
- Bring the local Compose broker in line with production (KRaft `apache/kafka`).
- Refresh or retire the `docs/` pages that still describe MongoDB.

## Licence

MIT. See [LICENSE](LICENSE).
