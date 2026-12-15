---

title: 'Batch'
weight: 270

menu:
  main:
    identifier: "user-guide-process-engine-batch"
    parent: "user-guide-process-engine"

---

Batch is a concept to offload workload from the current execution to be
processed in the background. This allows to run a process engine command
asynchronously on a large set of instances without blocking. It also decouples
the separate command invocations from each other.

For example the [process instance migration][migration] command can be
[executed using a batch][batch-migration]. This allows to migrate
process instances asynchronously. In a synchronous process instance migration,
all migrations are executed in a single transaction.  First of all, this
requires all of them to succeed to commit the transaction. For a
large set of process instances, the transaction can also become too large to even be
committed to the database. With batch migration both of these traits change.
A batch executes the migration in smaller chunks, each using a single
transaction.

Benefits:

- asynchronous (non-blocking) execution
- execution can utilize multiple threads and job executors
- decoupling of execution, i.e., every batch execution job uses its own
  transaction

Disadvantages:

- manual polling for completion of the batch
- contention with other jobs executed by the process engine
- a batch can fail partially while a subset was already executed, e.g., some
  process instances were migrated where others failed

Technically, a batch represents a set of jobs which execute a command in the context of the
process engine.

The batch utilizes the [job executor][] of the process engine to execute the
batch jobs. A single batch consists of three job types:

- Seed job: creates all batch execution jobs required to complete the batch
- Execution jobs: the actual execution of the batch command, e.g., the process
  instance migration
- Monitor job: after the seed job finished, it monitors the progress of the
  batch execution and completion

# API

The following gives an overview of the Java API for batches.

## Creating a Batch

A batch is created by executing a process engine command asynchronously.
You can find a list of currently supported batch types in the [Batch operations]({{< ref "/user-guide/process-engine/batch-operations.md">}}).
The Java API can be used to create Batch command. Refer to specific commands for exact usage examples.

## Query a Batch

You can query a running batch by the id and the type, for example to query
for all running process instance migration batches.

```java
List<Batch> migrationBatches = processEngine.getManagementService()
  .createBatchQuery()
  .type(Batch.TYPE_PROCESS_INSTANCE_MIGRATION)
  .list();
```

## Batch Statistics

You can query for statistics of batches by using the management service.
The batch statistics will contain information about the remaining,
completed and failed batch execution jobs.

```java
List<BatchStatistics> migrationBatches = processEngine.getManagementService()
  .createBatchStatisticsQuery()
  .type(Batch.TYPE_PROCESS_INSTANCE_MIGRATION)
  .list();
```

## History of a Batch

For the [history level][] `FULL` a historic batch entry is created. You
can query it using the history service.

```java
HistoricBatch historicBatch = processEngine.getHistoryService()
  .createHistoricBatchQuery()
  .batchId(batch.getId())
  .singleResult();
```

The history also contains job log entries for the seed, monitor and execution
jobs. You can query the corresponding job log entries by the specific job
definition id.

```java
HistoricBatch historicBatch = ...

List<HistoricJobLog> batchExecutionJobLogs = processEngine.getHistoryService()
  .createHistoricJobLogQuery()
  .jobDefinitionId(historicBatch.getBatchJobDefinitionId())
  .orderByTimestamp()
  .list();
```

You can make a configuration for [history cleanup][] of the finished historic batch operations.

## Batch Item Authorization

A batch authorizes every item it changes with the permissions of the user who created it. When the batch is created, the engine records the user's id, groups and tenants with the batch and its jobs; each batch job checks every item under that identity before it runs, with the same permissions as the synchronous operation (see [Batch Operations]({{< ref "/user-guide/process-engine/batch-operations.md" >}}) and [Authorization Service]({{< ref "/user-guide/process-engine/authorization-service.md#additional-batch-permissions" >}})). Operations that delete or re-time history check **Delete History** on the process definition, decision definition or batch; a `hierarchical` batch checks every process definition in the hierarchy of the root instance and skips the item if one is refused. A modification batch checks **Update** on the process instance, and also **Delete** when its cancellations may leave the instance without any activity, as the synchronous modification then deletes it. When the outcome depends on what runs during the modification (an activity started before a cancellation that does not simply wait, a conditional event, a cancelled call activity whose listeners and output mappings are not both skipped, or other listeners and input/output mappings that are not skipped), **Delete** is required.

An item the creator may not change is **skipped**: the job and the batch complete and the other items are processed. The creator's permissions are read when the job runs; their group and tenant memberships are the ones at creation, and the user is not looked up again, so a user who is known only from an external identity provider works. To stop a batch whose creator should no longer act, [delete the batch](#delete-a-batch). A batch created by model code, such as a Java delegate while `authorizationEnabledForCustomCode` is `false` (the default), is checked as the same operation there would be: for the creator's tenants, not their permissions. A batch created without any authentication, with both the authorization and the tenant check switched off, or before the upgrade, is not checked item by item.

