---

title: "Automatic Schema Migration"
weight: 04

menu:
  main:
    name: "Automatic Schema Migration"
    identifier: "installation-guide-database-schema-migration"
    parent: "installation-guide"
    pre: "Let the engine or the schema migration tool bring the database schema to the engine's version."

---

{{< note title="Enterprise Edition only" class="warning" >}}
Automatic schema migration at engine start and the `schema-migrate` tool are available in Enterprise Edition 1.4.5-ee and later.
{{< /note >}}

The engine can bring an existing database schema to the version of its library by itself: at engine start with the
`databaseSchemaUpdate` value `auto`, or before a rollout with the schema migration tool `schema-migrate`. Both apply the
same upgrade scripts as the [manual and Liquibase routes]({{< ref "/installation/database-schema.md" >}}), including new
indexes, and both work from version 1.2 of the schema on. An older schema is refused; update it to 1.2 with the upgrade
scripts first.

# How the migration decides what to run

The migration reads the database catalog to check DDL results, such as a column, table or index being present.
It runs statements whose result is missing and records a schema-log row for DDL steps whose objects are already
present. A table that exists without the columns the script creates is refused. Complete or restore it by hand.

The 1.4.5-ee start-time backfill uses its entry in `ACT_GE_SCHEMA_LOG` as proof of completion. The migration records
that entry after the update succeeds. Fresh schemas record the backfill as satisfied because they have no
pre-upgrade instances.

Statements run in autocommit, in the order of the scripts. There is no rollback: if a statement fails, the statements
before it stay applied, the migration stops and names the step and the statement number, and the next run completes the
step. **Back up the database before a migration that contains a destructive or a heavy step** (both are listed by `status`
and marked in the preview).

# Values of `databaseSchemaUpdate`

| Value | At engine start |
|---|---|
| `auto` | Applies every missing upgrade step under a lock shared by all nodes, then starts. A database without EximeeBPMS tables gets them as with `true`. |
| `validate` | Refuses the start when a required upgrade step is missing; an index that was only deferred causes a warning. Changes nothing. |
| `false` | Starts and logs a warning (`ENGINE-03152`) that names the missing steps. Changes nothing. |
| `off` | No check, no change. |

See [Database Configuration]({{< ref "/user-guide/process-engine/database/database-configuration.md" >}}) for every value.
In YAML, quote `'off'`: an unquoted `off` is read as `false`.

