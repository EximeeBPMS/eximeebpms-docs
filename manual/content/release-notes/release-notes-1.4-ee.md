---

title: "EximeeBPMS 1.4.x Enterprise Edition Release Notes"
description: "Enterprise engine 1.4.5-ee: schema migration at start and a migration tool, REST API v2, definition authorizations by key, batch job permissions, long String variables, ad-hoc subprocess migration, request size limits and component updates."
weight: 1

menu:
  main:
    name: "1.4.x EE"
    identifier: "release-notes-1.4-ee"
    parent: "release-notes"

---

**Edition:** Enterprise &nbsp;|&nbsp; **Baseline:** [EximeeBPMS 1.4.0 CE]({{< ref "/release-notes/release-notes-1.4.0.md" >}})

---

## Unreleased

- Enterprise Run adds `--mcp` and Spring Boot servlet applications can add the MCP starter. Both are off by default. See the [MCP server]({{< ref "/user-guide/mcp-server.md" >}}) guide for setup, authentication and the `/mcp/full` profile.
- The OpenAPI document requires `name` for `POST /signal` and describes pagination for `POST /history/external-task-log`. Regenerated clients can have different method signatures.
- The MCP modules use Apache HttpClient 5.7.
- [Engine information]({{< ref "/reference/rest/overview/_index.md#engine-information" >}}) is available through `GET /v2/info` for the default engine and `GET /engine/{name}/v2/info` for a named engine. The response includes build and runtime details, history event support and configuration. With authorization enabled, the request must be authenticated and the user must be an administrator or have `READ` on `SYSTEM`.
- **Breaking.** When the engine enforces the permission to create the instance at a process start, it checks only **Create Instance** on the process definition key or `*`; **Create** on Process Instance is no longer checked (the other checks of starting or restarting are unchanged), so a start no longer needs a Process Instance permission that the Cockpit cannot grant. A revoke of **Create** on Process Instance `*` is no longer checked when a user starts an instance: take **Create Instance** on the definition away instead. The engine start logs `ENGINE-03191` for such revokes when authorization is enabled; the query that finds them is in [Authorization Service]({{< ref "/user-guide/process-engine/authorization-service.md#start-process-instance" >}}). Admin no longer offers **Create** for process instances.
- The **Report** and **Dashboard** resource types are deprecated, as **Optimize** already was: the engine checks no permission on them. The administrator setups no longer grant them, and `GET /authentication/me/permissions` leaves them out unless requested. Existing authorizations stay; no operation checks a permission on them directly (a revoke among them can still switch on revoke checks for its user in the revoke check mode `auto`). See [Resource types the engine does not check]({{< ref "/user-guide/process-engine/authorization-service.md#unchecked-resources" >}}).
- **Breaking, security.** A batch now authorizes every item with the permissions of the user who created it, for every batch type: **Create** on Batch no longer lets a batch change items the creator could not change one by one. Refused items are skipped and recorded in the new table `ACT_HI_BATCH_SKIPPED_ITEM` (`GET /history/batch/skipped-item`); `batchItemAuthorizationEnabled=false` restores the earlier behavior. See [Batch Item Authorization]({{< ref "/user-guide/process-engine/batch.md#batch-item-authorization" >}}) and [Security Notice EXBPMS-23](/security/notices/#notice-exbpms-23).
- The optional [business key uniqueness plugin]({{< ref "/user-guide/process-engine/business-key-uniqueness.md" >}}) keeps business keys unique across process instance hierarchies, definitions and tenants. Run, Tomcat and WildFly ship it unregistered. A refusal returns `409 Conflict` with `businessKeyAlreadyExists`.
- **Upgrade.** Every schema now contains the table `ACT_GE_BUSINESS_KEY_LOCK`, also when the plugin is not registered. With `databaseSchemaUpdate=false` or `validate`, the engine refuses to start (`ENGINE-03056`) until both patch scripts ending in `1.4.5_to_1.4.6_3.sql` and `_4.sql` are applied. Apply them before replacing the engine.
- **Security, upgrade.** The [Kafka publisher]({{< ref "/user-guide/process-engine/business-events.md#kafka" >}}) uses `kafka-clients` 4.4.0 on Tomcat and WildFly too, instead of 3.9.2 and 3.9.1. Check before upgrading: the brokers run Kafka 2.1 or later, `kafka.bootstrap-servers` contains no empty entry, such as a trailing comma, and on Tomcat SASL/OAUTHBEARER with Kafka’s built-in `OAuthBearerLoginCallbackHandler` has [two more settings]({{< ref "/user-guide/process-engine/business-events.md#kafka-sasl" >}}). Remove `.secured` from the old handler package name. If your application adds the plugin directly, make the same checks when upgrading the client. See [Kafka’s upgrade notes](https://kafka.apache.org/44/getting-started/upgrade/) for other settings. Run has shipped 4.4.0 since 1.4.5-ee. See [Security Notice EXBPMS-24](/security/notices/#notice-exbpms-24).
- Tomcat includes `lz4-java` again. The Kafka publisher can send events with its default compression without a `kafka.client.compression.type` override.
- On WildFly, the Kafka publisher can now log in to the brokers with [SASL PLAIN and SCRAM]({{< ref "/user-guide/process-engine/business-events.md#kafka-sasl" >}}). Before, the engine did not start with such a configuration.
- **Security, upgrade.** [Script Guard]({{< ref "/user-guide/process-engine/script-guard.md#dmn-decisions" >}}) checks scripts and JUEL expressions in DMN decisions; before, a forbidden JUEL expression in a decision ran. At deployment it now also checks execution listeners on every element, conditional events, nested parameters and connector parameters. In `ENFORCE` mode, a decision with a forbidden expression fails when it is evaluated, and a deployed process definition with a forbidden script missed until now no longer loads. To find both first, run the new version in `AUDIT` mode and read the violations, then return to `ENFORCE`. In `AUDIT` mode, every forbidden expression records a violation each time it is evaluated.
- **Security, upgrade.** The Script Guard rules also match more spellings of the calls they block. In `ENFORCE` mode, a script that passed until now can be blocked. The allowlist also applies to a process whose key is so long that its definition ID does not contain it.
- **Breaking, security, upgrade.** Script Guard now also checks [which Java classes and members a script or expression uses while it runs]({{< ref "/user-guide/process-engine/script-guard.md#runtime-check" >}}), in JUEL, FEEL, Groovy, JavaScript and FreeMarker, in processes, decisions, filters and queries. Variables, the engine's API, ordinary classes of the JDK and your application's own classes work as before. In `ENFORCE` mode, these are blocked by default: files, environment variables, Spring's `Environment`, network connections, threads, direct database access, reflection, internal classes of the engine, and every other class of a shipped library that is not on the list of allowed classes. [Check your processes before the upgrade]({{< ref "/user-guide/process-engine/script-guard.md#before-upgrade" >}}).
- **Breaking, security, upgrade.** In `ENFORCE` mode, Script Guard blocks the [shell task]({{< ref "/user-guide/process-engine/script-guard.md#shell-task" >}}). A deployed definition with one no longer loads, nor do the other processes in the same BPMN file, so their running instances stop. Put these processes on the allowlist before the upgrade, or set `rule-actions.shell-task` to `allow` in the configuration of the new version.
- **Breaking, security, upgrade.** In `ENFORCE` mode, Script Guard blocks scripts in [languages that it cannot check]({{< ref "/user-guide/process-engine/script-guard.md#unchecked-languages" >}}), such as Python and Ruby, and in script engines that an application brings itself. The group `unchecked-languages` in `rule-actions` allows them.
- **Behavior change.** In [Groovy]({{< ref "/user-guide/process-engine/script-guard.md#groovy" >}}) scripts, `Eval`, `GroovyShell`, `ConfigSlurper`, template engines and a `package` line are refused, and `@CompileStatic` and `@Grab` have no effect. In [JavaScript]({{< ref "/user-guide/process-engine/script-guard.md#javascript" >}}), `AUDIT` does not record every forbidden use, so test such scripts in `ENFORCE` mode too.
- In a FEEL expression, a call such as `execution.getVariable("amount")` now finds the method that fits the arguments if several methods of the Java object have this name. Before, FEEL knew only the one that the JVM listed first, so the same call could work after one start of the engine and fail after the next.
- New settings for Script Guard: [`allowed-classes` and `rule-actions`]({{< ref "/user-guide/process-engine/script-guard.md#runtime-settings" >}}) open single classes or whole groups, and [`stored-configuration`]({{< ref "/user-guide/process-engine/script-guard.md#stored-configuration" >}}) decides whether the mode in the database or the configured one counts.
- **Upgrade.** On WildFly, the Script Guard mode and allowlist stored in the database now count, as on Tomcat. Check a mode stored there earlier before the upgrade. `PUT /script-security/config` answers `400` where a stored mode has no effect.
- Every engine, also on WildFly, Quarkus and plain Spring, stores Script Guard violations in `ACT_RU_SCRIPT_VIOLATION`. With `databaseSchemaUpdate=false`, an engine does not start without this table unless its mode is `DISABLED`.
- Script Guard keeps the violation, and its business event, of a script it blocks inside an engine command. Before, both were rolled back with the command.

---

## 1.4.5-ee {#145-ee}

**Release date:** 11.12.2026

Engine changes since **1.4.4-ee**. Read [Breaking and behavior changes](#145-breaking) and
[Database and upgrade](#145-upgrade) before upgrading: this release adds a schema change, checks
definition authorizations and batch job operations differently, and replaces a jar on Tomcat.

### Highlights {#145-highlights}

- **The engine can migrate its own schema.** `database.schema-update=auto` brings an existing schema up to date at engine start; the `schema-migrate` tool previews and runs the same steps as a pre-upgrade job.
- **REST API v2** starts with `POST /v2/process-definitions/search`: one row per definition with its running instances and open incidents, in one call.
- **Instance reads filter by `LIKE` pattern**, incident reads can return related details, and runtime process instances carry `startTime`.
- **Definition authorizations are checked by key.** An authorization naming a definition id no longer grants access.
- **Operations on a batch's jobs require `UPDATE` on the batch** ([Security Notice EXBPMS-22](/security/notices/#notice-exbpms-22)).
- **Long `String` variables** above the column limit are stored and stay plain strings.
- **Ad-hoc subprocesses:** a worker can await several tool results in one turn, and instances with an active ad-hoc subprocess can be migrated.
- **Limits that stop runaway load:** a log and optional size limit for large HTTP requests, a cap on executions per process instance, and a bounded cache for process definition descriptions.
- **Business events:** several events per publisher call, and a backoff while publishing keeps failing.
- **Updated components:** FEEL 1.22.1, Spring Boot 4.2.0, Tomcat 11.0.29, WildFly 42.0.1.Final, Jackson 2.23.0, Cockpit UI 0.14.0.

### Breaking and behavior changes {#145-breaking}

- **Breaking.** An authorization on a process definition, decision definition or decision requirements definition grants access only through the definition **key** or `*`. A definition id (or, on a process definition, a job definition id) as the resource id no longer grants access; the default check mode used to match it when listing, but no single check did. The engine start logs `ENGINE-03180` for such authorizations when authorization is enabled. Grant the key or delete the authorization; the query that finds them is in [Authorization Service]({{< ref "/user-guide/process-engine/authorization-service.md#definition-key-only" >}}).
- **Breaking.** The default authorization check compares a resource id only with the column of its own resource type, as `authorizationCheckRevokes=always` did: a process instance authorization whose resource id is a process definition key no longer grants every instance of that definition, and a process definition authorization with an instance id no longer grants that instance. See [Authorization Service]({{< ref "/user-guide/process-engine/authorization-service.md#definition-key-only" >}}).
- Deleting, retrying (also asynchronously), executing, suspending or activating the seed, execution and monitor jobs of a batch, changing their priority or due date, and retrying, suspending, activating or changing the priority of their job definitions require **Update** on the batch, as suspending the batch does. Suspending or activating jobs by a batch job definition previously required global **Update** on Process Instance; that grant is now replaced by **Update** on Batch and no longer suffices on its own. Most other operations previously required no permission on the batch. Grant **Update** on the Batch Resource to whoever manages batch jobs. See [Security Notice EXBPMS-22](/security/notices/#notice-exbpms-22) and [Authorization Service]({{< ref "/user-guide/process-engine/authorization-service.md#read-update-create-delete" >}}).
- An unknown `databaseSchemaUpdate` value now stops the engine start (`ENGINE-03154`) instead of being ignored. Valid values are `false`, `true`, `create`, `create-drop`, `drop-create`, `auto`, `validate` and `off`. `off` (no check) replaces `NO_CHECK` and `noop`, both still accepted with a warning. In YAML, quote it: `'off'`. See [Values of `databaseSchemaUpdate`]({{< ref "/installation/database-schema-migration.md" >}}#values-of-databaseschemaupdate).
- Value queries do not match a `String` variable stored above the column limit. `variableValueEquals` with a literal above the limit, and `<` or `>` comparisons with one, fail with `ENGINE-03172` instead of returning an empty list; REST clients filtering by such a value get an error instead of `[]`. See [Long strings]({{< ref "/user-guide/process-engine/variables.md#long-strings" >}}).
- A task description above the database column limit is stored truncated, with `… [truncated]` and warning `ENGINE-03188`, instead of failing task creation. `eximeebpms.bpm.task-description.overflow=fail` refuses it. A description set through the API or REST above the limit is refused (`ENGINE-03190`, 400). See [Description]({{< ref "/reference/bpmn20/tasks/user-task.md#description" >}}).
- An unchanged value of a read-only form field, also multi-line or long, no longer fails with `validation of readonly failed` and is not written again; any other value, or a null, no longer changes the field. An existing variable of a read-only field is also kept when the form leaves the field out, instead of being replaced by the field's default value, which changes the behavior of fields with a `defaultValue`. A custom validator registered under the name `readonly` keeps its own semantics.
- Run serves `/actuator/prometheus` without a login when `eximeebpms.bpm.run.auth.enabled` is `false` (the default; `production.yml` sets `true`), including with `--webapps` only, where the endpoint is enabled. 1.4.3-ee and 1.4.4-ee always required a login. With `true`, which also requires HTTP Basic authentication for the REST API, metrics still require a login and group `metricsreader` or engine administrator privileges. Web application login requirements are unchanged. Other Actuator endpoints except `health` still require an engine administrator. See [Application Monitoring]({{< ref "/user-guide/process-engine/application-monitoring.md#http-export-and-authentication" >}}).
- The demonstration keystore bundled with Run (`configuration/keystore/keystore.p12`) now uses alias and passwords `eximeebpms` instead of `camunda`, and holds a new self-signed RSA 3072 certificate for `localhost` and `127.0.0.1`. If you kept a `production.yml` that points at the bundled keystore with `camunda`, change the three values to `eximeebpms`; a configuration with its own keystore is unaffected. The demonstration key is public: do not use it in production. See [HTTPS]({{< ref "/user-guide/eximeebpms-bpm-run.md#https" >}}).
- Spring Boot 4.2 makes embedded Tomcat send relative `Location` headers on redirects, in the starters and Run. Set `server.tomcat.servlet.use-relative-redirects=false` to restore absolute URLs.
- The internal dependencies BOM (`eximeebpms-core-internal-dependencies`) no longer manages BouncyCastle 1.70 (`bcprov-jdk15on`, `bcprov-ext-jdk15on`, `bcpg-jdk15on`); these dependencies were unused. A project that imported the BOM only for those versions must declare them itself.
- On WildFly 42.0.1.Final, RESTEasy 7.0.6.Final answers exceptions other than `WebApplicationException` with an empty HTTP 500 from its default exception mapper (CVE-2026-120971), and CDI no longer injects `@*Param` values or `@Context` members. A deployed application that needs an error body registers its own `ExceptionMapper`; the engine REST API already does.
- Business events: a non-positive `dispatch-interval-ms` stops the engine start, and the Kafka publisher's default `linger.ms` is now `0`; see [Business events](#145-events).
- The FEEL engine ships as a different artifact, see [DMN and FEEL](#145-feel).

### Database and process engine {#145-engine}

- **Schema migration at engine start.** `database.schema-update=auto` applies every missing upgrade step, indexes included, under a cluster-wide lease; the removal of CMMN needs `schema-update-allow-destructive-steps`. `validate` refuses a start on an outdated schema without changing it, and `false` now warns about one. See [Database Schema Migration]({{< ref "/installation/database-schema-migration.md" >}}).
- **`schema-migrate` tool** (Run, Tomcat, WildFly and the Docker image) with `migrate`, `preview` (the SQL, for review by a DBA), `status` and `unlock`, for production rollouts as a pre-upgrade job. It also creates the schema of an empty database. The Java API `SchemaMigration` offers the same operations. See [Production rollout]({{< ref "/installation/database-schema-migration.md" >}}#production-rollout).
- **Long `String` variables.** A `String` variable above the `TEXT_` limit (4000 characters, 2000 on Oracle) is stored in `ACT_GE_BYTEARRAY` and stays a plain string; there is no schema change. Switch it off with `eximeebpms.bpm.string-variable.long-values-enabled=false`. Finish a rolling update first: an older engine fails with `ENGINE-03040` on such a variable. See [Long strings]({{< ref "/user-guide/process-engine/variables.md#long-strings" >}}).
- **Process instance start time.** Runtime process-instance responses include `startTime`, and lists can sort by it. Unless the instance id is already a sort key, the engine adds it as the last one, so pages stay stable. The 1.4.5-ee migration [fills it from history]({{< ref "/installation/database-schema-migration.md" >}}#runtime-process-instance-start-time) for existing instances when history is available.
- Process-definition queries return descriptions without retaining full BPMN models in the deployment cache. The description text is kept in a bounded cache, limited by `processDefinitionDescriptionCacheCapacity` (default `cacheCapacity`) and `processDefinitionDescriptionCacheMaxCharacters` (default 1,048,576); `0` disables it. Large result lists may still allocate resource bytes until the command completes. Before, with hundreds of versions this could exhaust the heap.
- Optional `bpmnModelInstanceCacheCapacity` sizes BPMN models independently. Unset inherits `cacheCapacity`; explicit values must be positive. See [Deployment Cache]({{< ref "/user-guide/process-engine/deployment-cache.md" >}}) for configuration and tradeoffs.
- Optional `maxExecutionsPerProcessInstance` (off by default) stops a process instance from growing without bound: when it already holds that many executions, creating another concurrent execution fails with `ENGINE-03181`. The limit is approximate. See the [engine configuration]({{< ref "/reference/deployment-descriptors/tags/process-engine.md" >}}).
- Deploying a model logs a warning when a non-interrupting boundary event leads back to the activity it is attached to. The model still deploys; see [Timer Events]({{< ref "/reference/bpmn20/events/timer-events.md" >}}).
- Duplicate filtering on deployment compares only deployment resources with the previous deployment. On PostgreSQL with many variable and history byte arrays it could read the whole `ACT_GE_BYTEARRAY` table and delay deployments waiting for the deployment lock.

### REST API and queries {#145-rest}

- **REST API v2.** `POST /v2/process-definitions/search` is the first operation of the new API; v1 is unchanged and not deprecated. It returns one row per key and tenant with the running instances and open incidents the user may read, supports filters and sorting by the counts, and reports `page.totalItems`. Java API: `ManagementService.createProcessDefinitionSummaryQuery()`. See [REST API]({{< ref "/reference/rest/overview/_index.md" >}}).
- **`LIKE` filters.** Runtime and historic process instance reads filter by pattern on process definition key, process definition id, process instance id and tenant id; the runtime read also on process definition name. Java API `…Like` methods, REST list, count, `orQueries` and query-selected operations. The historic key pattern also finds instances of a deleted deployment.
- **Incidents with related details.** Runtime incidents return the process definition key. With `withRelatedDetails=true` (REST `GET /incident`, `/incident/{id}`, `/history/incident`; Java `withRelatedDetails()`) incident reads add activity names and, for propagated incidents, the root cause's message, job or external task and process instance, if the user may read it. A definition whose BPMN does not parse gives no names and warning `ENGINE-26002`. See [Reading Incidents with Related Details]({{< ref "/user-guide/process-engine/incidents.md#reading-incidents-with-related-details" >}}).
- The OpenAPI document listed `"tenantId "`, with a trailing space, among the `sortBy` values of `GET /process-definition`, so a generated client sent a value the endpoint rejects. It now lists `tenantId`.

### Business events {#145-events}

- The business-event dispatcher can hand several events to the publisher in one call: `events-per-publish` (Spring Boot `eximeebpms.bpm.business-events.events-per-publish`, plugin `eventsPerPublish`), default `1`; below `1` the engine does not start (`ENGINE-00024`). The `BusinessEventPublisher` SPI gets a default `publishAll`, so existing publishers need no change. With a value above `1`, a consumer may see later events first and may receive duplicates. The `kafka` publisher sends them without waiting for each acknowledgement, its `request.timeout.ms` and `delivery.timeout.ms` defaults are aligned with `kafka.send-timeout-ms`, and its default `linger.ms` is now `0` (before: `5`), which speeds up single-event publishing; `kafka.client.linger.ms=5` restores the old value. New meters `eximeebpms.business.events.publish.request` and `.publish.request.events`. See [Several Events per Publisher Call]({{< ref "/user-guide/process-engine/business-events.md#several-events-per-publisher-call" >}}).
- While a business event keeps failing to publish, the scheduled delay before each retry doubles from `dispatch-interval-ms` up to the new `dispatch-max-backoff-ms` (default 5 minutes). With business events enabled, a `dispatch-interval-ms` of 0 or below now stops the engine start (`ENGINE-00028`). With the backoff on, `dispatch-max-backoff-ms` caps the scheduled wait before the next attempt, so after an outage of the receiving system that wait can still be that long, and the running batch and scheduling latency can add time; with the backoff off (a maximum at or below the interval), the scheduled delay stays at `dispatch-interval-ms`. Base alert thresholds on `eximeebpms.business.events.dispatch.last.activity.age.seconds` on the larger of `dispatch-interval-ms` and `dispatch-max-backoff-ms`, plus a batch's duration and scheduling latency; rolled-back batches do not refresh it. See [Backoff After Repeated Failures]({{< ref "/user-guide/process-engine/business-events.md#backoff-after-repeated-failures" >}}).

### Ad-hoc subprocesses {#145-adhoc}

- A worker-driven ad-hoc result may declare the flows it activates awaited (`awaitedFlows`: `ADD`, `KEEP`, `CLEAR`): their completions create one turn after the last, unless a turn task is open. Java API, REST and Java client; older engines reject the property. See [Awaiting several results]({{< ref "/reference/bpmn20/subprocesses/ad-hoc-subprocess.md#awaiting-several-results" >}}).
- Process instances in which an ad-hoc subprocess is active can be migrated, with their open decision task, inner flows, event subprocesses, pending jobs and variables. The ad-hoc subprocess must keep its mode, output collection and flow scope; its id may change. Until now such a migration was rejected. With removal-time strategy `start`, history written after a process instance's history update in the same transaction, such as a migration's, now gets its removal time. See [Process Instance Migration]({{< ref "/reference/bpmn20/subprocesses/ad-hoc-subprocess.md#process-instance-migration" >}}).

### Web applications, Run and distributions {#145-webapps}

- **Large HTTP requests are logged.** A request whose body reaches 1 MB is logged as a warning (`ENGINE-REST-REQ001` when it starts, `ENGINE-REST-REQ002` when it ends) on Run, Spring Boot, Tomcat and WildFly. Configure it through `eximeebpms.bpm.large-request.*` or the `web.xml` init-parameters. The optional `max-size` rejects a larger declared `Content-Length` with 413 before the body is read. See [Large Requests]({{< ref "/user-guide/large-requests.md" >}}).
- The bundled Cockpit UI moves from 0.13.0 to 0.14.0, preserving support for custom context paths and servlet mappings. With the Spring Boot OAuth2 integration, Cockpit now offers SSO login and returns to `/eximeebpms/cockpit/` afterwards; before, it offered only local login and its SSO link redirected in a loop. A `spring.main.sources` workaround that registers `EmbeddedCockpitOAuth2Configuration` is no longer needed.
- Tasklist's Description tab preserves line breaks and spacing in task descriptions, while wrapping long text to fit the panel. Forms no longer send back text whose line breaks the browser altered.

### DMN and FEEL {#145-feel}

- The DMN FEEL engine moves from 1.19.3 to 1.22.1. It adds the functions `to json()`, `from json()` and `from base64()`, and `date and time()` accepts date-times with a zone ID. External Java functions stay disabled.
- **The FEEL engine now ships as `org.eximeebpms.bpm.dmn:eximeebpms-feel-engine` instead of `org.camunda.feel:feel-engine`**, with Scala, Jackson and the other libraries it needs relocated into it, so it neither clashes with the application's own Jackson nor follows the Jackson version FEEL declares. The `scala-shaded` jar of FEEL 1.22.1 bundles an unrelocated Jackson 2.22.1 with known high-severity advisories (GHSA-cxp5-3px4-pw24, GHSA-7hhh-6rmp-j9qf, fixed in 2.22.3); the new jar uses Jackson 2.23.0. On Tomcat the jar is `lib/eximeebpms-feel-engine-<version>.jar`: when you replace jars by hand, delete the old `feel-engine-*-scala-shaded.jar` from `lib`. On WildFly the module is `org.eximeebpms.bpm.dmn.eximeebpms-feel-engine`; the old module name `org.camunda.feel.feel-engine` remains as an alias.

### Security {#145-security}

- **Batch jobs:** operations on a batch's jobs and job definitions no longer work for any authenticated user; they require **Update** on the batch. See [Security Notice EXBPMS-22](/security/notices/#notice-exbpms-22).
- **WildFly 42.0.1.Final** with WildFly Core 34.0.1.Final, whose RESTEasy changes error responses, see [Breaking and behavior changes](#145-breaking).
- **Web applications:** fast-xml-parser 5.12.1, fixing CVE-2026-141469. Their XML form-value validation calls the affected attribute scanner, so specially crafted XML could take excessive time to validate in the browser.
- **FEEL:** the Jackson bundled with FEEL is 2.23.0, see [DMN and FEEL](#145-feel).
- Frontend development tooling uses css-what 8.1.0, fixing CVE-2026-141401, CVE-2026-141400 and CVE-2026-141399. The dependency is used by webpack error formatting and is not shipped in the application.

### Component updates {#145-components}

Spring Boot 4.2.0 and Spring Framework 7.1.0 (the starters, Run and monitoring; Groovy stays at the engine's 5.0.8), Micrometer 1.18.0 in monitoring, Apache Tomcat 11.0.29, WildFly 42.0.1.Final, Jackson 2.23.0, Logback 1.6.8 and SLF4J 2.0.20 where the engine manages them, and FEEL 1.22.1.

Since Micrometer 1.18 a registry's naming convention is applied to tag values too, so a Prometheus registry whose custom `NamingConvention.tagValue` rewrites values exports the rewritten label values too. Logback's `JsonEncoder` now writes nulls, numbers and booleans as JSON values. See [Tech Stack]({{< ref "/introduction/tech-stack.md" >}}).

### Database and upgrade {#145-upgrade}

- A schema upgrade is required: `ACT_RU_EXECUTION.START_TIME_` is a new column, with an index for lists sorted by start time, and the upgrade fills it from history. Apply it with the 1.4.4-to-1.4.5 patch script, the Liquibase changelog, `schema-migrate`, or `database.schema-update=auto`. See [Runtime process-instance start time]({{< ref "/installation/database-schema-migration.md" >}}#runtime-process-instance-start-time) for locking, large installations and recovery.
- Long `String` variables are on by default. Finish a rolling update first, because an older engine fails with `ENGINE-03040` on such a variable, or switch the feature off with `eximeebpms.bpm.string-variable.long-values-enabled=false` until all nodes are upgraded.
- Check the authorizations of your definitions and batches before the first start, see [Breaking and behavior changes](#145-breaking).

→ [Database Schema Migration]({{< ref "/installation/database-schema-migration.md" >}})

---

## 1.4.4-ee {#144-ee}

**Release date:** 23.11.2026

Engine changes since **1.4.3-ee**. The container images for this release ship the Java runtime
OpenJDK 25.0.5.1, which fixes [CVE-2026-114938](/security/notices/#notice-exbpms-21);
see that notice for the affected images.

### Highlights {#144-highlights}

- **Cockpit** bundled in Run, Tomcat, WildFly and Spring Boot at `/eximeebpms/cockpit/`, sharing the existing API, sessions and permissions.
- **Script Guard checks JUEL on every engine.** Run, Spring Boot, Spring XML, CDI and Quarkus now block matching JUEL expressions in `ENFORCE`, as Tomcat already did. Switch to `AUDIT` first to find them.
- **New databases store dates in UTC.** Existing databases keep the JVM time zone until migrated; UTC becomes mandatory in the next version.
- **Business events no longer loop.** The dispatcher marks published records processed on Spring Boot, Run and JTA-managed engines with JDBC batching.
- **Failing jobs reach their incident** even when the connection pool is exhausted.
- **Monitoring snapshots** count gauges in the database instead of loading every running instance into memory.
- **Security:** fast-xml-parser 5.12.0 in the web applications, and the Java runtime of the container images patched for CVE-2026-114938.

### Cockpit {#144-cockpit}

Enterprise bundles the new Cockpit at `/eximeebpms/cockpit/` in Run, Tomcat, WildFly and
Spring Boot. It shares the existing API, sessions and permissions, and keeps existing
addresses and redirects. An optional `eximeebpms.bpm.webapp.cockpit.config-file` configures
the engine, the API path and the login methods; active OAuth2 integration supplies SSO.
SSO returns to Cockpit after authentication, keeping the selected provider.

The Cockpit UI moves to 0.13.0, the first release whose archive carries the frontend's
third-party license notices, shipped as `cockpit-ui/3rdpartylicenses.txt`.

Startup failures in Run and embedded Spring Boot applications keep their cause, including
occupied ports and invalid servlet configuration. The engine no longer shades an unrelocated
Commons Logging copy that could hide these reports. Applications that relied solely on that copy
must declare Commons Logging explicitly.

→ [New Cockpit]({{< ref "/webapps/cockpit/new-cockpit.md" >}})

### Script Guard {#144-script-guard}

- For JUEL, on any engine, Script Guard matches the rules for constructs JUEL cannot name,
  such as `load(`, `HttpClient` or `metaClass`, only in string literals. Bean and method names
  such as `${orderService.load(execution)}` pass, while `getClass().forName('groovy.lang.GroovyShell')`
  is still caught. `ScriptSecurityRuleSet` has `validate(source, origin, language)` for this;
  JUEL uses language `juel`.
- On Run, Spring Boot, Spring XML, CDI and Quarkus, a JUEL expression that matches now fails
  with `ScriptSecurityException` in `ENFORCE`, the default. Set `AUDIT` first to find such
  expressions (on Run and Spring Boot with `PUT /script-security/config`). Engines without the
  database violation store report them in the log and to `ScriptViolationListener`s.
- The rules are read from `script-security-rules.txt`, shipped in the
  `eximeebpms-commons-script-guard-rules` jar: one rule per line (code, reason, regular
  expression) in the sections `[source]`, `[deny]` and `[host-class-lookup]`. The rules, their
  order and what they report are unchanged. A missing or malformed file fails initialization
  instead of evaluating scripts against an incomplete rule set.
- The reference cases of the rule set ship as `script-security-cases.json`, for external
  validators to test against.

→ [Script Guard]({{< ref "/user-guide/process-engine/script-guard.md" >}})

### Dates and time zones {#144-utc}

**New databases store dates in UTC; existing ones keep the JVM time zone until migrated**
(guide "Database Time Zone"; warning `ENGINE-03120` until then). This fixes duplicate external
task locks and early timers at the clock change. **UTC becomes mandatory in the next version.**
MySQL and MariaDB need the `1.4.3_to_1.4.4_2` patch. `databaseUtcDatesEnabled` only overrides
the automatic choice; `false` on a new database, which its creation marked UTC, stops the start
(`ENGINE-03123`).

→ [Database Time Zone: Migrating Dates to UTC]({{< ref "/update/database-time-zone.md" >}})
→ [Time zones]({{< ref "/user-guide/process-engine/time-zones.md" >}})

### Business events and jobs {#144-events-jobs}

- The dispatcher marks published records processed on Spring Boot, Run and JTA-managed engines
  with JDBC batching on (the default). The mark was discarded, so the same records were published
  again in an endless loop. Engines committing their own transactions, such as Tomcat, were not affected.
- A failing job reaches its incident even when the database connection pool is exhausted. Both
  `job:fail` (now with `jobRetries` `0`) and a failed repeating timer's next occurrence are written
  in the failure transaction.

→ [Business Events]({{< ref "/user-guide/process-engine/business-events.md" >}})

### Monitoring {#144-monitoring}

- Monitoring snapshots no longer load every running process instance, task, external task,
  incident and failed job into memory on each refresh. The gauges are counted in the database.
  On earlier releases, `eximeebpms.monitoring.snapshot.enabled=false` avoids the problem.
- Process-instance gauges (`eximeebpms.process.instances.running.total` and
  `…running.suspended.total`) carry `tenant.id` for instances of a tenant. Process-instance and
  failed-job series are now one per definition and tenant.

→ [Application Monitoring]({{< ref "/user-guide/process-engine/application-monitoring.md" >}})

### Ad-hoc subprocesses {#144-adhoc}

- The BPMN model API writes an ad-hoc subprocess's `adHoc` extension element as `eximeebpms:adHoc`,
  because Camunda Modeler drops `camunda:adHoc`. `camunda:adHoc` is still read and edited in place.
- A deployment with both `camunda:adHoc` and `eximeebpms:adHoc` on one ad-hoc subprocess now fails,
  instead of silently ignoring the `eximeebpms:` one. Remove one of them before deploying.
- `eximeebpms:adHoc` is in the namespace `http://eximeebpms.org/schema/1.0/bpmn`. `topic` and
  `taskPriority` stay `camunda:` attributes.
- A child element the model API adds to an element read in the EximeeBPMS or Activiti namespace is
  written in that namespace, not in `camunda:`. Before, the engine read only the `camunda:` children
  of such a mixed element.
- `ModelInstance#getModelElementsByType` returns the elements of every equivalent namespace
  (`camunda:`, `activiti:`, `eximeebpms:`) in a document that mixes them, not only those of the first
  namespace that has any.
- New attributes of extension elements written in an equivalent namespace are written unqualified,
  as the engine reads them. Before, they came out as `camunda:key` or `camunda:name` and were rejected
  or ignored.
- A file that binds the prefix `eximeebpms` to the Camunda namespace, as the fluent builder wrote it up
  to 1.4.1-ee, gets a generated prefix for the new element instead of rebinding `eximeebpms`.

→ [Ad-hoc subprocess reference]({{< ref "/reference/bpmn20/subprocesses/ad-hoc-subprocess.md" >}})
→ [Editing an Agent in BPMN XML]({{< ref "/user-guide/ai-agent/ad-hoc-in-xml.md" >}})
→ [EximeeBPMS Plugin for Camunda Modeler]({{< ref "/user-guide/ai-agent/modeler-plugin.md" >}})

### Security {#144-security}

- **Web applications:** fast-xml-parser 5.12.0, fixing GHSA-474x-hrwr-fgx4. The web applications
  only use its `XMLValidator`, not the affected parser option, so they were not exposed. The unused
  `karma-webpack` test dependency, which carried a vulnerable minimatch, is removed.
- **Container images:** the Java runtime is patched for CVE-2026-114938, see
  [Security Notice EXBPMS-21](/security/notices/#notice-exbpms-21).

### Database and upgrade {#144-upgrade}

- New index `ACT_IDX_TASK_PARENT_TASK_ID` on `ACT_RU_TASK(PARENT_TASK_ID_)` on PostgreSQL, Oracle,
  MySQL, MariaDB, DB2 and H2. Completing or deleting any task looked up its subtasks by this column,
  so each of them scanned the whole task table. Existing databases need the 1.4.3-to-1.4.4 patch
  script or the Liquibase changelog; on SQL Server the index already exists.
- Run's `start.sh` and `shutdown.sh` accept the process in `run.pid` only if it is the Run jar and,
  when `run.pid.start` records one, its start time matches. A foreign process reusing the PID is no
  longer stopped and no longer blocks a start.

→ [Database Schema]({{< ref "/user-guide/process-engine/database/database-schema.md" >}})

---

<span id="unreleased"></span>

## 1.4.3-ee {#143-ee}

**Release date:** 06.11.2026

Engine changes since **1.4.2-ee**. The companion **Enterprise Connectors 1.0.0-ee**
release supplies the worker bundle described below; it has an independent version
line and is deployed separately from the engine.

<span id="unreleased-highlights"></span>

### Highlights {#143-highlights}

- Ad-hoc subprocess execution, manual activation and worker-driven decisions,
  with turn history, model usage and native BPMN tools.
- A separately released connectors bundle: AI agent, single-shot AI Task,
  REST and MCP workers, with optional JDBC memory/audit.
- External task client recovery, queued-lock renewal, bounded requests,
  worker-aware unlock and connection-pool sizing.
- Co-released engine and worker monitoring, including business-event and ad-hoc meters.
- Task-query correctness, Spring Boot startup fixes and security updates.

### Ad-hoc subprocesses and AI tools

The engine executes parallel ad-hoc subprocesses, activates their configured
starting elements and collects each completed inner flow's output. A case worker
can activate elements through `RuntimeService#createAdHocSubProcessActivation`
or the REST activation endpoint. Event subprocesses, compensation and cancellation
follow the ad-hoc lifecycle; unsupported combinations fail deployment instead of
being silently ignored.

With a topic on the ad-hoc subprocess, an external worker decides each turn.
`AdHocSubProcessResult` can activate tools, cancel running flows or complete the
subprocess. Tool metadata comes from the BPMN model and `fromAi` annotations.
The engine stores the output collection and ordinary map/collection outputs as
JSON, including without Spin. Client immutable collections are serialized with
concrete collection types the engine can deserialize.

At history levels `audit` and `full`, ended turns record activations, cancellations
and reported model usage. Content recording is separately configurable and defaults
to metadata. The engine also provides turn-history queries, aggregated model usage
and ad-hoc business events. The ad-hoc metrics `ad-hoc-turn-decisions`,
`ad-hoc-turn-tasks-replaced` and `ad-hoc-activations` are recorded in the database only.

Cancelling an inner flow through process instance modification schedules another
worker turn, without inventing a tool result or evaluating a modelled completion
condition. Cancelled activities skip their output mappings, so a missing variable
from an unfinished tool no longer fails cancellation.

→ [Ad-hoc subprocess reference]({{< ref "/reference/bpmn20/subprocesses/ad-hoc-subprocess.md" >}})
→ [Manual activation walkthrough]({{< ref "/user-guide/process-engine/ad-hoc-subprocess.md" >}})
→ [AI Agent and Connectors]({{< ref "/user-guide/ai-agent/_index.md" >}})

### Enterprise Connectors 1.0.0-ee — separate release {#connectors-100-ee}

Enterprise Connectors **1.0.0-ee**, consuming engine **1.4.3-ee**, supplies:

- AI orchestration with OpenAI and Anthropic providers, conversation memory,
  per-turn model usage, events and cancellation handling.
- REST calls with authentication, request/response mapping, retries and destination controls.
- MCP Client and MCP Remote Client, with configured stdio, streamable HTTP or legacy
  SSE transports as supported by each connector, and gateway tool discovery for agents.
- A single-shot AI Task, without tools or persistent conversation.
- Optional JDBC memory/audit, retention and erasure, plus isolated Flyway migration
  tooling, SQL archives and explicit manual schema registration.
- Element templates, a Spring Boot starter and an executable bundle. The bundle
  image uses Alpine/OpenJDK 25, `tini` and numeric UID/GID 1000; custom STDIO server
  runtimes must be installed explicitly.

The worker checks turn ownership before each model request. A replaced or
unlocked attempt stops without publishing conversation changes, and usage returned
after replacement can be reported idempotently to engine history. Task outcomes
now distinguish `not_found`, `lock_lost` and `unknown`; model metrics and worker
audit remain the broader record of attempted calls. Unknown token counts remain
unknown. See [Observability and Model Usage]({{< ref "/user-guide/ai-agent/observability.md" >}}).

Provider SDKs are OpenAI **4.100.0** and Anthropic **3.5.0**. Anthropic uses Messages
API `2026-10-21`, which rejects `temperature` and `topP`. The JDBC migration
runtime uses privately relocated Flyway **13.12.0**; it does not replace the
embedding application's migration runtime.

The [Connectors catalog]({{< ref "/user-guide/ai-agent/connectors/_index.md" >}})
groups task configuration. The [support-agent example]({{< ref "/user-guide/ai-agent/example-support-agent.md" >}})
combines REST, remote MCP and an actual human approval task.

### External task client

#### Queued tasks retain their locks

With `maxFetchedTasksMultiplier` above 1, fetched tasks can wait in a thread pool
longer than their original lock. The client now renews queued locks and checks them
again before execution. If no handler finishes within the lock duration, it unlocks
queued tasks for other workers instead of renewing them indefinitely.

Unlocking can now identify the worker: `ExternalTaskService.unlock(id, workerId)`
and the optional `workerId` in `POST /external-task/{id}/unlock` reject another
worker's lock with HTTP 400. The Java client sends its worker id, so its `unlock`
also fails for an unlocked task or one another worker holds.

#### Connection limits and request timeouts

The default connection pool accounts for fetch-and-lock loops, handler threads and
queued-lock renewal threads, with a minimum of five connections. This prevents
long polls from consuming connections needed to finish tasks or extend locks.
**A larger pool also increases concurrent requests to the engine.** For example,
50 handler threads with the default multiplier use up to 51 connections. Set
`maxConnectionsPerRoute(5)` or `eximeebpms.bpm.client.max-connections-per-route=5`
to retain the earlier fixed limit. A custom connection manager keeps its own sizing.

Handler requests retain their three-minute response timeout; internal fetches,
renewals and unlocks use 60 seconds, with a long poll's `asyncResponseTimeout`
added for fetch-and-lock. Connections time out after 10 seconds. The builder's
`responseTimeout` and `eximeebpms.bpm.client.response-timeout` set a common limit
(`0` disables it); explicitly customized request timeouts still apply.

#### Acquisition recovery, shutdown and diagnostics

A failed acquisition loop now makes `isActive()` false. `stop()` cleans up failed
loops and `start()` can restart them; a critical JVM error other than
`StackOverflowError` requires a new client. Calling `start()` from an acquisition
thread is rejected. Stopping cancels a long poll immediately. Tasks the engine
locks for that cancelled request become available when their locks expire.

Every failed fetch pauses for 500 ms, doubling up to 60 seconds, including when
ordinary backoff is disabled. An outage is logged once and recovery is reported,
instead of an error stack trace on every attempt. Non-JSON HTTP 401/403 responses
retain their status as `UnknownHttpErrorException`.

Update log-based alerts: `TASK/CLIENT-03001` is replaced by `03018`/`03020` for
unreachable-engine episodes and `03022`/`03023` for other errors. Duplicate codes
are separated: already subscribed topic → `01006`, failing stats listener →
`03037`, discovered data format → `01036`.

→ [External Task Client]({{< ref "/user-guide/ext-client/_index.md" >}})
→ [Client Spring Boot configuration]({{< ref "/user-guide/ext-client/spring-boot-starter.md" >}})

### Other engine changes and fixes

- New REST operations for the signed-in user: `GET /authentication/me` returns
  the profile, groups, tenants and authorized web applications, and
  `GET /authentication/me/permissions` the effective permissions per resource
  type and resource id. In Java they are `IdentityService#getCurrentUser()` and
  `AuthorizationService#getCurrentUserPermissions(Resource...)`.
- REST task queries and filter queries apply each `orQueries` element as its own
  bracket, joining brackets with AND. Since 1.2.x all elements were merged into
  one OR. Clients splitting alternatives across several elements must put those
  alternatives in one element. Candidate/involved-user criteria in separate
  brackets also match separate identity links correctly.
- The job executor becomes active before acquiring jobs. Jobs acquired during
  startup are no longer unlocked for the next cycle; exclusive jobs stay in their
  process hierarchy's batch.
- Applications disabling the engine or excluding its auto-configuration no longer
  fail because script security requires a `ProcessEngine` bean.
- `eximeebpms.bpm.id-generator=simple` again uses the engine's database ID generator
  without requiring an `IdGenerator` bean.
- The starter brings JDBC auto-configuration support for applications with their
  own JDBC driver/pool that do not depend on `spring-boot-starter-jdbc`.
- Cockpit, Tasklist, Admin and Welcome show the actual release version in their
  footer. Webapp asset cache-busting also changes with the release.

### Co-released engine and worker monitoring

Prometheus export requires role `metricsreader` (no hyphen, so the default
group id pattern accepts it). In Run, engine administrators may read metrics
without it, and the metrics path accepts HTTP Basic and, on the main server
(a separate management server accepts HTTP Basic only), an existing
Cockpit/Admin/Tasklist login, also when REST API authentication is disabled or
Run starts with only `--webapps`. With `--oauth2`, token groups `metricsreader`
or an administrator group grant access. Outside Run, engine administrators need
the role too; in Spring Security it is the authority `ROLE_metricsreader`.

Run's shipped configuration no longer exposes every Actuator endpoint, only
`health` and `prometheus` (Security Notice EXBPMS-19). If you copied the former
`management.endpoints.web.exposure.include: prometheus,*` into your own
configuration, change it. Any other endpoint an
installation exposes requires an engine administrator. The shipped files now
switch the Prometheus endpoint with `management.endpoint.prometheus.access` (`none` in
`default.yml`, `read-only` in `production.yml`) instead of the deprecated
`management.endpoint.prometheus.enabled`. Spring Boot refuses to start when both
keys are set for the endpoint, so remove `enabled` from any configuration you
carry over.

Run started with only `--rest` can now expose Actuator metrics as well. Run also
validates the selected YAML before
server startup and reports syntax/duplicate-key locations without printing
configuration values or opening a browser on validation failure.

Spring applications can switch off all automatic engine and worker
measurements with the new `eximeebpms.monitoring.enabled`, which also disables
local event counters. The monitor's `eximeebpms.monitoring.snapshot.enabled` and
`.snapshot.updateRate` keep controlling only the periodic state refreshes. Run defaults to disabled in
`default.yml` and enabled in `production.yml`. Prometheus registry/HTTP settings
remain separate. Run launchers recover stale PID files, verify process identity
before signalling it, and defer opening a browser until startup is accepted.

Monitoring moves into the engine reactor, with separate common, engine, worker,
Spring Boot, Prometheus and servlet artifacts beneath one `monitoring/` module.
Replace the old `org.eximeebpms.bpm.extension.monitor:eximeebpms-enterprise-bpm-spring-boot-monitor`
dependency with the `org.eximeebpms.bpm.monitor` artifacts at version `1.4.3-ee`;
do not put both implementations on the classpath. Use matching 1.4.3-ee engine,
client and monitoring artifacts.
The migration also brings ad-hoc subprocess turn and model usage meters, fixes
explicit `@EnableMonitoring` registration, and adds reusable execution,
lock-renewal, queue, executor, HTTP-pool and manual-extension measurements for
workers. The external task and incident gauges now report each activity, topic
and incident type, including `tenant.id`, as its own series instead of merging
them; review dashboards and alerts built on those gauges.

Tomcat and WildFly include opt-in `/metrics` export. Run keeps its Actuator path,
but scraping now requires an existing authenticated principal mapped to
`metricsreader`. Configure the scraper's role through the installation's existing
identity provider. Measurement and HTTP exposure remain separate controls.

The Script Guard gauge retains Micrometer ID `eximeebpms.script.violations.total`
and exports as `eximeebpms_script_violations_current` to prevent a name-family
collision with the event counter. Update Prometheus queries for the gauge and
include the co-released Prometheus adapter.

→ [Application Monitoring]({{< ref "/user-guide/process-engine/application-monitoring.md" >}})
→ [Worker Monitoring]({{< ref "/user-guide/ext-client/monitoring.md" >}})

### Security and dependency updates

- Actuator writes authenticated by a webapp/OAuth2 session require its CSRF token
  in `X-XSRF-TOKEN`; authorized Actuator GETs return it (except `health`). Browser
  HTTP Basic writes require a non-empty `X-XSRF-TOKEN`. Scripted HTTP Basic is
  unaffected. A Prometheus scrape concurrent with gauge refresh no longer fails
  with duplicate-label registration.
- MariaDB Connector/J moves to **4.0.0**, including test/QA connections. TLS now
  defaults to `verify-full`, so externally supplied MariaDB test databases need
  compatible TLS configuration. See [EXBPMS-20](/security/notices/#notice-exbpms-20).
- Managed Jackson 2 moves to **2.22.4**; Boot-based distributions use Boot-managed Jackson 3.
- The trailing-slash redirect in Spring Boot/Run webapps uses the normalized
  request path, preventing redirects to an attacker-controlled host through a
  crafted path. See [EXBPMS-17](/security/notices/#notice-exbpms-17).
- Webapps ship DOMPurify **3.4.17** and qs **6.16.2**. The DOMPurify exposure
  concerned custom code using sanitizer options the product does not set.
  See [EXBPMS-18](/security/notices/#notice-exbpms-18).
- Kafka compression dependencies move to **lz4-java 1.11.4** and **snappy-java
  1.1.10.12**. WildFly loads these versions as well and removes its older bundled
  compression jars. Lz4 remains the plugin's default unless compression is
  explicitly configured as snappy.
- Tomcat **11.0.27** replaces 11.0.26, and WildFly **42.0.0.Final** (WildFly Core
  34.0.0.Final) replaces 41.0.1.Final.
- Spring Boot **4.1.2** and Spring Framework **7.0.10** replace 4.1.1/7.0.9.
  Starter and Run retain Boot's Jackson 3.1.7 and HttpCore 5.4.4 management.
- Apache HttpClient 5 **5.6.5** replaces 5.6.4 in the external task client,
  HTTP/SOAP connectors and WildFly modules. Starter/Run use Boot's managed version.
- Source frontend builds use Node.js **26.13.0 LTS**, npm **11.21.2**,
  webpack **5.112.2** and ESLint 9. The generated REST reference uses Redoc **3.0.1**
  with telemetry disabled. Test dependencies include Guava **33.7.2-jre**,
  OpenTelemetry **1.67.0** and ChromeDriver **156.0.8078.80**.

→ [Tech Stack]({{< ref "/introduction/tech-stack.md" >}})
→ [Third-party dependency inventory and license notices]({{< ref "/introduction/third-party-libraries/camunda-bpm-platform-license-book.md" >}})

### Database and upgrade considerations

The ad-hoc turn-history tables `ACT_HI_ADHOC_TURN`, `ACT_HI_ADHOC_TURN_EL` and
`ACT_HI_ADHOC_USAGE` require the matching **1.4.2 → 1.4.3** engine patch script
(`<db>_engine_1.4_patch_1.4.2_to_1.4.3.sql`) or Liquibase changeSet
`1.4.2-to-1.4.3`. Take a database backup immediately before migration.
Connector JDBC migrations are separate and do not migrate the engine database.
When implementing engine/client interfaces yourself, account for the added
worker-aware `unlock` and client-builder timeout methods, the changed REST
unlock resource signature, and `IdentityService#getCurrentUser()` and
`AuthorizationService#getCurrentUserPermissions(Resource...)`. Review the
task-query and connection-pool behavior changes above before upgrading.

Ad-hoc subprocesses also change existing behavior:

- Ad-hoc subprocesses deployed with an earlier version run only once their definition
  is parsed again, and their inner flows need a running job executor.
- Code iterating sub-processes or flow elements through the BPMN model API now also
  sees `AdHocSubProcess` elements.
- In worker-driven mode, deployment fails for an output collection or input parameter
  named after an engine variable (`adHocCompletionConditionFulfilled`,
  `adHocActivationSource`, `adHocSubProcessElements`, `adHocTurnCount`).
- A plugin that sets a fallback serializer factory only when none is set must now do
  so in `preInit`.
- The extension properties of external tasks keep their document order.


## 1.4.2-ee {#142-ee}

**Release date:** 05.10.2026

The second Enterprise patch on the 1.4.0 baseline. Everything in [1.4.1-ee](#141-ee) applies; this section lists what 1.4.2-ee adds or changes on top of it.

### Highlights

- **[Business events on SQL Server no longer lock the outbox table](#business-events-sql-server-locking)**, which stalled every engine operation that writes a business event
- **[Business events are published on Oracle](#business-events-oracle)**. Before this release the dispatcher published nothing there
- **[The dispatcher no longer runs out of memory on a backlog](#dispatcher-per-batch)**: it commits each batch on its own instead of caching the whole outbox, and an `Error` no longer stops it until restart
- **[Query expressions can be kept away from beans](#query-expressions-without-beans)** with the new `enableBeansInQueryExpressions` setting
- **[Schema patch](#142-schema)**: two new indexes. Liquibase applies them; read this if you apply the scripts by hand
- **[Security](#142-security)**: FreeMarker (EXBPMS-15) and Jackson (EXBPMS-16) are patched, and the Spring Boot starter and Run now get the patched Jackson too

### New Features

#### Restricting Query Expressions to Built-in Functions {#query-expressions-without-beans}

A saved filter stores its query, expressions included, and the engine evaluates them for everyone who runs the filter. In a Spring application, such an expression can by default reach every bean in the application context by name. The new process-engine setting `enableBeansInQueryExpressions` closes that path. Set it to `false` and query expressions keep the built-in functions, such as `currentUser()`, `currentUserGroups()` and `dateTime()`, but resolve no beans. Script Guard still applies.

The default is `true`, which keeps the previous behavior. Turning it off breaks any filter that legitimately calls a bean: such an expression then fails with `Unable to resolve expression`.

→ [Securing Custom Code — Queries]({{< ref "/user-guide/process-engine/securing-custom-code.md" >}}#queries)
→ [Security — Limit the beans an expression can reach]({{< ref "/user-guide/security.md" >}}#limit-the-beans-an-expression-can-reach)

#### Measuring the Outbox Backlog Cheaply

`BusinessEventService#getOutboxBacklog()` returns the creation time of the oldest undelivered event and an upper-bound estimate of how many are pending. It reads only the two ends of the outbox's id index, so unlike `unprocessed().count()` its cost does not grow with the backlog. Use it to poll the backlog in monitoring.

→ [Business Events — Querying the Outbox]({{< ref "/user-guide/process-engine/business-events.md" >}}#querying-the-outbox)

#### Business-Event Dispatch Listeners

The new `BusinessEventDispatchListener` SPI reports every publish attempt and every dispatcher batch: the outcome, the number of records dispatched, and the time spent in the publisher and in the database. Spring Boot registers listener beans automatically. A failing listener is logged as `ENGINE-00021` and never affects dispatching.

{{< note title="Monitoring extension" class="info" >}}
The Micrometer meters built on this SPI, and the outbox backlog gauges built on `getOutboxBacklog()`, are not yet part of the monitoring extension release that 1.4.2-ee ships with (1.12.0-ee). See [Application Monitoring]({{< ref "/user-guide/process-engine/application-monitoring.md" >}}#business-events-dispatcher).
{{< /note >}}

#### Fetch-and-Lock Diagnostic Logs

When the long-polling fetch-and-lock handler rejects requests with "too many requests", it now logs why. `ENGINE-REST-FAL001` summarizes the queued requests by worker, timeout and topic, and `ENGINE-REST-FAL002` reports acquisition cycles longer than one second. Each is logged at most once per interval, set with the new `fetch-and-lock-diagnostic-log-interval` parameter (seconds, default `60`; Spring Boot: `eximeebpms.bpm.rest-api.fetch-and-lock.diagnostic-log-interval`). Which requests are rejected is unchanged.

→ [External Tasks — Diagnostic Logs]({{< ref "/user-guide/process-engine/external-tasks.md" >}}#diagnostic-logs)

#### EximeeBPMS Extension Namespaces

Process and decision definitions may declare extensions in EximeeBPMS' own namespaces, `http://eximeebpms.org/schema/1.0/bpmn` and `http://eximeebpms.org/schema/1.0/dmn`, as well as in Camunda's. Both are read the same way, even mixed in one document. Definitions are still written with the Camunda namespace, so files stay readable by Camunda tooling. Existing definitions need no change.

### Database Schema Update {#142-schema}

1.4.2-ee adds two indexes, so that deletes no longer scan the table:

- on `ACT_RU_BUS_EVT_OBX.TASK_ID_`, used when a standalone task's events are deleted;
- on `ACT_RU_SCRIPT_VIOLATION.TIMESTAMP_`, used by the violation cleanup.

On MySQL and MariaDB, the same patch also changes `ACT_RU_SCRIPT_VIOLATION.TIMESTAMP_` from `timestamp(3)` to `datetime(3)` on schemas that were upgraded, so that it matches a fresh schema.

Liquibase applies the patch. If you apply the scripts by hand, run `$DATABASENAME_engine_1.4_patch_1.4.1_to_1.4.2_1.sql` and `…_2.sql`, and skip a script whose table does not exist: the engine creates `ACT_RU_BUS_EVT_OBX` only with business events enabled, and `ACT_RU_SCRIPT_VIOLATION` only when Script Guard is not disabled. Take a backup before running them.

{{< note title="Schemas installed from the SQL distribution, 1.2.19-ee to 1.4.1-ee" class="warning" >}}
The engine create script in `eximeebpms-sql-scripts` of these versions does not create `ACT_RU_SCRIPT_VIOLATION`. In Script Guard's `AUDIT` mode, an operation whose script triggers a rule then fails instead of recording the violation. Start the engine once with `databaseSchemaUpdate=true` to create the table. The 1.4.2-ee scripts include it again.
{{< /note >}}

→ [Database Schema]({{< ref "/user-guide/process-engine/database/database-schema.md" >}})

### Behavior Changes

- **Outbox and violation cleanups delete in chunks.** Each run of the business-event outbox cleanup and of the script-violation cleanup deletes at most 1,000 rows and reschedules itself immediately while rows remain. One unbounded `DELETE` locked the whole table on SQL Server. → [Business Events — Configuration]({{< ref "/user-guide/process-engine/business-events.md" >}}#configuration)
- **`dispatcher-batch-size` is also the transaction size.** The dispatcher still reads the outbox until it is empty, but now commits after every batch. An aborted cycle redelivers at most one batch.
- **Generated BPMN XML uses the `camunda` prefix.** XML produced by `Bpmn.createProcess()` and the fluent builder declares `xmlns:camunda` and writes `camunda:`-prefixed extension attributes, instead of binding the `eximeebpms` prefix to the Camunda namespace URI. The parsed model is unchanged; only code that compares generated XML as text is affected.
- **`eximeebpms-test-utils-testcontainers` relies on the built-in Testcontainers providers.** It no longer ships its own container providers or `testcontainers.properties`. Test JDBC URLs change from `jdbc:tc:campostgresql:`, `jdbc:tc:cammysql:` and `jdbc:tc:camsqlserver:` to the standard `jdbc:tc:postgresql:`, `jdbc:tc:mysql:` and `jdbc:tc:sqlserver:`.

### Bug Fixes

#### Business Events on SQL Server Locked the Outbox Table {#business-events-sql-server-locking}

On SQL Server, the business-event dispatcher and the outbox cleanup took a lock on the whole outbox table. Every engine operation that writes a business event, jobs included, waited behind it. The dispatcher now reads through the index of undelivered rows, and the cleanup deletes in chunks (see [Behavior Changes](#behavior-changes)).

#### Business Events Were Never Published on Oracle {#business-events-oracle}

On Oracle, the dispatcher's fetch failed on every cycle with `ORA-02014`, because Oracle rejects `FOR UPDATE` on the view its paging builds. Nothing was published. Oracle now has its own statement, which locks only the batch.

#### The Dispatcher Could Run Out of Memory on a Backlog {#dispatcher-per-batch}

The dispatcher drained the whole outbox in one transaction, and every row it read stayed in that transaction's entity cache, payload included, until the outbox was empty. A backlog, or events arriving as fast as they were published, grew the heap without bound and could end in `OutOfMemoryError: Java heap space` on the `BPM-BusinessEventDispatcher` thread. Each batch (`dispatcher-batch-size`) is now its own transaction, so the dispatcher holds at most one batch in memory. An `Error` thrown while dispatching no longer stops it until restart.

#### Other Fixes

- **External tasks:** an `Error` in the long-polling fetch-and-lock handler stopped it for good, and every later `fetchAndLock` with `asyncResponseTimeout` failed with HTTP 500 "too many requests" until restart. The handler now logs the error and keeps running.
- **SQL Server and MySQL/MariaDB:** the dispatcher skipped its cycle whenever an engine transaction had just written an event, which delayed delivery under load. It now takes the events before the uncommitted one and never skips an event.
- **MariaDB and DB2:** a dispatcher that lost the lock to another node logged an unexpected error on every collision. The lock errors are now recognised and the cycle is skipped quietly.
- **Oracle:** a dispatcher stopped in the middle of a batch rolled the batch back and closed its database connection. The batch now commits before the dispatcher stops.
- **DB2:** `BusinessEventService.createBusinessEventOutboxQuery()` failed with `SQLCODE=-134`. It no longer selects `DISTINCT` over the payload.
- **Oracle:** once script security had written its configuration, every command after the first failed with a `NullPointerException`. An empty property value, which Oracle stores as NULL, is now handled.
- **Oracle and DB2, upgrade from 1.3:** the 1.3 → 1.4 upgrade scripts failed on both databases (`ORA-03076` on Oracle, `SQL0104N` on DB2) in the business-event table and index definitions. Both are fixed. The scripts are not idempotent: if you already ran a failed upgrade, account for the objects it created before you run it again.
- **Liquibase on MariaDB:** the changelog named its scripts for MySQL only, so every changeset failed validation on MariaDB. MariaDB now uses the MySQL scripts.

### Technical Updates

#### Dependency Updates

Relative to 1.4.1-ee:

- Jackson 2.22.3 (from 2.22.1). The Spring Boot starter and EximeeBPMS Run now get it too; they previously resolved Jackson 2.21.5 through Spring Boot's dependency management. Jackson 3 (`tools.jackson`) 3.1.7 (from 3.1.5) in the same two distributions
- Apache FreeMarker 2.3.35 (from 2.3.31)
- MariaDB Connector/J 3.5.10 (from 3.5.7)
- Apache HttpCore 5 5.4.4 (from 5.4.3)
- In the web applications: lodash 4.18.1 (from 4.17.21), preact 10.29.8 (from 10.26.8) and qs 6.16.0 (from 6.15.3)
- Monitoring extension: unchanged, `eximeebpms-enterprise-bpm-spring-boot-monitor` 1.12.0-ee

→ [Tech Stack]({{< ref "/introduction/tech-stack.md" >}})

#### Other Changes

- Source files written for EximeeBPMS carry the project's own copyright header. Nineteen of them had carried Camunda's.
- The manual states each supported database version's vendor end-of-life date. → [Supported Environments]({{< ref "/introduction/supported-environments.md" >}})

### Security {#142-security}

| Notice | Component | CVE | Fixed version |
| --- | --- | --- | --- |
| [EXBPMS-15](/security/notices/#notice-exbpms-15) | Apache FreeMarker | [CVE-2026-84939](https://github.com/advisories/GHSA-27j2-h3m2-8237) | FreeMarker → 2.3.35 |
| [EXBPMS-16](/security/notices/#notice-exbpms-16) | `jackson-core`, `jackson-databind` | [CVE-2026-68497](https://github.com/advisories/GHSA-q4xh-88c3-wmh7), [CVE-2026-19032](https://github.com/advisories/GHSA-wjgm-6hv5-3cvf), [CVE-2026-83557](https://github.com/advisories/GHSA-gx83-3vf8-gh7j), [CVE-2026-89407](https://github.com/advisories/GHSA-p6pp-m3f8-5c89), [CVE-2026-89425](https://github.com/advisories/GHSA-7hhh-6rmp-j9qf), [CVE-2026-91776](https://github.com/advisories/GHSA-wv8q-qhhj-9h54), [CVE-2026-91777](https://github.com/advisories/GHSA-cxp5-3px4-pw24) | Jackson → 2.22.3, Jackson 3 → 3.1.7 |

The Spring Boot starter and EximeeBPMS Run resolved Jackson through Spring Boot's own dependency management, so earlier fixes did not reach them. They now get Jackson 2.22.3 and Jackson 3 3.1.7 like the rest of the product. EXBPMS-16 covers them too.

Three libraries bundled into the web applications are upgraded:

- lodash 4.18.1, fixing [CVE-2026-4800](https://github.com/advisories/GHSA-r5fr-rjxr-66jc) (code injection through `_.template`) and [GHSA-f23m-r3pf-42rh](https://github.com/advisories/GHSA-f23m-r3pf-42rh) (prototype pollution in `_.unset` and `_.omit`);
- preact 10.29.8, used by the forms library, fixing [CVE-2026-22028](https://github.com/advisories/GHSA-36hm-qxxp-pg3m) (JSON VNode injection, high severity);
- qs 6.16.0, used by the HTTP client, fixing [CVE-2026-82562](https://github.com/advisories/GHSA-x5fp-wj9c-mxmx) (array-limit bypass) and [CVE-2026-82417](https://github.com/advisories/GHSA-4mjr-xmp4-gh2g) (denial of service).

The other npm advisories cleared in this release are in build and development tooling, which no distribution contains.

For the full list of security notices, see the [Security Notices](/security/notices/) page.

---

## 1.4.1-ee {#141-ee}

**Release date:** 24.09.2026

The first Enterprise patch on the 1.4.0 baseline. Everything in [1.4.0 CE]({{< ref "/release-notes/release-notes-1.4.0.md" >}}) applies; this section lists what 1.4.1-ee adds or changes on top of it.

### Highlights

- **[Business events are no longer lost when the publisher reports a failure](#business-events-lost-on-publisher-failure)**. If your publisher returns a failure result, which the shipped Kafka publisher does on a broker outage, read this first
- **[Business events follow history order](#business-event-order)**. `process-instance:start` now comes before the instance's variables and jobs, and several missing events are now emitted
- **[Selective business-event publication](#business-event-type-filtering)**: allowlist and denylist over event types instead of all-or-nothing
- **[MariaDB is a supported database](#mariadb-support)**: 11.4 and 12.3
- **[Opt-in type validation for Spin `mapTo`](#spin-mapto-type-validation)**
- **Breaking:** the Quarkus configuration prefix, and removal of the Model API's `camunda…` methods. See [Breaking Changes](#141-breaking)
- **[Security](#141-security)**: the WildFly distribution's bundled Netty is patched for CVE-2026-89044 (EXBPMS-14)

### New Features

#### Business Event Type Filtering {#business-event-type-filtering}

Two new business-events settings narrow which event types are published:

- `enabledEventTypes` is an allowlist, default `*`, which means every type.
- `disabledEventTypes` is a denylist. It is applied after the allowlist and wins over it.

For example, `disabled-event-types: variable-instance:*` publishes everything except variable events. Tokens name a type by its `<entity>:<event>` pair (`task-instance:complete`). `<entity>` or `<entity>:*` selects a whole entity, and the fully-qualified `<prefix>:<entity>:<event>` form is accepted too.

The settings are available wherever the business-events configuration already was:

- the Spring Boot Starter and EximeeBPMS Run, as `eximeebpms.bpm.business-events.enabled-event-types` and `disabled-event-types`;
- `BusinessEventConfigurationPlugin` in a standalone `bpm-platform.xml` and in the WildFly subsystem, as comma-separated `enabledEventTypes` and `disabledEventTypes` properties.

They are not available on Quarkus.

A token that names an unknown entity or event fails engine bootstrap with `InvalidBusinessEventTypeException`, even while `enabled` is `false`. Whenever a filter is in effect, the engine logs the effective set of types at startup. A disabled type is skipped before its event is built, so turning off a high-volume type also saves the lookups behind it, not just the outbox row.

This feature is Enterprise Edition only until it is ported to the Community Edition.

→ [Business Events — Limiting Published Event Types]({{< ref "/user-guide/process-engine/business-events.md" >}}#limiting-published-event-types)

#### MariaDB Support {#mariadb-support}

MariaDB is now a supported database, on the MySQL dialect. The supported versions are the two current long-term-support lines, **11.4 and 12.3**, with MariaDB Connector/J 3.5.7. MariaDB 13.0 is verified to work but is not declared supported: it is a rolling release that reaches end of life on 31.12.2026.

MariaDB behind the MySQL driver always worked. The native MariaDB driver did not: it reports the product name `MariaDB`, which the engine could not map to a dialect, so engine startup failed with "couldn't deduct database type from database product name". The engine now maps `MariaDB` onto the `mysql` dialect, and the `mysql` create and upgrade scripts apply unchanged.

→ [Supported Environments — Databases]({{< ref "/introduction/supported-environments.md" >}}#supported-database-products)

#### Spin `mapTo` Type Validation {#spin-mapto-type-validation}

The engine's deserialization type whitelist (`deserializationTypeValidationEnabled`, `deserializationAllowedClasses`, `deserializationAllowedPackages`) previously guarded only the deserialization of `ObjectValue` process variables. The new opt-in `spinMapToTypeValidationEnabled` setting (default `false`) extends it to Spin's `mapTo(Class)` and `mapTo(String)` on JSON and XML nodes. It only takes effect when `deserializationTypeValidationEnabled` is also `true`, and it reuses the same allowed classes and packages.

It is off by default because turning it on rejects any `mapTo` target outside the whitelist, and those targets are usually application DTO classes. List them before you enable it.

Independently of the flag, Spin's JSON `mapTo(String)` now loads the target class without initializing it. A class the whitelist rejects therefore can no longer run its static initializer before validation.

→ [Spin — Mapping JSON]({{< ref "/reference/spin/json/04-mapping-json.md" >}})
→ [Security]({{< ref "/user-guide/security.md" >}})

#### Measuring the Business-Event Backlog

`BusinessEventQuery.unprocessed()` limits an outbox query to events not yet delivered to the publisher, and `BusinessEventOutbox.getCreatedDate()` gives the time each one was written. The default order follows write order, so `createBusinessEventOutboxQuery().unprocessed().listPage(0, 1)` returns the oldest pending event. That is what you need to alert on a backlog after the [behavior change below](#business-events-lost-on-publisher-failure).

→ [Business Events — Querying the Outbox]({{< ref "/user-guide/process-engine/business-events.md" >}}#querying-the-outbox)

### Breaking Changes {#141-breaking}

#### Quarkus Extension: Configuration Prefix Is Now `quarkus.eximeebpms.*`

The Quarkus extension binds its configuration under `quarkus.eximeebpms.*` instead of `quarkus.camunda.*`. Rename any `quarkus.camunda.generic-config.*`, `quarkus.camunda.job-executor.*`, `quarkus.camunda.datasource` or `quarkus.camunda.id-generator` entries in `application.properties`.

{{< note title="" class="warning" >}}
The old prefix is not rejected. Properties under `quarkus.camunda.*` are **silently ignored**, so a missed rename shows up as default behavior, not as a startup error.
{{< /note >}}

The manual and the extension's README have always documented `quarkus.eximeebpms.*`. Only the code bound the other prefix, so the documented prefix never actually worked until now.

→ [Quarkus Integration — Configuration]({{< ref "/user-guide/quarkus-integration/configuration.md" >}})

#### Model API: `camunda…` Methods Removed

[1.4.0 CE]({{< ref "/release-notes/release-notes-1.4.0.md" >}}#model-api-camunda-method-names) deprecated every `camunda`-named method on the BPMN and DMN Model APIs in favor of its `eximeeBpms…` counterpart. On the Enterprise line those deprecated methods are now **removed**: 405 declarations across `eximeebpms-bpmn-model` and `eximeebpms-dmn-model`. Code that still calls them no longer compiles.

The migration is the mechanical rename 1.4.0 describes: `camundaX` becomes `eximeeBpmsX`, and `getCamundaX` becomes `getEximeeBpmsX`. Also removed:

- `Decision.getCamundaHistoryTimeToLive(Integer)` and its setter. Use `getEximeeBpmsHistoryTimeToLiveString()` and `setEximeeBpmsHistoryTimeToLiveString(String)`.
- `isEximeeBpmsAsync()`, `setEximeeBpmsAsync(boolean)` and the builder's `eximeeBpmsAsync(boolean)` on `StartEvent`, `Task`, `CallActivity`, `ParallelGateway` and `SubProcess`. These have been deprecated since 2014; use `asyncBefore`/`asyncAfter`. `SignalEventDefinition` keeps its pair.
- `Process.getEximeeBpmsHistoryTimeToLive()` and `setEximeeBpmsHistoryTimeToLive(Integer)`. Use the `String` variant.

**The XML format does not change.** The extension namespace URI stays `http://camunda.org/schema/1.0/bpmn` (and `…/1.0/dmn`), attribute names stay the same, and no `.bpmn` or `.dmn` file needs editing.

→ [BPMN Model API — Fluent Builder]({{< ref "/user-guide/model-api/bpmn-model-api/fluent-builder-api.md" >}})

#### Business Events: A Failed Publish Now Blocks Delivery

This is the behavior change behind the [fix below](#business-events-lost-on-publisher-failure). While the receiver is unavailable, `ACT_RU_BUS_EVT_OBX` grows instead of being emptied. A record the receiver can never accept holds back every event behind it, in every process, until it goes through. Monitor for this: see [Bug Fixes](#business-events-lost-on-publisher-failure) for what to alert on and how to skip a record deliberately.

#### Business Events: Dispatcher Log Category Changed

The dispatcher now logs through the engine's coded logger (`ENGINE-00014` to `ENGINE-00020`). Its category changes from `org.eximeebpms.bpm.engine.businessevent.BusinessEventDispatcher` to `org.eximeebpms.bpm.engine`. Adjust logging configuration that targets the old class name; package-level settings are unaffected. A blocked record logs `ENGINE-00019` once per cycle, with how long it has been waiting.

#### Business Events: `process-instance-update` Is Now Emitted

`process-instance-update` was never emitted. It now is, on suspend and activate (with the new `SUSPENDED` or `ACTIVE` state), on `setProcessBusinessKey`, on a process-definition version change, and for sub-process instances left behind when a parent is deleted with `skipSubprocesses`. Consumers start receiving it unless it is excluded with `disabledEventTypes`.

### Bug Fixes

#### Business Events Were Lost When the Publisher Reported a Failure {#business-events-lost-on-publisher-failure}

A publisher can signal failure in two ways: throw, or return `BusinessEventPublishResult.failure(...)`. The shipped Kafka publisher uses the second on a broker outage, rejection or timeout. The dispatcher stopped the cycle only on a throw. On a returned failure it logged "stopping cycle", then **marked the record processed and moved on**, so every event dispatched while the receiver was unavailable was lost.

A failed result now stops the cycle exactly like an exception: the record stays unprocessed and is retried, in order, on the next cycle.

**What to monitor.** Alert on `ENGINE-00019`, or on the age of the oldest pending event (see [Measuring the Business-Event Backlog](#measuring-the-business-event-backlog)). Fix the cause and the queue drains in order. A stuck record is not skipped automatically: that would give consumers a gap they cannot see, such as a process end for an instance whose start never arrived.

**Skipping one record.** This is an operator decision, taken knowing that consumers will miss that event:

```sql
UPDATE ACT_RU_BUS_EVT_OBX SET PROCESSED_ = true, PROCESSED_DATE_ = CURRENT_TIMESTAMP WHERE ID_ = '…';
```

Use `true` on PostgreSQL and H2, and `1` on the other databases.

**Recovering events already lost.** Records that were wrongly marked processed stay in the outbox until retention removes them, by default 7 days after `PROCESSED_DATE_`. Their ids are in the dispatcher's error log ("failed to dispatch outbox record id=…"). To queue them again:

```sql
UPDATE ACT_RU_BUS_EVT_OBX SET PROCESSED_ = false, PROCESSED_DATE_ = NULL WHERE ID_ IN (…);
```

Use `false` on PostgreSQL and H2, and `0` on Oracle, SQL Server, MySQL/MariaDB and DB2. Delivery is at-least-once, so consumers may receive duplicates of events that did get through.

→ [Business Events — When Publishing Fails]({{< ref "/user-guide/process-engine/business-events.md" >}}#when-publishing-fails)

#### Business Events Are Recorded in History Order {#business-event-order}

Business events are now recorded in the same relative order as the corresponding history events:

- **`process-instance:start`** used to come from the process-level `start` listener, after the start variables, form properties and timers were set up. A consumer therefore saw `variable-instance:create`, `form-property:form-property-update` and `job:create` for an instance it had not yet seen start. With an `asyncBefore` start event, the start event was even written in a later transaction. It is now emitted where history records the start, before all of those, and exactly once, including for instances started at an activity or restarted.
- **`task-instance:complete` and `task-instance:delete`** used to be emitted before user task listeners ran, so variables set by a `complete` or `delete` listener arrived after the task had ended. They are now emitted after those listeners, and after the task's identity links and variables are removed.

Events that were missing are now emitted:

- **`process-instance-update`** (see [Breaking Changes](#141-breaking));
- **assignee and owner changes** as `identity-link-add` and `identity-link-delete`, as history always recorded them;
- **standalone tasks** (`taskService.newTask()` / `saveTask()`), which now produce the full `task-instance` lifecycle.

Every other event type already matched history.

→ [Business Events — Event Order]({{< ref "/user-guide/process-engine/business-events.md" >}}#event-order)

#### Other Fixes

- **SQL Server, schema created with `sqlcmd`:** the manual now warns that running the `create` scripts through `sqlcmd` without `-I` silently produces an incomplete schema: 57 of 204 indexes are missing, including five unique constraints. The engine's own schema creation is unaffected. → [SQL Server Configuration]({{< ref "/user-guide/process-engine/database/mssql-configuration.md" >}}#running-the-create-scripts-manually)
- **ER diagrams:** the diagrams in the manual are now generated from the engine's own DDL. The previous hand-drawn diagrams had relationships that did not match the schema and still showed CMMN columns. They also lacked `ACT_RU_BUS_EVT_OBX` and `ACT_RU_SCRIPT_VIOLATION`. There is no separate Enterprise diagram any more, because both editions share the same create scripts. → [Database Schema]({{< ref "/user-guide/process-engine/database/database-schema.md" >}}#entity-relationship-diagrams)
- **Spring Boot property metadata:** the starter jars now ship `META-INF/spring-configuration-metadata.json`. IDEs can therefore complete and validate `eximeebpms.bpm.*` properties, and `spring-boot-properties-migrator` works with them.
- **Manual corrections:** `jdbcStatementTimeout` is honored on H2, and batch processing honors it on MariaDB. The manual had said the opposite in both cases.

### Technical Updates

#### Dependency Updates

Relative to 1.4.0 CE:

- Apache Tomcat 11.0.26 (from 11.0.25)
- MariaDB Connector/J 3.5.7 (new)
- Netty 4.1.138.Final, also in the WildFly distribution's own Netty modules (see [Security](#141-security))
- Monitoring extension: `eximeebpms-enterprise-bpm-spring-boot-monitor` 1.12.0-ee, which replaces the Community artifact `eximeebpms-bpm-spring-boot-monitor` 1.7.0

→ [Tech Stack]({{< ref "/introduction/tech-stack.md" >}})

#### Other Changes

- The published POMs and the resource adapter descriptor name the actual vendor, **Consdata S.A.**, instead of a non-existent `EximeeBPMS services GmbH`.
- `eximeebpms-engine-cdi-jakarta:tests-quarkus` no longer contains `ProgrammaticBeanLookupTest` and `SpecializedTestBean`, which Quarkus cannot deploy. The plain test-jar still ships both.
- Test coverage the build had been silently skipping now runs on every change: the Quarkus extension's test suites, the JUnit 4 tests of the Model API, DMN engine and Spring modules, and the database upgrade path through the 1.2→1.3 and 1.3→1.4 scripts. The API-compatibility check has also been repaired.

### Security {#141-security}

| Notice | Component | CVE | Fixed version |
| --- | --- | --- | --- |
| [EXBPMS-14](/security/notices/#notice-exbpms-14) | Netty bundled in WildFly | [CVE-2026-89044](https://github.com/netty/netty/security/advisories/GHSA-hcvj-94mj-jp5c) | Netty → 4.1.138.Final |

WildFly 41.0.1.Final bundles Netty 4.1.137.Final in its own server modules, outside EximeeBPMS's Maven dependencies. The WildFly distribution now overrides those modules with 4.1.138.Final and drops the vulnerable jars at assembly time.

For the full list of security notices, see the [Security Notices](/security/notices/) page.