Every skipped item is recorded, at every history level, in the table `ACT_HI_BATCH_SKIPPED_ITEM` with the batch, the item, its type, the reason and the tenant. The reason is `NOT_AUTHORIZED`, `NOT_AUTHORIZED_TENANT` or `CREATOR_AUTHENTICATION_MISSING` (the batch records a creator but one of its jobs does not). Each job that skips items also logs warning `ENGINE-13056` with their count, and the database metric `batch-items-skipped` counts them ([Metrics]({{< ref "/user-guide/process-engine/metrics.md" >}}), [Application Monitoring]({{< ref "/user-guide/process-engine/application-monitoring.md#batch-item-authorization" >}})). The REST call that created the batch answers as before, so a client has to read the register to see what was left out.

```java
List<HistoricBatchSkippedItem> skipped = processEngine.getHistoryService()
  .createHistoricBatchSkippedItemQuery()
  .batchId(batch.getId())
  .list();
```

An engine that does not use the history tables (`dbHistoryUsed` set to `false`) has no register: it writes nothing there, and the skipped items are visible only in the warning and the metric. The register is read with the REST API: `GET /history/batch/skipped-item` and `GET /history/batch/skipped-item/count` (enterprise edition). It follows the history time to live of the batch and its removal time, is deleted by [history cleanup][] and together with the historic batch, and when a batch is deleted with `cascade`.

The check is on by default. Set the process engine property `batchItemAuthorizationEnabled` to `false` (Spring Boot: `eximeebpms.bpm.authorization.batch-item-authorization-enabled`) to authorize the items by the batch permission alone, as before; the value is read when a batch job runs.

## Suspend a Batch

To pause the execution of a batch and all corresponding jobs, a batch
can be suspended using the management service.

```java
processEngine.getManagementService()
  .suspendBatchById("myBatch");
```

A suspended batch can then be activated again, also using the management
service.

```java
processEngine.getManagementService()
  .activateBatchById("myBatch");
```

## Delete a Batch

A running batch can be deleted using the management service.

```java
// Delete a batch preserving the history of the batch
processEngine.getManagementService()
  .deleteBatch("myBatch", false);

// Delete a batch include history of the batch
processEngine.getManagementService()
  .deleteBatch("myBatch", true);
```

A historic batch can be deleted using the history service.

```java
processEngine.getHistoryService()
  .deleteHistoricBatch("myBatch");
```

