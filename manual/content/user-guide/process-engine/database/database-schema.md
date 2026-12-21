---

title: 'Database Schema'
weight: 10
menu:
  main:
    identifier: "user-guide-process-engine-database-schema"
    parent: "user-guide-process-engine-database"

---

The database schema of the process engine consists of multiple tables.
The table names all start with ACT. The second part is a two-character
identification of the use case of the table. This use case will also roughly
match the service API.

* `ACT_RE_*`: `RE` stands for repository. Tables with this prefix contain 'static' information such as process definitions and process resources (images, rules, etc.).
* `ACT_RU_*`: `RU` stands for runtime. These are the runtime tables that contain the runtime data of process instances, user tasks, variables, jobs, etc. The engine only stores the runtime data during process instance execution and removes the records when a process instance ends. This keeps the runtime tables small and fast.
* `ACT_ID_*`: `ID` stands for identity. These tables contain identity information such as users, groups, etc.
* `ACT_HI_*`: `HI` stands for history. These are the tables that contain historical data such as past process instances, variables, tasks, etc.
* `ACT_GE_*`: General data, which is used in various use cases.

The main tables of the process engines are the entities of process definitions, executions, tasks, variables and
event subscriptions. Their relationship is shown in the following UML model.

{{< img src="../../img/database-schema.png" title="Database Schema" >}}


## Business Key Lock Stripes (`ACT_GE_BUSINESS_KEY_LOCK`) — Enterprise Edition

The next Enterprise release adds this table to every schema, including installations where the optional [Business Key Uniqueness plugin]({{< ref "/user-guide/process-engine/business-key-uniqueness.md" >}}) is disabled. `STRIPE_` is the primary key and contains the fixed integers 0–1023. Only that plugin uses these rows, locking one until its transaction ends. The table stores no business keys or process identifiers, and purge preserves its rows.

For an existing schema, `databaseSchemaUpdate=true` creates this component if missing; `auto` and Liquibase apply the matching migrations. With `false` or `validate`, the engine refuses to start (`ENGINE-03056`) until both `1.4.5_to_1.4.6_3` and `_4` patch scripts are applied, even when the plugin is not registered; apply them before replacing the engine binaries. See the plugin page for raw-script replay and multi-node upgrade precautions. The BPMN diagram below includes this unreleased Enterprise table.

## Process Definitions (`ACT_RE_PROCDEF`)

The `ACT_RE_PROCDEF` table contains all deployed process definitions. It
includes information like the version details, the resource name or the
suspension state.


## Executions (`ACT_RU_EXECUTION`)

The `ACT_RU_EXECUTION` table contains all current executions. It includes
information like the process definition, parent execution, business key, the
current activity and different metadata about the state of the execution.

Since 1.4.5-ee (Enterprise Edition only), `START_TIME_` holds the start time on the process-instance row.
The engine records it even if history is disabled. Child execution rows keep it
empty. Older instances get a value when the upgrade finds their start time in
`ACT_HI_PROCINST`. The `ACT_IDX_EXEC_PDEF_START` index supports listing process
instances of one definition in start-time order.

- PostgreSQL indexes `(PROC_DEF_ID_, START_TIME_, ID_)` for rows where
  `PARENT_ID_ IS NULL`.
- SQL Server indexes `(PROC_DEF_ID_, START_TIME_)` for the same rows and
  includes `PARENT_ID_` in the index.
- Db2 indexes `(PROC_DEF_ID_, PARENT_ID_, START_TIME_, ID_)`.
- MySQL and MariaDB index `(PROC_DEF_ID_, PARENT_ID_, START_TIME_)`.

`ID_` serves as the tie-breaker the engine adds to a start-time sort. On SQL
Server, MySQL and MariaDB the index carries it implicitly as the clustered
primary key.
- Oracle and H2 do not get this index.

On Db2, if an earlier upgrade left `ACT_RU_EXECUTION` in REORG-pending state,
reorganize the table before applying step 1508 by manual SQL or Liquibase.


## Tasks (`ACT_RU_TASK`)