`auto` suits development, test and small installations. For production, migrate before the rollout with the tool and run the
nodes with `validate` (see [Production rollout](#production-rollout)).

# Settings

Indexes on tables created in the same step use plain DDL because the tables are empty. PostgreSQL builds partial indexes concurrently when online index builds are enabled. Unique indexes are never deferred: on existing tables they require online support, except when index mode is explicitly `off`.

| Engine property | Spring Boot and Run (`eximeebpms.bpm.database.`) | Default | Meaning |
|---|---|---|---|
| `schemaUpdateAllowDestructiveSteps` | `schema-update-allow-destructive-steps` | `false` | Allows a step that removes a feature with its data. The only such step is the removal of the CMMN tables in the update to 1.4; it is also refused while active case instances exist. |
| `schemaUpdateOnlineIndexes` | `schema-update-online-indexes` | `deferred` | `deferred`: new indexes are built online where the database and its edition allow it, otherwise left pending for a maintenance window while the other steps run. `preferred`: online where possible, otherwise plainly. `required`: online or refused. `off`: plainly. |
| `schemaUpdateStatementLockTimeoutSeconds` | `schema-update-statement-lock-timeout-seconds` | `30` | How long one statement waits for its table lock before it fails; a failed non-unique online index is deferred only in `deferred` mode. In `preferred` or `required` mode the migration fails. |
| `schemaUpdateLockTimeoutSeconds` | `schema-update-lock-timeout-seconds` | `600` | How long a node waits for the migration lock of a node that stopped responding before its start is refused. |
| `schemaUpdateIgnoreLiquibase` | `schema-update-ignore-liquibase` | `false` | Allows migrating a database whose schema is managed with the EximeeBPMS Liquibase changelog (see [Liquibase](#liquibase)). |

On a shared engine (Tomcat `bpm-platform.xml`, WildFly `standalone.xml`), set them as engine `<property>` elements; in
Quarkus, as generic configuration properties.

# The lock and `unlock`

One node migrates at a time. The lock is a row named `schema.migration.lock` in `ACT_GE_PROPERTY` that its holder renews
every 10 seconds. Other nodes wait while it is renewed. A lock that has not been renewed for 60 seconds belongs to a node
that stopped: the others wait for it up to `schemaUpdateLockTimeoutSeconds`, then refuse to start, naming the holder. It is
never taken over. Once you have checked that the holder has stopped, release it with `schema-migrate unlock` and start again.

`schemaUpdateLockTimeoutSeconds` counts only while the lock is not renewed. As long as its holder keeps renewing it, a node
waits without a limit, however long the migration takes: a node that starts during a long migration on another node does not
fail, it waits. Size start-up and readiness probes for the longest migration you expect, or run the migration with the tool
before the rollout (see below).

The migration needs **two free connections** of the data source (one for the statements, one for the lock); with fewer,
the start is refused with a message naming the minimum.

# The schema migration tool

`schema-migrate` runs the migration without starting a server.

| Distribution | Command |
|---|---|
| Run | `schema-migrate.sh` / `schema-migrate.bat`, next to `start.sh`; reads `configuration/default.yml` (or `production.yml` with `--production`) and the JDBC driver from `configuration/userlib`. `start.sh --schema-migrate` migrates first and starts Run only if the migration succeeds. |
| Tomcat | `schema-migrate.sh` / `schema-migrate.bat` in the distribution's root, with the JDBC drivers of Tomcat's `lib`. |
| WildFly | `schema-migrate.sh` / `schema-migrate.bat` in the distribution's root; pass the JDBC driver with `--driver`, as WildFly keeps drivers in modules. |
| Docker image | `<image> schema-migrate <command>` with the image's `DB_*` and `WAIT_FOR` variables (see the image's documentation). |

Commands:

* `migrate` applies the missing steps. On an empty database it creates the schema with the create scripts of every
  component and records every step; run it only once at a time on an empty database. `migrate --indexes-only` builds only
  pending indexes whose tables and required columns already exist. For example, step 1508 waits for the
  `START_TIME_` column added by step 1506 on every database that gets its index.
* `preview [--output <file>]` writes the SQL a migration would run, without running it and without taking the lock (to
  standard output by default), for a DBA's review.
* `status` lists the steps that are pending, partly applied, conflicting or not recorded.
* `unlock` releases the migration lock; only after its holder has stopped.

The Tomcat, WildFly and stand-alone tool read a properties file given with `--config <file>`:

```properties
jdbc.url=jdbc:postgresql://db.example.com:5432/eximeebpms
jdbc.username=eximeebpms
jdbc.password=secret
# optional: jdbc.driver, database.type, database.table-prefix
database.schema-update-allow-destructive-steps=false
database.schema-update-online-indexes=deferred
```

Each key can be set or overridden by an environment variable: `EXIMEEBPMS_` followed by the key in upper case with `.` and
`-` replaced by `_`, e.g. `EXIMEEBPMS_JDBC_PASSWORD`. Unknown keys are refused. **Put the password in `jdbc.password`, never
in the JDBC URL**: a driver's error message can quote the URL. Java options for the tool go in `SCHEMA_MIGRATION_JAVA_OPTS`.
The Tomcat and WildFly scripts do not use the server's `JAVA_OPTS`; the Run scripts (`schema-migrate.sh`, `start.sh
--schema-migrate`) use `JAVA_OPTS` too, so system properties set there (a data source, a truststore) apply to the migration as
to the start.

Exit codes:

| Code | Meaning |
|---|---|
| `0` | Done, or nothing to do. |
| `1` | A step failed, or a database error. |
| `2` | The migration lock was not released in time. |
| `3` | A destructive step without its setting. |
| `4` | A configuration error. |
| `5` | An unrecognised schema, or a step that cannot be completed. |

# Production rollout

1. Back up the database if the release contains a destructive or a heavy step (`schema-migrate status` or `preview`).
2. Run `schema-migrate migrate` before the rollout, for example as a Kubernetes Job or a pre-upgrade hook, with an account
   that may change the schema. Review its `preview` first if your DBA wants to.
3. Run the nodes with `databaseSchemaUpdate` `validate` and an account that need not change the schema. A node then refuses
   to start on a schema the migration has not completed.

If the nodes run with `auto` instead, give them a start-up probe long enough for the migration (Kubernetes `startupProbe`):
the first node migrates while the others wait for its lock, for as long as it renews it (see [the lock](#the-lock-and-unlock)).
A new pod can therefore stay not ready for the whole of a long migration that another node runs.

A rolling update stays possible: the upgrade steps add tables, columns and indexes that older nodes ignore. The removal of the
CMMN tables in the update to 1.4 is the exception and needs its own setting.

# Heavy steps

Some steps rewrite large tables and block writes to them while they run; the migration logs a warning with the table and its
row count before it runs one, and `status` and the preview mark them. They include the start-time backfill (1507)
for all supported databases, the conversion of six history date columns on
MySQL and MariaDB (`1.4.3_to_1.4.4_2`) and the removal of the CMMN columns in the update to 1.4 on MySQL, MariaDB, Oracle and
Db2. On Db2, the tables whose columns are removed must be reorganized: the migration runs `REORG TABLE` through
`SYSPROC.ADMIN_CMD` (also shown in the preview). For large installations, run releases with heavy steps with the tool in a
maintenance window.

# Runtime process-instance start time

When moving from 1.4.4-ee to 1.4.5-ee, first apply the schema upgrade. The column
`ACT_RU_EXECUTION.START_TIME_` is required by the new engine. The upgrade also
fills it for existing process instances whose start time is available in
`ACT_HI_PROCINST`. If that table is absent, skip the backfill script in a
manual upgrade. The automatic tool and Liquibase handle that condition. Configure
your SQL client to stop at the first error when running the shipped scripts or
a generated preview. The backfill's last statement records completion.

The backfill writes in one transaction and can hold locks on execution rows
until it commits. Run it in a maintenance window on large installations. Use
`schema-migrate` for a concurrent PostgreSQL index build. The manual upgrade
script and Liquibase build the index with plain DDL, which can block writes.

On MySQL and MariaDB, the manual scripts that add the column and the index can
be run again after an interruption: they skip the column if it already exists as
a nullable `DATETIME`, skip an existing index, and record the step only after
it. An existing `START_TIME_` with another definition, such as `DATE` or
`NOT NULL`, stops step 1506 with a duplicate-column error before the step is
recorded; correct or drop that column, then run the script again.

On Db2, the Liquibase rollback of this upgrade drops the column and then
reorganizes `ACT_RU_EXECUTION` through `SYSPROC.ADMIN_CMD`, so the rollback
account needs EXECUTE on that procedure and REORG authority on the table.
Without it, the rollback fails and the column stays. `REORG TABLE` commits on
its own, so if the connection breaks during this rollback, the column can
already be gone while Liquibase still lists the changeset as applied. To
recover, connect with the database and default schema of the original Liquibase
run, so that the steps below act on its engine tables and tracking tables:

1. Make sure the interrupted Liquibase process is no longer running.
2. Check that `START_TIME_` is absent. If `ACT_RU_EXECUTION` is still
   REORG-pending, run `call SYSPROC.ADMIN_CMD('REORG TABLE ACT_RU_EXECUTION')`
   and check that the pending state has cleared.
3. Delete the row `1506` from `ACT_GE_SCHEMA_LOG` and the changeset row from
   the changelog table configured for that run (`DATABASECHANGELOG` by default,
   qualified with the Liquibase schema if one was configured, for example with
   `liquibase-schema-name`) identified by `ID = '1.4.4-to-1.4.5'`,
   `AUTHOR = 'EximeeBPMS'` and the `FILENAME` of your EximeeBPMS changelog,
   then commit.
4. If the interrupted process left its lock, run `liquibase release-locks` with
   the same connection, schema and tracking-table settings as the original run.

On MySQL and MariaDB, the Liquibase rollback replaces the new index with
`ACT_IDX_EXEC_PDEF_FK` on `PROC_DEF_ID_`, because InnoDB needs an index for the
foreign key to `ACT_RE_PROCDEF`. That index stays after a later upgrade, where
it is redundant but harmless.

On Oracle, a manual patch script or Liquibase update that stops at its DDL
statement has already recorded the step in `ACT_GE_SCHEMA_LOG`, because Oracle
commits before DDL. Before running it again, check that the step's object is
still missing (for 1506, the `START_TIME_` column), delete the row, for example
`delete from ACT_GE_SCHEMA_LOG where ID_ = '1506'`, and commit. The automatic
migration checks the catalog and does not need this.

During a rolling upgrade, a node on 1.4.4-ee can still create an instance after
the backfill. After upgrading all nodes, run this update once if you need to
recover those start times and the history table exists. Already populated values
are preserved.

```sql
update ACT_RU_EXECUTION
set START_TIME_ = (select H.START_TIME_ from ACT_HI_PROCINST H where H.PROC_INST_ID_ = ACT_RU_EXECUTION.ID_)
where ID_ = PROC_INST_ID_ and START_TIME_ is null
  and exists (select 1 from ACT_HI_PROCINST H where H.PROC_INST_ID_ = ACT_RU_EXECUTION.ID_);
```

# Database account rights

The migration reads the catalog of the engine schema. An account that cannot see all of it is refused, because a missing
object could not be told from a hidden one; the message names the right:

* SQL Server: `VIEW DEFINITION` on the schema.
* Oracle, when another user owns the tables: access to the owner's tables, so that its entries in the `ALL_*` views are
  visible.
* Oracle: no extra grant. The migration sets `DDL_LOCK_TIMEOUT` for its session and restores the session's own value
  afterwards; it reads that value from `SYS.V_$PARAMETER` when the account may (`SELECT` on it), otherwise it restores the
  Oracle default of `0`.
* Db2: `EXECUTE` on `SYSPROC.ADMIN_GET_TAB_INFO` (or SQLADM/DBADM). `validate` and `auto` read it at every start, also on a
  schema that is current, because Db2 requires a `REORG` after some column changes and the migration must know whether one is
  pending; an account without it is refused with the missing right named. The migration itself also needs `EXECUTE` on
  `SYSPROC.ADMIN_CMD` and REORG authority on the engine tables (CONTROL, or SQLADM/DBADM).

Applying DDL needs the right to change the schema. On MySQL and MariaDB, the manual and Liquibase scripts of
steps 1506 and 1508 also need `SELECT` and `UPDATE` on `ACT_GE_SCHEMA_LOG`, because they record the step with
`on duplicate key update`. Backfill step 1507 also needs `SELECT` and `UPDATE` on
`ACT_RU_EXECUTION`, `SELECT` on `ACT_HI_PROCINST`, and `INSERT` on `ACT_GE_SCHEMA_LOG`.
The commands `validate`, `false`, `status` and `preview` only read.

# Table prefix

The upgrade scripts name the tables without a prefix. The migration supports no prefix, or a prefix that is the connection's
current schema (`MYSCHEMA.`). Any other prefix is refused by `auto`, `validate` and the tool; use the manual route. With
`false`, the check is skipped with one info line. If the engine finds existing tables outside the connection's current schema while the migration sees none there, `auto` refuses startup (`ENGINE-03165`). Set the connection's current schema to the schema holding the engine tables before using automatic migration.

# Liquibase

A database with EximeeBPMS change sets in `DATABASECHANGELOG` is refused, so that Liquibase and the migration do not apply
the same scripts twice. To stay with Liquibase, run the nodes with `validate` or `false` and keep applying the changelog. To
switch to the automatic migration, set `schema-update-ignore-liquibase` to `true`; Liquibase's tables stay but are no longer
consulted. If you return to Liquibase later, run its `changelogSync` first, so that it records the change sets the migration
applied.


# Recovery after a failed step

Stop the migration process and inspect `status`, the failed step and statement number, and its SQL preview when available. If a conflicting object prevents preview generation, inspect the shipped dialect script in `org/eximeebpms/bpm/engine/db/upgrade/` instead. A failed step can leave earlier statements committed. Back up the database before changing partially migrated objects. Do not unlock a lease until its previous holder has stopped; after that, use `schema-migrate unlock` if needed.

* **1400 / 1500 (script security, outbox and CMMN):** compare the existing tables and columns with the preview or the corresponding shipped dialect upgrade script. Already completed changes are retained; rerun `migrate` to execute only the missing changes. CMMN removal requires the explicit destructive opt-in and no active case instances. Export required CMMN history before permitting it; migration does not preserve that history.
* **Index steps (1501, 1502, 1504, 1508 and indexes in mixed steps):** inspect the named index and its table. A PostgreSQL `INVALID` index is detected and rebuilt by the next online migration. With `deferred`, a failed non-unique online build can remain pending; use `migrate --indexes-only` in a maintenance window. For another mode, resolve the lock or database error and rerun.
* **1503 (ad-hoc history):** missing tables and indexes can be completed by rerunning. A table whose columns contradict the script is refused. Compare it with the shipped `<db>_engine_1.4_patch_1.4.2_to_1.4.3.sql` upgrade script and restore or repair the contradictory object under DBA control before rerunning; do not drop a populated history table merely to bypass the check.
* **1505 (history timestamp conversion):** on MySQL/MariaDB, earlier conversions may already be committed. Resolve the reported data, space or lock problem, then rerun; columns already converted are retained. The conversion can rewrite large tables, so complete it in the maintenance window.
* **1507 (runtime start-time backfill):** resolve the update error and retry. If a client continued after a failed
  update and wrote the completion row, run the [idempotent update](#runtime-process-instance-start-time) under DBA control
  to fill the missing values before relying on the completion row.
* **Db2 REORG pending:** the preview identifies the required reorganizations. `migrate` performs them under its lease before continuing, and reports a failure if the account lacks the required authority. Grant the documented table/administrative authority or have the DBA execute the previewed REORG, then rerun. An interrupted REORG must be resolved using Db2's reported utility state before retrying.

Finish with `status` and start nodes with `validate`. Deferred secondary indexes may still produce warnings; schedule their completion separately. There is no automatic down-migration. If the intended state cannot be recovered safely, restore the pre-migration backup using a coordinated procedure with all writers stopped.