{{< note title="" class="info" >}}
For a running batch which still executes jobs it is recommended
to suspend the batch before deleting it.
See the [Suspend a Batch](#suspend-a-batch) section for details.
{{< /note >}}

## Priority of a Batch

As all batch jobs are executed using the job executor, it is possible to use the
[job prioritization][] feature to adjust the priority of batch jobs. The
default batch job priority is set by the process engine configuration
`batchJobPriority`.

It is possible to adjust the priority of a specific batch [job
definition][job-definition-priority] or even a single batch [job][job-priority]
using the management service.

```java
Batch batch = ...;

String batchJobDefinitionId = batch.getBatchJobDefinitionId();

processEngine.getManagementService()
  .setOverridingJobPriorityForJobDefinition(batchJobDefinitionId, 100, true);
```

## Operation log

Please note that a user operation log is written for Batch creation itself only, execution
of the seed job as well as individual jobs that perform operations are performed by Job Executor
and therefore are not considered to be user operations.

# Job Definitions

## Seed Job

A batch initially creates a seed job. This seed will be repeatedly executed to
create all batch execution jobs. For example if a user starts a [process
instance migration batch][batch-migration] for 1000 process instances. With the
default process engine configuration the seed job will create 10 batch
execution jobs on every invocation. Every execution job will migrate 1 process
instance. In sum the seed job will be invoked 100 times, until it has created the
1000 execution jobs required to complete the batch.

The Java API can be used to get the job definition for the seed job of a batch:

```java
Batch batch = ...;

JobDefinition seedJobDefinition = processEngine.getManagementService()
  .createJobDefinitionQuery()
  .jobDefinitionId(batch.getSeedJobDefinitionId())
  .singleResult();
```

To pause the creation of further batch execution jobs, the seed job definition
can be suspended with the management service:

```java
processEngine.getManagementService()
  .suspendJobByJobDefinitionId(seedJobDefinition.getId());
```

## Execution Jobs

The execution of a batch is split into several execution jobs. The specific
number of jobs depends on the total jobs of the batch and the process engine
configuration (see [seed job][]). Every execution job executes the actual batch
command for a given number of invocations, e.g., migrate a number of process
instances. The execution jobs will be executed by the [job executor][].  They
behave like other jobs which means they can fail and the job executor will
[retry][] failed batch execution jobs. Also, there will be [incidents][]
for failed batch execution jobs with no retries left.

The Java API can be used to get the job definition for the execution jobs of a
batch, e.g., for a [process instance migration batch][batch-migration]:

```java
Batch batch = ...;

JobDefinition executionJobDefinition = processEngine.getManagementService()
  .createJobDefinitionQuery()
  .jobDefinitionId(batch.getBatchJobDefinitionId())
  .singleResult();
```

To pause the execution of further batch execution jobs, the batch job definition
can be suspended with the management service:

```java
processEngine.getManagementService()
  .suspendJobByJobDefinitionId(executionJobDefinition.getId());
```

## Monitor Job

After all batch execution jobs were created by the [seed job][] a monitor job
is created for the batch. This job regularly polls if the batch has been completed,
i.e., all batch execution jobs were completed. The polling interval
can be configured by the `batchPollTime` (default: 30 seconds) property of the [process engine configuration][].

The Java API can be used to get the job definition for the monitor job of a
batch:

```java
Batch batch = ...;

JobDefinition monitorJobDefinition = processEngine.getManagementService()
  .createJobDefinitionQuery()
  .jobDefinitionId(batch.getMonitorJobDefinitionId())
  .singleResult();
```

To prevent the completion of the batch, i.e., deletion of the runtime data, the
monitor job definition can be suspended with the management service:

```java
processEngine.getManagementService()
  .suspendJobByJobDefinitionId(monitorJobDefinition.getId());
```

## Configuration 

You can configure the number of jobs created by every seed job invocation 
`batchJobsPerSeed` (default: 100) and the number of invocations per batch 
execution job `invocationsPerBatchJob` (default: 1) in the 
[process engine configuration][].

The number of invocations per batch execution job can be changed for each batch 
operation type individually with the help of the process engine configuration property 
[`invocationsPerBatchJobByBatchType`][invoc-per-batch-job-batch-type]. In case you haven't 
specified the invocations per batch job by type, the configuration falls back to the global 
configuration specified via `invocationsPerBatchJob`.

You can configure the property in three ways:

1.  Programmatically with the help of a [Process Engine Plugin][]
2.  In Spring-based environments via [Spring XML Configuration][spring-xml-config] 
    ```xml
    <bean id="processEngineConfiguration" 
          class="org.eximeebpms.bpm.engine.impl.cfg.StandaloneInMemProcessEngineConfiguration">
    
      <!-- ... -->
    
      <property name="invocationsPerBatchJobByBatchType">
        <map>
          <entry key="process-set-removal-time" value="10" />
          <entry key="historic-instance-deletion" value="3" />
        
          <!-- in case of custom batch operations -->
          <entry key="my-custom-operation" value="7" />
        </map>
      </property>
    </bean>
    ```
3.  In Spring Boot environment via the [`application.yaml`][spring-boot-config] file
    ```yaml
    eximeebpms.bpm.generic-properties.properties:
      invocations-per-batch-job-by-batch-type:
        process-set-removal-time:     10
        historic-instance-deletion:   3
        my-custom-operation:          7  # in case of custom batch operations
    ```

[migration]: {{< ref "/user-guide/process-engine/process-instance-migration.md" >}}
[batch-migration]: {{< ref "/user-guide/process-engine/process-instance-migration.md#asynchronous-batch-migration-execution" >}}
[job executor]: {{< ref "/user-guide/process-engine/the-job-executor.md" >}}
[process engine configuration]: {{< ref "/user-guide/process-engine/process-engine-bootstrapping.md" >}}
[seed job]: #seed-job
[retry]: {{< ref "/user-guide/process-engine/the-job-executor.md#failed-jobs" >}}
[incidents]: {{< ref "/user-guide/process-engine/incidents.md" >}}
[history level]: {{< ref "/user-guide/process-engine/history/history-configuration.md#choose-a-history-level" >}}
[history cleanup]: {{< ref "/user-guide/process-engine/history/history-cleanup.md#history-time-to-live-for-batch-operations" >}}
[job prioritization]: {{< ref "/user-guide/process-engine/the-job-executor.md#job-prioritization" >}}
[job-definition-priority]: {{< ref "/user-guide/process-engine/the-job-executor.md#override-priority-by-job-definition" >}}
[job-priority]: {{< ref "/user-guide/process-engine/the-job-executor.md#set-job-priorities-via-managementservice-api" >}}
[invoc-per-batch-job-batch-type]: {{< ref "/reference/deployment-descriptors/tags/process-engine.md#invocations-per-batch-job-by-batch-type" >}}
[Process Engine Plugin]: {{< ref "/user-guide/process-engine/process-engine-plugins.md" >}}
[spring-xml-config]: {{< ref "/user-guide/spring-framework-integration/configuration.md" >}}
[spring-boot-config]: {{< ref "/user-guide/spring-boot-integration/configuration.md#camunda-engine-properties" >}}