The `ACT_RU_TASK` table contains all open tasks of all running process
instances. It includes information like the corresponding process instance,
execution and also metadata such as creation time, assignee or due date.

The table is indexed on `PARENT_TASK_ID_` (`ACT_IDX_TASK_PARENT_TASK_ID`), because
completing or deleting any task looks up its subtasks by that column. SQL Server
has had the index since Camunda 7.21. The other databases get it in 1.4.4-ee (Enterprise Edition only):
an existing schema gets it from the patch script
`$DATABASENAME_engine_1.4_patch_1.4.3_to_1.4.4.sql` or the Liquibase changelog.
On SQL Server the patch script only writes the schema log. On PostgreSQL and
Oracle, creating the index blocks writes to `ACT_RU_TASK` until it is built,
which takes longer the more open tasks there are, so apply the patch when task
traffic is low.


## Variables (`ACT_RU_VARIABLE`)

The `ACT_RU_VARIABLE` table contains all currently set process or task
variables. It includes the names, types and values of the variables and
information about the corresponding process instance or task.


## Event Subscriptions (`ACT_RU_EVENT_SUBSCR`)

The `ACT_RU_EVENT_SUBSCR` table contains all currently existing event
subscriptions. It includes the type, name and configuration of the expected
event along with information about the corresponding process instance and
execution.

## Schema Log (`ACT_GE_SCHEMA_LOG`)

The `ACT_GE_SCHEMA_LOG` table contains a history of the database
schema version. New entries to the table are written when changes to
the database schema are made. On database creation the initial entry
is added. Every update script adds a new entry containing an `id`,
the `version` the database was updated to and the date and time 
(`timestamp`) of the update.

To retrieve entries from the schema log, the SchemaLogQuery-API can be
used:
```java
List<SchemaLogEntry> entries = managementService.createSchemaLogQuery().list();
```

## Metrics Log (ACT_RU_METER_LOG)

The `ACT_RU_METER_LOG` table contains a collection of runtime metrics that can help draw conclusions about usage, load
and performance of EximeeBPMS. Metrics are reported as numbers in the Java `long` range and count the occurrence of
specific events. Please find detailed information about how metrics are collected in the [Metrics User Guide]({{< ref "/user-guide/process-engine/metrics.md">}}).

The default configuration of the [MetricsReporter]({{< ref "/user-guide/process-engine/metrics.md#metrics-reporter">}}) will create one row per [metric]({{< ref "/user-guide/process-engine/metrics.md#built-in-metrics">}}) in `ACT_RU_METER_LOG` every 15 minutes.

## Task Metrics Log (ACT_RU_TASK_METER_LOG)

The `ACT_RU_TASK_METER_LOG` table contains a collection of task related metrics that can help draw conclusions about usage, load
and performance of the BPM platform. Task metrics contain a pseudonymized and fixed-length value of task assignees and their time of appearance. Please find detailed information about how task metrics are collected in the [Metrics User Guide]({{< ref "/user-guide/process-engine/metrics.md">}}).

Every assignment of a task to an assignee will create one row in `ACT_RU_TASK_METER_LOG`.

## Business Event Outbox (ACT_RU_BUS_EVT_OBX) — Enterprise Edition

