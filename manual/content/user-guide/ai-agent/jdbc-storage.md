---
title: 'JDBC Storage and Administration'
weight: 10
menu:
  main:
    identifier: 'ai-agent-jdbc-storage'
    parent: 'ai-agent-running-connectors'
---

{{< note title="Enterprise Edition only" class="warning" >}}
These procedures manage the worker's memory/audit database, independently of the engine schema.
{{< /note >}}

Read [Conversation Memory]({{< ref "/user-guide/ai-agent/memory-and-audit.md" >}})
to choose a storage backend. Use this page to operate JDBC storage, including
its schema lifecycle and data erasure. Common deployment options are in
[Deployment and Operations]({{< ref "/user-guide/ai-agent/running-the-connectors.md" >}}).

## Enable JDBC storage

Enable the feature on the worker and choose JDBC in the agent's BPMN input:

```yaml
eximeebpms:
  connectors:
    aiagent:
      memory:
        jdbc:
          enabled: true
          retention: 30d
      audit:
        enabled: true
        content-level: metadata
        retention: 90d
      jdbc:
        schema-update: true
spring:
  datasource:
    url: jdbc:postgresql://localhost:5432/agentdemo
    username: ${AGENT_DB_USER}
    password: ${AGENT_DB_PASSWORD}
```

Set the agent input `memory.storage` to `jdbc`. Only the conversation id and version are kept in
`agentContext`; message bodies stay in the worker's database. H2, PostgreSQL, MySQL/MariaDB, SQL Server,
Oracle and DB2 have schema scripts. The bundle ships PostgreSQL, MariaDB, SQL Server, Oracle and H2
drivers; other drivers must be provided by the deployment. In-memory storage requires the explicit
`eximeebpms.connectors.aiagent.jdbc.allow-in-memory-database=true` opt-in.

With JDBC features disabled and no explicit data source, the bundle creates no H2 pool. Keeping a
worker's JDBC data source persistent is necessary to preserve conversations across worker restarts.

## Completion and retention

A turn writes an immutable conversation version before it completes its engine task. A completion
callback marks the version accepted. If the completion outcome is unknown, the version remains:
the engine might already reference it. A later accepted conversation alone is not proof that the
unknown version is abandoned. Definitive failed completions can remove their unaccepted versions;
retention removes conversations only after engine history confirms that their process has ended.

The worker account needs access to the relevant process instances, variables and history. An instance
that the worker cannot see is not treated as ended. An active `toolCall` without a readable call id is
an engine-read failure, not evidence that its tool was cancelled, when the worker activated its flow;
a flow started on entry, through the API or by process instance modification is not a model's call.

## Schema updates

Each conversation stores links to every source process whose conversation state it copied. Surviving
copies retain those links after retention removes an original or intermediate conversation, so an
erasure still finds them.

The agent uses a private Flyway runtime, isolated from an embedded application's
own Flyway or Liquibase. One ordered SQL chain creates the complete memory and
audit schema when either JDBC feature is enabled. Disabled features leave their
tables unused. Migration history is `<prefix>FLYWAY`; the default prefix is
`EXB_AGENT_`. Configured prefixes are normalized to uppercase. For custom-prefix
manual SQL and teardown scripts, replace `${prefix}` with that uppercase form
(for example, configuration `customer_` means SQL prefix `CUSTOMER_`), including
quoted history-table names. There is no separate manual history or custom SQL migration engine.

With `eximeebpms.connectors.aiagent.jdbc.schema-update=true` (default), pending
migrations run before workers start. With `false`, startup validates without
creating or changing the schema or history. Missing, pending, failed or changed
migrations stop startup. A successful newer schema remains usable by an older
worker if its compatibility record permits that worker. Failed newer migrations
also stop older workers. Expand/contract changes require two releases; migration
validation cannot protect workers already running against a destructive change.

