# Deployment

How the service runs in production, and how to set it up again from scratch
([Setting it up on Railway](#setting-it-up-on-railway)).

## Architecture

```
  browser ──▶ justcallmepratt.dev (Vercel)
              /projects/kafka page, /api/kafka/* relay
                        │ server-side only, X-Demo-Token
                        ▼
              kafka-demo-api (Railway, public URL)
              Spring Boot: producer + consumer + REST API
                 │ private network            │ TLS
                 ▼                            ▼
              kafka (Railway)             Supabase Postgres
              single-node KRaft broker    schema kafka_demo
```

- **One Railway project, two services.** `kafka-demo-api` is built from this repo's
  Dockerfile ([`railway.toml`](../railway.toml)). `kafka` is the `apache/kafka` image
  with a volume and no public domain.
- **The browser only talks to the site.** The site's relay holds the API token; see
  [SECURITY.md](../SECURITY.md).
- **Records are stored in Postgres**, in table `kafka_demo.kafka_demo_messages`. The
  table is created by hand (SQL [below](#2-app-service)) and the app runs with
  `JPA_DDL_AUTO=validate`, so it never changes the schema itself.

## Releasing

Merging to `main` is the release. CI builds and tests every pull request. Railway
redeploys the service from `main` once it is connected to the repository (service →
Settings → Source); a deployment that fails its `/actuator/health` check does not
replace the running one.

## Edge cases and what happens

| Situation | Behaviour |
|---|---|
| `DEMO_API_TOKEN` not set | The API is open. Fine locally; never on a public URL |
| Request without the token, or with the wrong one | 401 with a JSON error; actuator and static files are not gated |
| Token differs between the service and the relay | Every relay call gets 401; the site shows "service is not responding" |
| Broker down or restarting | The consumer keeps retrying on its own. Produce calls wait on the broker and the site's relay gives up after 10 s |
| Broker volume lost | Topics and offsets are recreated empty on next start. Records already stored in Postgres are unaffected |
| Database unreachable (or Supabase project paused) | Health goes DOWN and reads fail. A record consumed during the outage is retried a few times by Spring Kafka's default error handler, then skipped, so it never reaches the store |
| Table missing or its columns do not match | The app fails to start (`validate`), the health check fails, and Railway keeps the previous deployment |
| Database pool exhausted | Requests queue for a connection; the pool is capped by `DB_POOL_SIZE` (2) to stay inside the Supabase pooler's limits |
| More than 100 records stored | `GET /api/kafka/messages` returns the newest 100; older rows stay in the table |
| `DELETE /api/kafka/consume` | Deletes every stored record for all sessions. The site's relay does not expose it |

## Costs

Both Railway services run continuously (a Kafka consumer holds a connection open, so
neither can sleep). The broker's heap is capped at 256 MB and the app's at 256 MB to
keep memory billing low. Supabase is on the free plan, which pauses a project after
about a week without database activity.

## Setting it up on Railway

Three pieces: this app and a Kafka broker as two services in one Railway project, plus
a PostgreSQL database (a Supabase free project works).

### 1. Broker service

New service → Docker image `apache/kafka:3.9.1` (single node, KRaft, no ZooKeeper).
Name the service `kafka`: the name becomes its private hostname. Do **not** give it a
public domain; only the app talks to it, over Railway's private network.

Attach a volume mounted at `/var/lib/kafka/data` and set these variables:

| Variable | Value |
|---|---|
| `KAFKA_NODE_ID` | `1` |
| `KAFKA_PROCESS_ROLES` | `broker,controller` |
| `KAFKA_LISTENERS` | `PLAINTEXT://:9092,CONTROLLER://:9093` |
| `KAFKA_ADVERTISED_LISTENERS` | `PLAINTEXT://kafka.railway.internal:9092` |
| `KAFKA_LISTENER_SECURITY_PROTOCOL_MAP` | `PLAINTEXT:PLAINTEXT,CONTROLLER:PLAINTEXT` |
| `KAFKA_CONTROLLER_LISTENER_NAMES` | `CONTROLLER` |
| `KAFKA_CONTROLLER_QUORUM_VOTERS` | `1@localhost:9093` |
| `KAFKA_INTER_BROKER_LISTENER_NAME` | `PLAINTEXT` |
| `KAFKA_OFFSETS_TOPIC_REPLICATION_FACTOR` | `1` |
| `KAFKA_TRANSACTION_STATE_LOG_REPLICATION_FACTOR` | `1` |
| `KAFKA_TRANSACTION_STATE_LOG_MIN_ISR` | `1` |
| `KAFKA_GROUP_INITIAL_REBALANCE_DELAY_MS` | `0` |
| `KAFKA_LOG_DIRS` | `/var/lib/kafka/data/logs` (a subfolder: the volume root holds `lost+found`, which Kafka rejects) |
| `KAFKA_LOG_RETENTION_HOURS` | `24` |
| `KAFKA_LOG_RETENTION_BYTES` | `104857600` |
| `KAFKA_HEAP_OPTS` | `-Xms256m -Xmx256m` |
| `CLUSTER_ID` | any fixed 22-character base64 id, e.g. from `kafka-storage.sh random-uuid` |
| `RAILWAY_RUN_UID` | `0` (Railway volumes are mounted as root; the image runs as a non-root user) |

### 2. App service

New service from this repository. [`railway.toml`](../railway.toml) supplies the Dockerfile
build, the `/actuator/health` check and a capped JVM heap. Generate a public domain for
it and set:

| Variable | Value |
|---|---|
| `SPRING_PROFILES_ACTIVE` | `prod` |
| `KAFKA_BOOTSTRAP_SERVERS` | `kafka.railway.internal:9092` |
| `KAFKA_TOPIC_NAME` | `demo-topic` |
| `KAFKA_CONSUMER_GROUP_ID` | `demo-group` |
| `SPRING_DATASOURCE_URL` | `jdbc:postgresql://<host>:5432/postgres?sslmode=require` |
| `SPRING_DATASOURCE_USERNAME` | the database user |
| `SPRING_DATASOURCE_PASSWORD` | the database password |
| `DB_POOL_SIZE` | `2` |
| `JPA_DDL_AUTO` | `validate` (see the table below) |
| `DB_SCHEMA` | `kafka_demo` |
| `DEMO_API_TOKEN` | `openssl rand -hex 32` |
| `CORS_ALLOWED_ORIGINS` | the site that calls the API, if a browser calls it directly |

**Supabase:** use the **Session pooler** host and username from Connect (the direct
host is IPv6-only on the free plan). Supabase serves every table in the `public` schema
over its REST API, so keep this table out of it: create it yourself in a schema of its
own and point the app there with `DB_SCHEMA`.

```sql
create schema if not exists kafka_demo;
create table kafka_demo.kafka_demo_messages (
  id          varchar(36)  primary key,
  content     text         not null,
  message_key varchar(512),
  created_at  timestamp(6) not null,
  topic       varchar(255)
);
create index kafka_demo_messages_created_at_idx on kafka_demo.kafka_demo_messages (created_at);
alter table kafka_demo.kafka_demo_messages enable row level security;
```

### 3. The API token

With `DEMO_API_TOKEN` set, every `/api/**` request must send the same value in an
`X-Demo-Token` header or it gets a 401. That is what stops strangers from producing
records or calling `DELETE /api/kafka/consume` on a public URL. It is meant for a trusted
server calling the API; the bundled HTML UI cannot send the header, so it only works
where the token is unset (local development).

```bash
curl -H "X-Demo-Token: $DEMO_API_TOKEN" https://<app-domain>/api/kafka/messages
```