The `ACT_RU_BUS_EVT_OBX` table backs [Business Events]({{< ref "/user-guide/process-engine/business-events.md" >}}) (Enterprise Edition), available since EximeeBPMS 1.2.16-ee. It implements the **transactional outbox pattern**: a row is inserted in the same transaction as the business change it describes, and a background dispatcher later reads undelivered rows and hands them to the configured publisher. The table is generic across all [business event types]({{< ref "/user-guide/process-engine/business-events.md" >}}#business-event-types) — adding a new event type (e.g. the job, batch, incident, external task, activity instance, DMN decision, form property, and user operation log events added in [1.3.1-ee]({{< ref "/release-notes/release-notes-1.3-ee.md" >}}#131-ee)) does not require a schema change, since the event payload itself is stored as an opaque JSON string.

<table class="table desc-table">
  <tr><th>Column</th><th>Type</th><th>Description</th></tr>
  <tr><td><code>ID_</code></td><td><code>bigint</code></td><td>Primary key, auto-generated.</td></tr>
  <tr><td><code>CREATED_DATE_</code></td><td><code>timestamp</code></td><td>When the row was written — i.e. when the underlying business change committed, not when it was dispatched.</td></tr>
  <tr><td><code>BUSINESS_EVENT_</code></td><td><code>clob</code></td><td>The business event's payload, serialized to JSON. See the <a href="{{< ref "/user-guide/process-engine/business-events-fields.md" >}}">Business Event Field Reference</a> for the fields behind each event type.</td></tr>
  <tr><td><code>EVENT_TYPE_</code></td><td><code>varchar(255)</code></td><td>The fully-qualified event type, e.g. <code>bpms:task-instance:complete</code> — matches <code>businessEventType</code> inside the payload.</td></tr>
  <tr><td><code>PROC_INST_ID_</code></td><td><code>varchar(64)</code></td><td>Process instance id, when the event has a process context; otherwise <code>NULL</code>.</td></tr>
  <tr><td><code>ROOT_PROC_INST_ID_</code></td><td><code>varchar(64)</code></td><td>Root process instance id (top of the call-activity chain), when applicable.</td></tr>
  <tr><td><code>PROC_DEF_KEY_</code></td><td><code>varchar(255)</code></td><td>Process definition key, when the event has a process context.</td></tr>
  <tr><td><code>TASK_ID_</code></td><td><code>varchar(64)</code></td><td>Task id, when the event is scoped to a task.</td></tr>
  <tr><td><code>PROCESSED_</code></td><td><code>boolean</code></td><td>Whether the dispatcher has successfully delivered this row to the configured publisher. Defaults to <code>false</code>.</td></tr>
  <tr><td><code>PROCESSED_DATE_</code></td><td><code>timestamp</code></td><td>When the row was marked delivered; <code>NULL</code> until then.</td></tr>
</table>

There is no foreign key relationship from `ACT_RU_BUS_EVT_OBX` to the core runtime tables — by design, the outbox must survive the deletion of the process instance or task it describes. Delivered rows are removed automatically past their retention period; see [Business Events — Configuration]({{< ref "/user-guide/process-engine/business-events.md" >}}#configuration).

The table is indexed on `PROC_INST_ID_` and `TASK_ID_`, so deleting a process instance's or a standalone task's events does not scan it, and on its undelivered rows (`ACT_IDX_BEO_UNPROCESSED`), which the dispatcher reads in `ID_` order. The `TASK_ID_` index was added in 1.4.2-ee (Enterprise Edition only); an existing schema gets it from the patch script `$DATABASENAME_engine_1.4_patch_1.4.1_to_1.4.2_1.sql`, which Liquibase skips when the table does not exist.

## Script Violation Log (ACT_RU_SCRIPT_VIOLATION)

The `ACT_RU_SCRIPT_VIOLATION` table stores violation events recorded by [Script Guard]({{< ref "/user-guide/process-engine/script-guard.md" >}}). A row is inserted each time a script triggers a security rule while Script Guard is in `ENFORCE` or `AUDIT` mode. This table is available from EximeeBPMS 1.3.0.

<table class="table desc-table">
  <tr><th>Column</th><th>Type</th><th>Description</th></tr>
  <tr><td><code>ID_</code></td><td><code>varchar(64)</code></td><td>Primary key.</td></tr>
  <tr><td><code>TIMESTAMP_</code></td><td><code>timestamp</code></td><td>Time at which the violation was detected.</td></tr>
  <tr><td><code>PROC_DEF_KEY_</code></td><td><code>varchar(255)</code></td><td>Key of the process definition containing the offending script.</td></tr>
  <tr><td><code>ACTIVITY_ID_</code></td><td><code>varchar(255)</code></td><td>ID of the BPMN element (e.g., Script Task) that triggered the violation.</td></tr>
  <tr><td><code>LANGUAGE_</code></td><td><code>varchar(64)</code></td><td>Scripting language (e.g., <code>groovy</code>, <code>javascript</code>).</td></tr>
  <tr><td><code>SOURCE_TYPE_</code></td><td><code>varchar(64)</code></td><td>Origin of the script source: <code>INLINE_SOURCE</code>, <code>DYNAMIC_SOURCE</code>, <code>RESOURCE</code>, <code>DYNAMIC_RESOURCE</code>, <code>EXPRESSION</code>, or <code>UNKNOWN</code>.</td></tr>
  <tr><td><code>ORIGIN_</code></td><td><code>varchar(64)</code></td><td>Who submitted the script: <code>USER</code>, <code>PROCESS_APPLICATION</code>, <code>PLATFORM</code>, or <code>UNKNOWN</code>.</td></tr>
  <tr><td><code>RULE_CODE_</code></td><td><code>varchar(255)</code></td><td>Machine-readable rule code that matched (e.g., <code>SCRIPT_SECURITY_RUNTIME_EXEC</code>).</td></tr>
  <tr><td><code>REASON_</code></td><td><code>varchar(1000)</code></td><td>Human-readable explanation of why the script was flagged.</td></tr>
</table>

Older records can be purged automatically by setting `retention-days` in the [Script Guard configuration]({{< ref "/user-guide/process-engine/script-guard.md#configuration" >}}).

The table is indexed on `TIMESTAMP_`, so that cleanup finds expired rows without scanning it. The index was added in 1.4.2-ee (Enterprise Edition only); an existing schema gets it from the patch script `$DATABASENAME_engine_1.4_patch_1.4.1_to_1.4.2_2.sql`, which Liquibase skips when the table does not exist.

{{< note title="Schemas installed from the SQL distribution, 1.2.19-ee to 1.4.1-ee" class="warning" >}}
The engine create script in `eximeebpms-sql-scripts` of these versions does not create `ACT_RU_SCRIPT_VIOLATION`. In Script Guard's `AUDIT` mode, an operation whose script triggers a rule then fails instead of recording the violation. Start the engine once with `databaseSchemaUpdate` set to `true` and Script Guard not `DISABLED`, which creates the missing table with its index, then skip the `_2` patch script.
{{< /note >}}

When you apply the patch scripts by hand, skip one whose table does not exist: the engine creates `ACT_RU_BUS_EVT_OBX` only with business events enabled and `ACT_RU_SCRIPT_VIOLATION` only when Script Guard is not `DISABLED`, each with its index. On MySQL and MariaDB, `_2` also changes `ACT_RU_SCRIPT_VIOLATION.TIMESTAMP_` from `timestamp(3)` to `datetime(3)`. This rewrites the table, blocking violation writes while it runs, and stores each value in the session time zone, so run it with the time zone the engine's connections use.

The patch script `$DATABASENAME_engine_1.4_patch_1.4.3_to_1.4.4_2.sql` (Enterprise Edition only) belongs to the change that stores dates in UTC ([Database Time Zone: Migrating Dates to UTC]({{< ref "/update/database-time-zone.md" >}})). On MySQL and MariaDB it changes six history columns from `timestamp` to `datetime`: `ACT_HI_IDENTITYLINK.TIMESTAMP_`, `ACT_HI_OP_LOG.TIMESTAMP_`, `ACT_HI_INCIDENT.CREATE_TIME_` and `END_TIME_`, `ACT_HI_EXT_TASK_LOG.TIMESTAMP_` and `ACT_HI_ADHOC_TURN.TIMESTAMP_`. A `timestamp` column is read and written in the session time zone and rejects the UTC hour that does not exist locally at the start of daylight saving time. The change rewrites those tables, blocking history writes while it runs, so run it with the time zone the engine's connections use. On the other databases the script only records the schema version. Liquibase skips it when the history tables do not exist.

## Batch Item Authorization (ACT_RU_BATCH, ACT_HI_BATCH_SKIPPED_ITEM) — Enterprise Edition

The column `ACT_RU_BATCH.CREATOR_AUTH_ID_` references a row of `ACT_GE_BYTEARRAY` that holds, as JSON, the user id, groups and tenants of the user who created the batch, and whether the authorization and tenant checks were on. Both are written once, when the batch is created, and deleted with the batch; `NULL` means the batch was created before the upgrade or by an engine without [batch item authorization]({{< ref "/user-guide/process-engine/batch.md#batch-item-authorization" >}}), and its items are not checked.

The table `ACT_HI_BATCH_SKIPPED_ITEM` records every batch item that was skipped because the batch creator may not change it, with the batch id and type, the item id and type, the reason (`NOT_AUTHORIZED` or `NOT_AUTHORIZED_TENANT`), a message, the batch's tenant, the creation time and the removal time. It is written at every history level and has no foreign key to the batch tables, so an entry outlives a batch that has no historic batch. History cleanup deletes it by its removal time.

An existing schema gets the table from the patch script `$DATABASENAME_engine_1.4_patch_1.4.5_to_1.4.6.sql`, which Liquibase skips when the history tables do not exist, and the column from `$DATABASENAME_engine_1.4_patch_1.4.5_to_1.4.6_2.sql`.

# Entity Relationship Diagrams

{{< note title="" class="info" >}}
  The database is not part of the **public API**. The database schema may change for MINOR and MAJOR version updates.

  **Please note:**
  The following diagrams are based on the MySQL database schema. For other databases the diagram may be slightly different.
{{< /note >}}


The following Entity Relationship Diagrams visualize the database tables and their explicit foreign key constraints, grouped by Engine with focus on BPMN, Engine with focus on DMN, the Engine History and the Identity. Please note that the diagrams do not visualize implicit connections between the tables.

{{< note title="" class="info" >}}
These diagrams include the **next Enterprise release**, including the business-key lock table. Its ad-hoc turn-history
and model-usage tables are Enterprise-only additions to the shared baseline.
For Community Edition 1.4.0, use that version’s schema reference and diagrams.
{{< /note >}}

These diagrams are generated from the engine's own schema definition rather than drawn by hand, so they describe the tables and foreign keys a release actually creates.

## Engine BPMN

{{< img src="../../img/erd_bpmn.svg" title="BPMN Tables" >}}


## Engine DMN

{{< img src="../../img/erd_dmn.svg" title="DMN Tables" >}}


## History

To allow different configurations and to keep the tables more flexible, the history tables contain no foreign key constraints. The relationships shown there are the ones the column names imply — `PROC_INST_ID_`, `TASK_ID_` and the like — drawn as dashed lines to make clear that the database does not enforce them.

{{< img src="../../img/erd_history.svg" title="History Tables" >}}


## Identity

{{< img src="../../img/erd_identity.svg" title="Identity Tables" >}}

## Replaced ad-hoc turn usage reports

{{< note title="Enterprise Edition only" class="warning" >}}
The ad-hoc turn-history tables are part of EximeeBPMS Enterprise Edition 1.4.3-ee and later only.
{{< /note >}}

`ACT_HI_ADHOC_USAGE` stores one immutable model-usage report per worker attempt of
a REPLACED turn. `ID_` is its idempotency key and `TURN_ID_` references
`ACT_HI_ADHOC_TURN` by convention; there are no foreign keys in history. Reports
also carry `PROC_INST_ID_`, `ROOT_PROC_INST_ID_` and `REMOVAL_TIME_` with indexes
for history deletion and retention updates. The engine deletes reports explicitly
after their parent turns; bounded retention cleanup only removes eligible reports
whose turn is gone. Reporting locks the parent and copies its current retention
metadata. When a turn has more reports than one cleanup batch can remove,
subsequent batches drain the remainder. A late report cannot recreate usage
after its parent turn has been removed. Model calls and nullable input/output token counts are summed into the
parent turn. The table is included in fresh history schemas and the released
1.4.2-to-1.4.3 upgrade for every supported database.