Flyway manages database-specific locks; no custom lease or takeover is used. A worker or the
tool waits for another instance's migration without a time limit, so a long
migration never stops healthy instances: PostgreSQL (advisory lock, retried every
second), MySQL/MariaDB (named lock), Oracle and DB2 (`LOCK TABLE` on the history)
wait until the holder finishes; SQL Server's application lock gives up after one
hour, a limit Flyway sets. Startup logs `migrating JDBC schema <prefix>FLYWAY`
before it waits; an operator may stop the process and investigate the holder.
The history always starts with a version-0 baseline row (`<< Flyway Baseline >>`),
recorded before the first migration; `info` lists it. Instances starting together
on a new prefix record it first and then migrate one at a time; on H2, which runs in
one process, the instances of that process take turns. Several processes sharing
one H2 database in server mode are not supported for a concurrent first start. A migrating start holds two connections at once on
PostgreSQL, Oracle, DB2 and H2 (lock and migration): give its pool at least two.

### Administrator tool

Use `eximeebpms-agent-schema-tool-<version>.jar`, or run the bundle image with
`schema` followed by the same arguments. Command mode starts no Spring context,
workers, engine clients or model connections, and exits after the operation.

```sh
java -jar eximeebpms-agent-schema-tool-<version>.jar --help
java -jar eximeebpms-agent-schema-tool-<version>.jar info --config /secure/agent-db.properties
java -jar eximeebpms-agent-schema-tool-<version>.jar migrate --config /secure/agent-db.properties
java -jar eximeebpms-agent-schema-tool-<version>.jar validate --config /secure/agent-db.properties

docker run --rm -v /secure/agent-db.properties:/run/agent-db.properties:ro <bundle-image> schema info --config /run/agent-db.properties
```

The bundle image runs as user `eximeebpms`: make the mounted file readable by that
user, or pass the `EXIMEEBPMS_SCHEMA_*` variables from a secret or an env file.

The Java properties file contains `url`, `user`, `password`, and optionally
`table-prefix`. Protect it as a credential file. Environment variables
`EXIMEEBPMS_SCHEMA_URL`, `EXIMEEBPMS_SCHEMA_USER`, `EXIMEEBPMS_SCHEMA_PASSWORD`,
and `EXIMEEBPMS_SCHEMA_PREFIX` override corresponding file values. These are
command settings; worker deployment continues to use `spring.datasource.*` and
`eximeebpms.connectors.aiagent.jdbc.*`. Do not put credentials in command-line
arguments. Use a migration account for DDL; the normal worker can use an account
without DDL or history-write permissions when automatic migration is disabled.
Validation requires SELECT on every agent table, including disabled features,
plus the Flyway history and coordination tables. Grant data-write permissions
for the enabled features and their process guards/cleanup coordination. Exit codes are 0 for success, 2 for invalid command/configuration, and 1
for a database or schema validation failure. The result goes to stdout; the bundle's `schema` mode logs
to stderr at INFO.

The JAR and image include PostgreSQL, MariaDB (also used for MySQL), SQL Server,
Oracle and H2 drivers. They do not include IBM's DB2 driver or MySQL Connector/J.
For DB2, supply a licensed JDBC driver to the standalone tool, for example
`java -Dloader.path=/drivers/jcc.jar -jar eximeebpms-agent-schema-tool-<version>.jar info --config /secure/agent-db.properties`.
An embedded application supplies its own DataSource and driver. Use `jdbc:mariadb:`
for MySQL with the shipped MariaDB driver.

### Applying SQL manually

1. Set worker `schema-update=false` and stop every worker using this agent schema.
   Keep workers and other administrators stopped through registration/validation.
2. Use the tool from the target release to inspect `info` and the current version
   (zero for a new installation). Obtain the matching
   `eximeebpms-ai-agent-jdbc-<version>-sql-scripts.zip`.
