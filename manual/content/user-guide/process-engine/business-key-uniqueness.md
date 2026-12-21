---
title: 'Business Key Uniqueness'
weight: 225
menu:
  main:
    identifier: "user-guide-business-key-uniqueness"
    parent: "user-guide-process-engine"
---

{{< note title="Enterprise Edition only" class="warning" >}}
This optional plugin is introduced in the next Enterprise release. It is not part of Community Edition 1.4.0.
{{< /note >}}

The business key uniqueness plugin prevents independent process instance hierarchies from using the same business key. The check is global across process definitions and tenants. It covers running instances and finished instances while their history is retained. A root instance and its subprocesses may share a key. The plugin does not assign or propagate keys.

Keys remain mutable: `setProcessBusinessKey` may change a key repeatedly, provided another hierarchy does not hold the new value. Null and blank keys are ignored. Comparison is exact, including letter case and trailing spaces, on every supported database with its default comparison settings. Do not run the engine with case-insensitive comparison, such as H2 with `IGNORECASE=TRUE` or Oracle with `NLS_COMP=LINGUISTIC`: keys that differ only in letter case then count as conflicts, but are not serialized against each other. Existing duplicates are not cleaned up or rejected at startup. Setting an unchanged key is not checked. Starting a subprocess with its root's key is accepted; it locks the key's stripe like any other start.

Deleting the history of a finished process instance, including through history cleanup, frees its key. A running instance holds its key even if its history is already removed, for example with `historyRemovalTimeStrategy=start`. Set history retention accordingly; this mechanism is not a permanent reservation register.

## Enable the plugin

Run, Tomcat and WildFly ship the jar but do not register it. Without registration, business keys behave as before. Register `org.eximeebpms.bpm.engine.plugin.businesskey.BusinessKeyUniquenessEnginePlugin` to enable it. The `mode` parameter accepts:

| Mode | Behavior |
| --- | --- |
| `enforce` | Default after registration. Reject a conflicting key. |
| `log-only` | Log conflicts at WARN and allow the operation. Useful before enforcing the rule on existing deployments. |
| `off` | Install no handler and perform no uniqueness checks. |