3. Apply every pending SQL migration up to the latest migration of the release
   whose tool you use, in order; `validate` with that tool fails while any of its
   migrations is pending. The ZIP
   contains `default/migrations/<db>/V<N>__<name>.sql` with `EXB_AGENT_` substituted,
   and `template/` with `${prefix}` for a custom prefix. Databases are `h2`,
   `postgres`, `mysql` (including MariaDB), `mssql`, `oracle`, `db2`. Stop on any
   error and inspect the result. Scripts do not write Flyway history themselves.
4. Only after all SQL succeeded, register that exact range, for example:

   ```sh
   java -jar eximeebpms-agent-schema-tool-<version>.jar register-applied --from 0 --to 3 --confirm --config /secure/agent-db.properties
   ```

   `--from` must match the current successful version; `--to` must be known to
   this tool. The command records the range through Flyway without running its
   SQL. For a first manual installation it initializes history at version zero
   before registration. Confirmation is the administrator's assertion of SQL
   success, not a check of arbitrary SQL/data effects. Unexpected versions, gaps,
   failed history and checksum mismatches are rejected. Never insert history rows
   manually or use baseline to hide real migrations.
5. Run `validate` with the target release's tool; start workers only after it
   succeeds. A later deployment may switch back to automatic migration using the
   same Flyway history. Repeating registration with the old `--from` is rejected.

### Failure recovery

A failed migration is named by version, script and the line of its failing statement,
never by its SQL, for example `migration 1 (V1__agent_schema.sql), line 42`.
Migration failure stops startup; no automatic `repair`, table-existence skipping
or per-statement resume occurs. Databases which auto-commit DDL can retain a
partial migration. Transactional behavior must be checked for the actual dialect.
Stop workers, inspect `info`, and restore or complete the affected SQL under the
normal backup/change procedure. Use the matching release's migration tool.

`repair --confirm` is an explicit administrator operation after inspection. It
repairs Flyway history (including removing failed records and potentially aligning
checksums); it does not undo SQL or prove that the database is correct. Do not
silence an unexplained checksum mismatch with repair. After recovery, migrate or
register the completed SQL as appropriate, then validate before starting workers.
The tool exposes no `clean` command. The ZIP's `drop/<db>.sql` script is a
destructive teardown, never an upgrade/recovery shortcut: it removes the complete
agent schema, memory and audit data included, and the Flyway history last. There is
no partial teardown, as the history records one schema.

### Connection failures

The agent and the administrator tool never repeat a JDBC driver's message, which
can contain the JDBC URL or credentials. A failure names the SQL state, the vendor
error code and the exception class instead, for example
`The AI agent cannot reach its JDBC data source (SQL state 28P01, error code 0, org.postgresql.util.PSQLException)`.
Common cases, as reported by the drivers the bundle ships (MySQL through the MariaDB
driver) and, for DB2, by the IBM JCC driver the operator supplies:

| Database | Wrong user or password | Unknown database or service | Port closed | Unknown host |
| --- | --- | --- | --- | --- |
| PostgreSQL | `28P01`, 0 | `3D000`, 0 | `08001`, 0 | `08001`, 0 |
| MySQL, MariaDB | `28000`, 1045 | `42000`, 1049 | `08000`, 0 | `08000`, 0 |
| SQL Server | `S0001`, 18456 | `S0001`, 4060 | `08S01`, 0 | `08S01`, 0 |
| Oracle | `72000`, 1017 (ORA-01017) | `08006`, 12514 (ORA-12514) | `66000`, 12541 (ORA-12541) | `22000`, 17868 |
| DB2 | `28000`, -4214 | `08004`, -4499 | `08001`, -4499 | `08001`, -4222 |
| H2 | `28000`, 28000 | — | — | — |

Where a closed port and an unknown host report the same values, check name
resolution and reachability from the worker's host. A TLS failure reports a
connection state as well (PostgreSQL `08004` when the server does not offer TLS,
SQL Server `08S01` for an untrusted certificate). The full driver message remains
available where the driver or the application's connection pool logs it; for
example the MariaDB driver logs access-denied and unknown-database errors at WARN.

## Erase worker data

The erasure service deletes the conversations of the requested process instances, their copied
conversations at any depth, and their audit records. Shared process locks and erasure tombstones
prevent a turn already waiting on a model from later recreating erased conversation or audit content.
Tombstones retain engine process ids, not conversation content. To erase called process instances,
include their process ids as well. Engine history must be deleted separately through engine APIs.

### Erasure tombstones

A process instance can keep running after its agent data is erased, and a turn may be calling the
model at that moment. Without a tombstone, that turn (or its retry) would write the conversation and
audit records back. Every write checks the tombstone first and stores nothing for an erased process
instance.

The cleanup removes a tombstone once engine history shows that the process instance ended longer
than `memory.jdbc.retention` ago. Without that proof (history level `none`, history already removed,
an instance hidden from the worker's account, or audit enabled without JDBC memory) tombstones are
kept indefinitely. To limit how long they are kept, set:

```yaml
eximeebpms:
  connectors:
    aiagent:
      jdbc:
        erased-mark-retention: 365d
```

The retention counts from the latest erasure of the process instance (erasing it again restarts it)
and is unset by default. Set it longer than any process instance with an agent runs: once the
tombstone is gone, a process instance that is still running may store new agent data again. Erased
data is never restored.

The HTTP endpoint exists only when JDBC memory or audit is enabled (otherwise it
returns 404 whatever the access setting). It is **disabled by default**, and a global
`management.endpoints.access.default` does not enable it. To enable it, set both:

```properties
management.endpoint.aiagentdata.access=unrestricted
management.endpoints.web.exposure.include=health,info,prometheus,aiagentdata
```

Then `POST /actuator/aiagentdata` with a JSON body such as:

```json
{"processInstanceIds":"process-id-1,process-id-2"}
```

Empty ids are HTTP 400. Repeating an erasure is harmless. The explicit
`management.endpoint.aiagentdata.access` property is required even when global
Actuator defaults allow unrestricted access. Exposure alone does not enable it.

### Who may call the endpoint

The bundle answers `aiagentdata` only to a user with the `data-erasure` role. A request without
valid credentials gets `401`, an authenticated user without the role gets `403`. Reading the
catalog of providers (`aiagentcatalog`) is a separate role, `catalog`, and never allows erasing.
Other Actuator paths (health, prometheus) keep their own policy.

| Property | Default | Meaning |
| --- | --- | --- |
| `eximeebpms.connectors.management.roles.data-erasure.groups` | `eximeebpms-admin` | Engine groups (or token claim values) that hold the role; an empty list gives it to no one |
| `eximeebpms.connectors.management.roles.catalog.groups` | `eximeebpms-admin` | The same for the catalog role |
| `eximeebpms.connectors.management.basic.enabled` | `true` | HTTP Basic with an engine user; `false` leaves only OIDC |
| `eximeebpms.connectors.management.oidc.groups-claim` | `groups` | Token claim whose values are matched against the group lists |
| `spring.security.oauth2.resourceserver.jwt.issuer-uri` | Unset | Switches OIDC bearer tokens on |
| `spring.security.oauth2.resourceserver.jwt.audiences` | Unset | Required with the issuer: a token for another application is refused |
| `spring.security.oauth2.resourceserver.jwt.jwk-set-uri` | Unset | Optional key location; the issuer's discovery document is used otherwise |

Both management endpoints are web-only and unavailable through JMX.
A login waits at most 3 seconds for a check of the same account. If the engine
fails, new checks for that account pause for two seconds. The worker remembers
up to 10 000 user names. When the table is full, names the engine does not know are
dropped first, and the failure count of an engine user is never dropped, so a flood of
random user names cannot reset it. To tell them apart, the worker asks the engine after a failed
login whether the user exists (`GET /user/count?id=`). If the engine cannot answer, the
worker logs a warning, and until it can, a flood may reset the count of a user who is not
yet refused. Busy accounts, and new names while nothing can be dropped, receive HTTP 503.

**HTTP Basic with an engine user.** The worker asks the engine to check the password
(`POST /identity/verify`) and reads the user's groups (`GET /group?member=`), using the account the AI
agent uses for the engine's REST API: `eximeebpms.connectors.aiagent.engine-rest.username` when set,
otherwise the worker's own engine account. If `engine-rest.base-url` points to another origin (scheme, host or port), set the username
too: the worker does not send its own account there. The account needs `READ` on `USER` and on `GROUP` besides what the agent already needs.
Without `READ` on `USER` every login is answered `503` and the worker logs the missing permission.
Without `READ` on `GROUP` logins succeed but the engine returns no groups, so nobody gets a role
and every request is `403`. Notes:

- The engine's built-in administrators group is `eximeebpms-admin`. An engine with other
  `adminGroups` or `adminUsers` needs those groups listed in the role properties too, since they
  cannot be read over REST.
- A successful check is cached for 60 seconds. A changed password, a removed group membership or a
  locked user keeps working for up to that long.
- After three failed logins for one user name (case-insensitive) within an hour, the worker
  refuses that user name for one hour without asking the engine. This makes it much harder for strangers to lock
  engine administrators out, but not impossible: about three failures an hour still reach the engine, and
  its default limit is 10. Keep the management port on an internal network or behind a reverse proxy that
  limits the request rate. It also lets a stranger block this user's login to the endpoint for
  an hour. A successful login checked by the engine clears the count, one answered from the cache does not. The counter lives in each worker instance.
- A user without an engine password (for example one known only through single sign-on) cannot use
  Basic. Use OIDC for such users.
- The password travels on to the engine: use an `https` engine URL outside a trusted network.

**OIDC bearer tokens.** Concurrent requests during discovery receive HTTP 503.
After failed discovery the worker waits two seconds before retrying on demand.
The token type may be absent, `JWT`, `at+jwt` or `application/at+jwt`.

Set the issuer and at least one audience. Without `jwk-set-uri` the worker
reads the issuer's discovery document, `<issuer>/.well-known/openid-configuration`, which must name
the same issuer. A token must carry `exp` and `aud` and be signed with RS, PS or ES 256, 384 or 512.
Roles come from the token claim named by `groups-claim`, which must be a JSON array of strings, and
are matched against the same group lists. Keycloak's group membership mapper puts group paths such as
`/modelers` in the claim and Entra ID puts group object ids, so list the values your provider
sends. A request with a bearer token is never retried as Basic; an invalid, expired, unsigned-by-a-known-key
or foreign-issuer or -audience token gets `401`. With an issuer but no audience, the worker logs a
warning and refuses every token. The worker keeps the issuer's key set cached and refetches it at
most every 30 seconds, so a token signed by a key that was just added can get `401` for up to that
long. A token needs no engine password, so it never touches the engine's lockout.

**Fail closed.** An engine or identity provider that cannot be reached gives `503`, never `401` and
never access. With Basic switched off and no OIDC issuer, both endpoints stay closed to everyone
and the worker logs a warning at startup; so it does for a role with no groups. Expose the
Actuator port to an internal network only.

**Upgrade note.** Bundles that already expose `aiagentdata` must now log in as described above.
With HTTP Basic, the engine account named above also needs `READ` on `USER` and `GROUP`; OIDC does
not use it. Before you switch erasure traffic to the upgraded bundle, check the login and the role,
for example with a `POST` of `{"processInstanceIds":""}`: `400` means that both are right and nothing
is erased, `401` a wrong login, `403` a missing role. An application that embeds the Spring
Boot starter instead of the bundle brings its own security: the starter adds none.

## Schema 2: kept completions and complete audit texts

Connectors 1.3.0 adds migration `V2__pending_and_full_content.sql` for every
supported dialect. It creates `<prefix>PENDING_COMP` and `<prefix>ITEM_CONTENT`;
existing schema-1 tables and their data remain unchanged. Upgrade the worker
schema before starting a 1.3.0 worker with `schema-update=false`. The migration
is additive, so older workers can still use the schema, but they do not provide
result reuse or full-content capture. Engine database ERDs are unchanged: these
are separate worker tables.

For a manual upgrade from schema 1, use the matching 1.3.0 SQL archive and the
manual procedure above. The current schema also includes V3. From schema 1,
apply V2 followed by V3 for the database and prefix, then run
`register-applied --from 1 --to 3 --confirm` and `validate`. From schema 2,
apply only V3 and use `register-applied --from 2 --to 3 --confirm`.
Do not rerun migrations already applied.

`PENDING_COMP` saves each generated completion before its first send, so the
result exists before the engine can expose an incident or the worker can restart. It works with either JDBC memory or JDBC
audit, including agents whose conversation uses variable storage. Reuse requires
the same task id and inputs. Confirmed accepted or obsolete results are removed;
stale results and process-instance erasure also remove pending rows. If the
engine commits the completion but its HTTP response is lost, the completed task
will never return to the worker. Its row can therefore remain until retention
or explicit erasure, with the full answer even at audit level `metadata`.
It is not a permanent archive of answers.

At audit level `content`, `ITEM_CONTENT` keeps gzip-compressed UTF-8 text for
history items exceeding `audit.max-content-size` (default 4000 characters).
Its id is the history item id, and both rows are written in one transaction.
Shorter texts stay in the history row. Full-text retention defaults to
`audit.retention` (90 days); `audit.content-retention` can shorten it, but final
assistant answers always follow the audit retention. Erasure removes both rows.
At `metadata` no prompt/result text is stored.

Reading is a separate opt-in from erasure. In addition to enabling and securing
`aiagentdata`, set `eximeebpms.connectors.aiagent.audit.read-enabled=true`
(default `false`) and enable JDBC audit. Then read
`GET /actuator/aiagentdata/{processInstanceId}`. Existing erasure-only
configuration leaves GET disabled (HTTP 400). It returns history items with
available full texts decompressed; after shorter content retention expires,
the stored preview remains. The read operation does not enable the endpoint
implicitly. Treat its output as sensitive business data.

### Erasure while schema-1 and schema-2 workers coexist

Before a rolling upgrade, route every `aiagentdata` erasure request to a
schema-2 or newer worker with all JDBC features holding the instance's data
enabled. Disable `aiagentdata` on schema-1 workers with
`management.endpoint.aiagentdata.access=none`. Also set their
`eximeebpms.connectors.aiagent.jdbc.cleanup.enabled=false` for the duration
of the rollout; keep cleanup enabled on V2 workers. Restore the normal cleanup
configuration after all workers are upgraded.

V1 workers do not know `PENDING_COMP` or `ITEM_CONTENT`: their erasure can
report success while leaving these rows, and their cleanup does not account
for them when removing erasure marks. V2 excludes marked instances from pending
result reuse and audit reads, and its cleanup removes marked pending rows and
full texts whose history items disappeared. This protects reads while remnants
are being removed; it does not make V1 an adequate erasure endpoint.

Repeat through V2 any erasure served by V1 after V2 data was written. If a V2
erasure worker is not yet available, pause erasure requests during the upgrade.

## Schema 3 and configured provider references

`V3__provider_reference.sql` adds nullable `PROVIDER_REF_` columns to
`INSTANCE` and `HISTORY_ITEM`. Existing rows retain their values and have a
null reference. New named-provider calls record the configured provider name.
Inline calls have a null reference. The migration is additive. Earlier workers
can use the schema but leave these columns empty on their history rows.

Drain and stop older audit writers before starting workers that write provider
references. During a mixed deployment, an older worker may overwrite the model
and provider type in `INSTANCE` while leaving a previous reference in place.
Use `HISTORY_ITEM` for individual calls and treat absent references as unknown.