The optional `restartContinuesCase` parameter, `false` by default, lets a restart continue a case with its business key; see [Restarting a process instance](#restarting-a-process-instance).

### Run

Add to the Run YAML configuration:

```yaml
eximeebpms.bpm.run.process-engine-plugins:
  - plugin-class: org.eximeebpms.bpm.engine.plugin.businesskey.BusinessKeyUniquenessEnginePlugin
    plugin-parameters:
      mode: enforce
      # restartContinuesCase: true
```

For an environment-based configuration, the equivalent `SPRING_APPLICATION_JSON` value is:

```json
{"eximeebpms.bpm.run.process-engine-plugins":[{"plugin-class":"org.eximeebpms.bpm.engine.plugin.businesskey.BusinessKeyUniquenessEnginePlugin","plugin-parameters":{"mode":"enforce"}}]}
```

### Tomcat and WildFly

In Tomcat's `bpm-platform.xml`, add a plugin inside the process engine's `<plugins>` element. The same plugin element is supported in the WildFly subsystem's process engine configuration in `standalone.xml` or `domain.xml`:

```xml
<plugin>
  <class>org.eximeebpms.bpm.engine.plugin.businesskey.BusinessKeyUniquenessEnginePlugin</class>
  <properties>
    <property name="mode">enforce</property>
  </properties>
</plugin>
```

### Embedded Spring Boot and Quarkus

Add the artifact `org.eximeebpms.bpm:eximeebpms-engine-plugin-business-key-uniqueness` with the same version as the engine. The Spring Boot starter does not add this dependency. Declare a Spring bean:

```java
@Bean
public BusinessKeyUniquenessEnginePlugin businessKeyUniquenessPlugin() {
  BusinessKeyUniquenessEnginePlugin plugin = new BusinessKeyUniquenessEnginePlugin();
  plugin.setMode("enforce");
  return plugin;
}
```

For Quarkus, add an instance to `getProcessEnginePlugins()` on the `QuarkusProcessEngineConfiguration` produced by the application's CDI producer, before the engine is built. Keep the database history settings below enabled.

## Database and history requirements

All supported SQL dialects use the same transaction-scoped row-lock mechanism, including H2. The engine schema always contains `ACT_GE_BUSINESS_KEY_LOCK`, with stripes 0–1023, even when the plugin is absent or off. Only this plugin uses it. The engine purge operation preserves its rows.

For a fresh schema, normal schema creation creates and populates the table. On an existing schema, `databaseSchemaUpdate=true` adds the missing component on the next start. With `false` or `validate`, the engine refuses to start (`ENGINE-03056`, missing component `business.key.lock`) until both patch scripts ending in `1.4.5_to_1.4.6_3.sql` and `_4.sql` are applied, even when the plugin is not registered. Apply them, or use the engine's migration tool, before replacing the engine binaries. Liquibase and `databaseSchemaUpdate=auto` recognize a component already created by `true`.

The engine checks only that the table exists. The plugin also requires all 1024 stripe rows and otherwise refuses to start with its own message. This happens when `_3` was applied without `_4`, or when `databaseSchemaUpdate=true` created the table but failed to fill it, since `true` does not retry a table that exists. Run the `_4` script again, which inserts only the missing stripes. After a failed fill by `true`, starting once with `auto` also inserts them.

For raw SQL upgrades after `true`, inspect whether the table exists first. H2, PostgreSQL and MySQL/MariaDB guard table creation; on Oracle, DB2 and SQL Server, omit that script's `CREATE TABLE` statement if the table already exists. The row population inserts only missing stripes. Do not remove the stripes while engines are running.

Use `auto` or a single migration node for a multi-node upgrade. Several nodes on `true` can race when creating a missing component, causing one startup to fail until restarted.

With the plugin enabled, startup fails unless database history is enabled (`dbHistoryUsed=true`, `enableDefaultDbHistoryEventHandler=true`), no explicit `historyEventHandler` replaces the normal handler chain, and the history level produces process instance start and update events (`activity`, `audit` or `full`). The lock table must hold every stripe exactly once. Missing rows at runtime fail the command instead of bypassing locking.

Starts and key changes of processes listed in `historyExcludedProcessDefinitionKeys` are not checked. Their running instances still hold their keys against other processes. The plugin warns at startup if this list is nonempty.

## Transactions, errors and logs

Use READ COMMITTED isolation, which the engine checks by default. Disabling the check with `skipIsolationLevelCheck` and using a snapshot from an earlier point in the transaction can invalidate the uniqueness guarantee.

A lock is held until the whole transaction ends, including synchronous delegates and any surrounding Spring transaction. Different keys can share a stripe and wait for one another. Transactions acquiring multiple stripes can deadlock; the database detects a deadlock and fails one of the transactions. A wait otherwise lasts until the database's lock timeout, which by default is unlimited on PostgreSQL, SQL Server and Oracle. These errors fail the command or cause the usual job retry. Keep transactions that start processes or change business keys short, and avoid wrapping unrelated starts in a long transaction.

A refusal throws `BusinessKeyAlreadyExistsException`, whose message starts with `businessKeyAlreadyExists`. Synchronous REST calls return `409 Conflict`, including start, start-form submission, restart, correlation, modification, job execution and synchronous work reached by task completion. Wrapped exceptions retain that marker in the response message. An asynchronous operation fails in its job and may create an incident; it has no synchronous REST conflict response.

### Restarting a process instance

Restarting a process instance with its original business key is refused while the original instance's history exists, because the restarted instance starts a new hierarchy and the original one still holds the key. Restart with `withoutBusinessKey`; the restart API cannot set a different key, so assign a new one in the restarted instance, for example with `setProcessBusinessKey` in its process. The refusal names the restarted instance:

```
businessKeyAlreadyExists: Restart keeps the business key of the restarted instance [bk=ORDER-1, restartedPi=<id>]; restart without business key, then set a new key in the restarted instance
```

The plugin logs it as `BUSINESS-KEY-00004`. A restart refused because another hierarchy holds the key uses the general message and `BUSINESS-KEY-00003`.

A synchronous restart of several instances is one transaction: one refusal rolls back the whole request. An asynchronous restart refuses instance by instance in batch jobs. Cockpit shows the failed jobs on the batch page, with the message shortened. Retrying a refused job cannot succeed while the original history exists. Delete the failed jobs, or delete the batch, and restart those instances again `withoutBusinessKey`. Prefer an asynchronous restart for many instances.

To treat such a restart as a continuation of the same case, set `restartContinuesCase` to `true`. The restart is then accepted when only the restart chain holds the key: the restarted instance, the instances it was restarted from, and their sub-process instances. Restarting a continuation again is accepted as well. The chain is followed through retained history, up to 1,000 instances; where the history of an instance in the chain is already removed, the chain ends there, so a key still held by the instances before it keeps the refusal. The refusal remains, with the general message, when another case holds the key or a running instance does, for example an earlier continuation of the same restarted instance. An accepted continuation is logged at INFO as `BUSINESS-KEY-00005`. All instances of the chain keep the same business key in history.

A refused start cannot be committed by catching the exception in a delegate. A refused key update restores the previous key before throwing. Unexpected check failures or failures in other history consumers make the transaction fail even if a delegate catches the exception; this prevents committing an unchecked runtime key without matching history. The rule also detects conflicting starts in one command before history is flushed.

Warnings use the logger `org.eximeebpms.bpm.engine.plugin.businesskey` and stable `BUSINESS-KEY` codes. They include the business key, process definition and instance identifiers. Treat these logs as potentially sensitive and apply the installation's access and retention policy.

## Switching from Platform Eximee's plugin

Remove the platform plugin registration and jar, then register the engine plugin above with the same mode. Do not register both. The old advisory locks and the new stripe locks do not coordinate. Pause starts and key changes, drain in-flight transactions, replace and configure every writer node, then resume. Do not use a mixed-plugin rolling transition. Every writer to the shared database must enforce the same rule for global uniqueness to hold. The response marker `businessKeyAlreadyExists` remains compatible; refusal status becomes 409. Comparison becomes case-sensitive on SQL Server, and distinguishes trailing spaces on SQL Server, MySQL/MariaDB and DB2. Apply the schema changes before switching when schema updates are disabled. Keep the database-history requirements and retention behavior in mind during rollout.
