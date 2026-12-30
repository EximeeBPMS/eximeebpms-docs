---

title: 'Business Events'
description: "Publish domain-level events, such as a completed task, a changed variable or an ended process instance, to external systems through a transactional outbox."
weight: 207

menu:
  main:
    identifier: "user-guide-process-engine-business-events"
    parent: "user-guide-process-engine"

---

{{< note title="Community Edition since 1.4.0" class="info" >}}
Business Events were introduced in [EximeeBPMS 1.2.16-ee]({{< ref "/release-notes/release-notes-1.2-ee.md" >}}#12-16-ee) (Enterprise Edition), with the set of covered entities substantially expanded — and the default event type prefix changed — in [1.3.1-ee]({{< ref "/release-notes/release-notes-1.3-ee.md" >}}#131-ee). Starting with [EximeeBPMS 1.4.0]({{< ref "/release-notes/release-notes-1.4.0.md" >}}#business-events), the same native business events with transactional outbox mechanism, covering the full set of entities documented below, ships in the **Community Edition** as well — see the notes on the [`prefix` configuration property](#configuration) below if you're upgrading a pre-1.3.1-ee Enterprise Edition environment.
{{< /note >}}

Business Events let the process engine publish a stream of domain-level occurrences — a task was completed, a variable changed, a process instance ended — to systems outside the engine, without coupling the engine's own transaction to the availability of those systems.

For the exact fields carried by each event type's payload, see [Business Event Field Reference]({{< ref "/user-guide/process-engine/business-events-fields.md" >}}).

# How It Works

Business Events use the **transactional outbox pattern**:

1. When an event-worthy change happens (e.g., a task is completed), the engine writes a row describing it to the `ACT_RU_BUS_EVT_OBX` table, **in the same database transaction** as the change itself.
2. A background dispatcher periodically reads batches of undelivered rows from the outbox and hands them to the configured **publisher**.
3. Once a publisher confirms delivery, the corresponding outbox rows are marked delivered; a separate cleanup job removes delivered rows past their retention period.

Because the outbox write is part of the same transaction as the business change, an event is never recorded for a change that didn't commit, and a committed change never silently fails to produce its event — delivery to the publisher is a separate, retried concern. This gives **at-least-once delivery** to downstream systems: consumers should treat delivery as idempotent. The `metadata.uuid` field described below identifies one delivery attempt, so it deduplicates the same attempt delivered twice; when the engine sends an event again after a failure, the new attempt carries a new `metadata.uuid`.

## When Publishing Fails

Rows are handed to the publisher in the order they were written. If publishing a row fails, the dispatcher stops the cycle there. The row stays undelivered and is retried first on the next cycle. The rows behind it are not marked delivered ahead of it. With the default of one event per publisher call, the dispatcher does not hand them to the publisher in a cycle that ended on a failure. With [several events per publisher call](#several-events-per-publisher-call), the dispatcher marks only the leading successful rows as delivered and retries the remaining rows in outbox order; a receiver may see later rows first and may receive duplicates, including on subsequent retries. A failure is either an exception thrown by the publisher or a failed `BusinessEventPublishResult` it returns. During an outage of the receiving system, the outbox therefore grows until the system is back, and then drains in order. Each cycle that stops on a row logs `ENGINE-00019`, with the row id and how long it has been waiting.

A row the receiving system can never accept therefore holds back every business event behind it, across all processes, until it goes through: later rows are not marked delivered. With several events per publisher call, a publisher may already have delivered later rows from the same call. This is deliberate. Skipping it automatically would leave consumers with a gap they cannot see, such as a process-instance `end` for an instance whose `start` never arrived. Alert on `ENGINE-00019`, or on the `eximeebpms.business.events.outbox.pending.age.oldest.seconds` gauge of the monitoring extension. Fix the cause, and the outbox drains in order. Skipping a single row is an operator decision, taken knowing that its consumers will miss that event:

```sql
UPDATE ACT_RU_BUS_EVT_OBX SET PROCESSED_ = true, PROCESSED_DATE_ = CURRENT_TIMESTAMP WHERE ID_ = <row id from ENGINE-00019>;
```

`PROCESSED_` is a boolean on PostgreSQL and H2. On Oracle, SQL Server, MySQL/MariaDB and DB2 it is numeric, so use `1` instead of `true` there.

## Large Variable Values

A receiving system usually limits the size of a record; Kafka's default is 1 MiB. So that one large variable does not hold back the events behind it, the engine limits the size of variable events with `max-variable-event-size` (see [Configuration](#configuration)), by default 900,000 bytes. The limit applies to the whole event as JSON in UTF-8, not to the variable alone.

An event above the limit is still published in its usual place, but without the variable's value. It carries `valueOmitted: true` and `valueSize`, the size of the value in bytes, and keeps all its other fields. The value is never cut short, and the variable itself is not affected. A consumer can read it through the Java or REST API while the variable exists, but gets the current value, which can be newer than the event. For each such event the engine logs `ENGINE-00030` (WARN) with the variable, the process instance, the size of the value and the limit.

The engine writes the event even if its remaining fields alone exceed the limit. With a very low limit, a receiving system can therefore still reject an event and hold up the outbox.

The content of a `File` variable is never published, whatever its size. Its event carries the file name in `textValue`, the MIME type and encoding in `textValue2`, and the same two marker fields. A file without content has no marker fields. Binary content is also left out, with the marker fields, when the engine no longer has the serializer that stored it, because the content could be a file.

Give a custom variable serializer a name of its own. If it reuses the name of a built-in serializer, such as `bytes`, `file` or `eximeebpms://string`, the engine cannot always tell a file from other content: an event can then contain the content of a file, or lack a value that is not a file.

Set the limit below what the receiving system accepts, and leave room for the key, the headers and anything the publisher adds. With `-1` there is no limit, and an event the receiving system never accepts holds the outbox again.

The limit covers variable events only. Other events can also carry large values, such as decision inputs and outputs, form properties and error details.

{{< note title="Enterprise Edition only" class="warning" >}}
`max-variable-event-size`, the marker fields and Base64 in `byteValue` are available from Enterprise Edition 1.4.6-ee.

When you upgrade from an earlier release:

* A consumer that reads `byteValue` as an array of numbers must now read a Base64 string. Events recorded before the upgrade keep the array of numbers, so a consumer can receive both forms until the outbox is drained and no engine of an earlier version writes to the same database.
* Binary values in decision inputs and outputs are Base64 strings too.
* A consumer that needs the content of a file must read it through the Java or REST API, which returns the current file while the variable exists.
* A consumer should check `valueOmitted`. Otherwise it reads an omitted value as an empty one.
* Events recorded before the upgrade keep their size. If one of them blocks the outbox, raise the limit of the receiving system, or skip the row as described in [When Publishing Fails](#when-publishing-fails).
{{< /note >}}

## Backoff After Repeated Failures

While the same row keeps failing, the dispatcher waits longer before each retry. After each cycle that fails, or whose transaction rolls back, without delivering a row, the delay the next cycle is scheduled with doubles, starting from `dispatch-interval-ms` and stopping at `dispatch-max-backoff-ms` (see [Configuration](#configuration)). With the defaults the scheduled delays are 10, 20, 40, 80 and 160 seconds, then 300 seconds after each further failed cycle: nominally about 290 attempts a day instead of about 17,000 with the fixed scheduled delay of `dispatch-interval-ms` before 1.4.5-ee. The first cycle that delivers a row, or finds nothing to deliver, returns to `dispatch-interval-ms`. A cycle that delivers nothing because the outbox is locked by another engine's dispatcher schedules the next cycle with the base `dispatch-interval-ms` and preserves the current failure streak.

The dispatcher cannot tell a row that will never be accepted from an outage of the receiving system, so it also backs off during an outage. With the backoff on, the scheduled delay before the next attempt is at most `dispatch-max-backoff-ms`, so once the receiving system is back the next attempt can still be that far away, and the cycle itself and the scheduler add their own time. Lower the value where that matters more than the retry load; a value at or below `dispatch-interval-ms` turns the backoff off, and the scheduled delay is then always `dispatch-interval-ms`.

The failure that stops a cycle still logs `ENGINE-00019` (when a call with several events fails as a whole, once, for the first row of the call), and an unexpected failure of a cycle logs `ENGINE-00017`. While backing off, the dispatcher also logs `ENGINE-00025` (WARN) with the number of failed cycles in a row and the scheduled delay before the next attempt, and `ENGINE-00026` (INFO) when a cycle ends the streak: the row went through, or the outbox was found empty, for example after an operator skipped the row. Stopping the engine does not wait for a pending delay.

The `eximeebpms.business.events.dispatch.last.activity.age.seconds` gauge of the monitoring extension grows while the dispatcher waits. Base alert thresholds on it on the larger of `dispatch-interval-ms` and `dispatch-max-backoff-ms`, plus room for a batch's duration and scheduling latency. Rolled-back batches do not refresh it, so while cycle after cycle rolls back it keeps growing across all of them.

{{< note title="Enterprise Edition only" class="warning" >}}
The backoff and `dispatch-max-backoff-ms` are available from Enterprise Edition 1.4.5-ee. Earlier releases use a fixed scheduled delay of `dispatch-interval-ms` after each cycle.
{{< /note >}}

## Several Events per Publisher Call

By default the dispatcher hands one row at a time to the publisher. With `events-per-publish` above `1` (see [Configuration](#configuration)) it hands up to that many rows of a batch to the publisher in one call (`BusinessEventPublisher.publishAll`), so a publisher that supports it sends them in one request. Only the leading rows the publisher reports as published are marked delivered. At the first row that is not, the cycle stops as described above. The dispatcher retries the remaining rows in outbox order in the next cycle, even those the publisher did deliver. A receiver may see later rows first and may receive duplicates, including on subsequent retries. Each attempt carries a new `metadata.uuid`, so a consumer that deduplicates by it applies the resend. A consumer that ignores events older than what it has already applied (for example by timestamp) may still reject the resent older events; check such consumers before raising the value.

The `kafka` publisher sends the rows of one call together. A publisher that does not implement `publishAll` publishes them one by one, stopping at the first failure, exactly as with the default value.

{{< note title="Enterprise Edition only" class="warning" >}}
`events-per-publish` is available from Enterprise Edition 1.4.5-ee.
{{< /note >}}

### Enabling It with the Eximee Events Service

With the `rest` publisher of the Eximee platform (`events-eximeebpms-plugin`), keep `events-per-publish` at `1` until all of the following hold on the environment:

1. The engine is 1.4.5-ee or later.
2. The plugin version sends `POST /api/v2/events/batch`. An older plugin keeps working with a higher value but still sends one event per request.
3. The events service is a 4.x release that can stop a batch request at the first event that fails before or while it is handed to Kafka (the plugin asks for this in every request), caps its producer's `batch.size` at `max.request.size`, and logs at startup the effective `max.request.size`, `batch.size`, `compression.type` and whether it checks event sizes before sending. The batch endpoint itself first appeared in 4.1263.0, which does none of this. The 3.x line has no batch endpoint: a batching plugin gets `404` there, and the outbox stops on its first row (`ENGINE-00019`).
4. The plugin's maximum events per request is not above the service's `eximee.events.batch.max-size` (default 500). A larger request is rejected with `400` and holds the outbox.
5. The service's `max.request.size` is set explicitly (`spring.kafka.properties.max.request.size`) at or below the effective `max.message.bytes` of its topic (`event.topic.all.name`, default `all`). A topic without its own `max.message.bytes` inherits the broker's `message.max.bytes`; `kafka-configs.sh --bootstrap-server <broker> --entity-type topics --entity-name <topic> --describe --all` shows the effective value (add `--command-config <file>` where the cluster needs authentication). For a managed service such as Azure Event Hubs, take the limit from the provider's documentation, which can also prescribe its own maximum for `max.request.size`. Before lowering the value, check your largest events against it: the producer compares an upper estimate of the serialized key, value and headers plus the batch overhead, measured before compression, so the size of the JSON or of the payload is not enough; replay the largest events on a test environment with the target configuration. An event above the limit holds the outbox. On every events service instance, the startup log must show `max.request.size` and `batch.size` at or below the topic's limit and the size check before sending switched on. With compression switched on, the log also says that the limit bounds only the producer: the broker can still refuse a compressed batch.
6. To lower the topic's `max.message.bytes` later: apply `events-per-publish: 1` to every engine that dispatches business events, restart those engines, and check that `ENGINE-00014` reports `eventsPerPublish=1` on each. Check your largest events against the new limit as in condition 5. Set the new `max.request.size` on every events service instance, restart them, and confirm the startup log on each. Then lower the topic's limit and check its effective value again. Only then raise `events-per-publish` again.
7. If a consumer ignores events older than what it has already applied (for example by comparing event timestamps), check it first. Take two variable changes of one process, an older and a newer one, and make the older one fail after it was handed to Kafka, so that the newer one is published first. A failure before the hand-over does not test this, because it stops the newer change too. Before the resend, confirm that the consumer shows the newer change and has not applied the older one; if it already shows the older one, Kafka wrote it despite the reported failure, so repeat the check. After the resend, confirm that both values are correct. If they are not, keep the value at `1` for that environment.

{{< note title="Enterprise Edition only" class="warning" >}}
Retrying a failed `BusinessEventPublishResult` is **Enterprise Edition** behavior. Community Edition 1.4.0 retries only a publisher that *throws*. A failure the publisher *returns* is marked delivered, and that event is not retried. This includes a Kafka broker outage, which the shipped `kafka` publisher reports this way.
{{< /note >}}

# Event Order

The dispatcher reads the outbox in the order rows were written, so a publisher receives the business events of a change in the order the engine recorded them. From 1.4.1-ee onward (Enterprise Edition), that order matches the order in which the engine records the same occurrences in [history]({{< ref "/user-guide/process-engine/history/_index.md" >}}). In particular:

* `process-instance:start` is always the first event of a process instance. It comes before the `variable-instance:create` events for the variables passed at start, the `form-property:form-property-update` events of a submitted start form, the `job:create` events of process-level timers, and anything a process-level `start` execution listener does. This also holds when the start event is `asyncBefore`: the start event is written in the transaction that starts the instance, not when the asynchronous continuation runs.
* `task-instance:complete` and `task-instance:delete` come after anything the task's own `complete`/`delete` task listeners do (for example, setting variables). They also come after the `identity-link` and `variable-instance:delete` events for the task's own identity links and local variables.
* Changing a task's assignee or owner publishes `identity-link-add:add-identity-link` / `identity-link-delete:delete-identity-link` with `type` `assignee`/`owner`, just as candidate users and groups do.
* Standalone tasks (created with `TaskService#newTask`, not part of a process) publish the same `task-instance:*` lifecycle as user tasks, with `metadata.noProcessContext` set to `true`.

{{< note title="Before 1.4.1-ee" class="warning" >}}
Up to and including 1.4.0 and 1.3.3-ee, `process-instance:start` was written after the start variables, start-form properties and process-level timers. With an `asyncBefore` start event, it was only written once the asynchronous continuation ran. `task-instance:complete`/`task-instance:delete` were written before the task's `complete`/`delete` listeners ran. `process-instance-update:update` was listed below but never actually published. Assignee/owner changes published no identity-link events (only candidate links did), and standalone tasks published no `task-instance:*` events. A consumer that creates its own record on `process-instance:start` and discards events for instances it doesn't know yet lost the start variables on those releases.
{{< /note >}}

A few events deliberately differ from history:

* `job:fail` is published **once**, when a job has exhausted its retries, and again each time a job that already has none fails (for example when executed manually). History records every failed attempt. It is written in the transaction that records the failure, right before the `incident:create` of the failed-job incident, and its `jobRetries` is `0` (since 1.4.4-ee, **Enterprise Edition only**).
* `task-instance:update` is published for every task update as it happens. History records one combined update at the end of the command.
* Ending a task publishes `identity-link-delete:delete-identity-link` for each of its identity links. History keeps them.

{{< note title="Up to and including 1.4.0 and 1.4.3-ee" class="warning" >}}
`job:fail` was written in a separate transaction, which needed a second database connection while the failure was being recorded. With the connection pool exhausted, recording the failure was rolled back: the job kept its retries and could be retried again and again without ever reaching an incident. The event's `jobRetries` showed the retries before the last attempt, and the event was kept even when recording the failure was rolled back.
{{< /note >}}

This order holds within one engine transaction and between transactions that follow one another, such as a process start and a later task completion. Events of different transactions that run concurrently are not ordered relative to each other.

# Event Envelope

What a publisher (e.g. the `kafka` publisher, or a custom `BusinessEventPublisher`) actually receives is an `Event` envelope wrapping the business event, not the business event object directly:

```json
{
  "metadata": {
    "timestamp": "2026-07-29T10:15:23.456+00:00",
    "uuid": "1c1a9e2e-2a34-4b7d-9f0a-6e3d3a2b9c11",
    "type": "bpms:task-instance:complete",
    "version": "1.0",
    "origin": "bpms",
    "correlationId": null,
    "processInstanceId": "3f2c...",
    "processDefinitionKey": "invoice-approval",
    "noProcessContext": false
  },
  "payload": "{\"id\":\"...\",\"processInstanceId\":\"3f2c...\", ... }"
}
```

<table class="table desc-table">
  <tr><th>Field</th><th>Type</th><th>Description</th></tr>
  <tr><td><code>metadata.timestamp</code></td><td>Instant</td><td>When the outbox row was written (i.e. when the underlying business change committed), not when it was dispatched.</td></tr>
  <tr><td><code>metadata.uuid</code></td><td>String</td><td>A fresh random UUID generated at dispatch time. Not the same as the business event's own <code>id</code> field — use this for de-duplicating retried deliveries of the <em>same dispatch attempt</em>.</td></tr>
  <tr><td><code>metadata.type</code></td><td>String</td><td>The fully-qualified business event type, in the form <code>&lt;prefix&gt;:&lt;entity&gt;:&lt;event&gt;</code> — see <a href="#business-event-types">Business Event Types</a> below. Mirrors the <code>businessEventType</code> field inside <code>payload</code>.</td></tr>
  <tr><td><code>metadata.version</code></td><td>String</td><td>Envelope schema version. Currently always <code>"1.0"</code>.</td></tr>
  <tr><td><code>metadata.origin</code></td><td>String</td><td>Always the literal <code>"bpms"</code>. Unlike <code>metadata.type</code>, this is <strong>not</strong> affected by the configured <a href="#configuration"><code>prefix</code></a> — don't use it to distinguish between engines that are configured with different prefixes.</td></tr>
  <tr><td><code>metadata.correlationId</code></td><td>String</td><td>Reserved for future use. Currently always <code>null</code>.</td></tr>
  <tr><td><code>metadata.processInstanceId</code></td><td>String</td><td>Root process instance id if the event has a process context; otherwise the literal <code>"no-process-context"</code> (see <code>noProcessContext</code>).</td></tr>
  <tr><td><code>metadata.processDefinitionKey</code></td><td>String</td><td>Process definition key if the event has a process context; otherwise <code>"no-process-context"</code>.</td></tr>
  <tr><td><code>metadata.noProcessContext</code></td><td>boolean</td><td><code>true</code> when the underlying change has no associated process instance (e.g. a job or user operation log entry that isn't tied to a running instance).</td></tr>
  <tr><td><code>payload</code></td><td>String</td><td>The business event itself, serialized to a <strong>JSON string</strong> (not a nested JSON object) using Gson. Its own field names match the Java entity's field names exactly — one-to-one, no getter/property renaming. Deserialize this string separately to access the fields documented in <a href="{{< ref "/user-guide/process-engine/business-events-fields.md" >}}">Business Event Field Reference</a>.</td></tr>
</table>

# Business Event Types

Each business event carries its fully-qualified type in the `businessEventType` field of its payload (and in `metadata.type` of the envelope), in the form `<prefix>:<entity>:<event>`. The default prefix is **`bpms`** and is [configurable](#configuration); examples below use the default.

For the exact payload fields behind each row, follow the links to the [Business Event Field Reference]({{< ref "/user-guide/process-engine/business-events-fields.md" >}}).

## Process & Task Lifecycle

| Fired when | Event type |
|---|---|
| [Process instance]({{< ref "/user-guide/process-engine/business-events-fields.md#process-instance" >}}) started | `bpms:process-instance:start` |
| [Process instance]({{< ref "/user-guide/process-engine/business-events-fields.md#process-instance" >}}) updated | `bpms:process-instance-update:update` |
| [Process instance]({{< ref "/user-guide/process-engine/business-events-fields.md#process-instance" >}}) ended | `bpms:process-instance:end` |
| [Process instance]({{< ref "/user-guide/process-engine/business-events-fields.md#process-instance" >}}) migrated to another process definition version | `bpms:process-instance:migrate` |
| [Activity instance]({{< ref "/user-guide/process-engine/business-events-fields.md#activity-instance" >}}) started | `bpms:activity-instance:start` |
| [Activity instance]({{< ref "/user-guide/process-engine/business-events-fields.md#activity-instance" >}}) updated | `bpms:activity-instance:update` |
| [Activity instance]({{< ref "/user-guide/process-engine/business-events-fields.md#activity-instance" >}}) migrated | `bpms:activity-instance:migrate` |
| [Activity instance]({{< ref "/user-guide/process-engine/business-events-fields.md#activity-instance" >}}) ended | `bpms:activity-instance:end` |
| [Task instance]({{< ref "/user-guide/process-engine/business-events-fields.md#task-instance" >}}) created | `bpms:task-instance:create` |
| [Task instance]({{< ref "/user-guide/process-engine/business-events-fields.md#task-instance" >}}) updated | `bpms:task-instance:update` |
| [Task instance]({{< ref "/user-guide/process-engine/business-events-fields.md#task-instance" >}}) migrated | `bpms:task-instance:migrate` |
| [Task instance]({{< ref "/user-guide/process-engine/business-events-fields.md#task-instance" >}}) completed | `bpms:task-instance:complete` |
| [Task instance]({{< ref "/user-guide/process-engine/business-events-fields.md#task-instance" >}}) deleted | `bpms:task-instance:delete` |

## Variables & Identity Links

| Fired when | Event type |
|---|---|
| [Variable]({{< ref "/user-guide/process-engine/business-events-fields.md#variable-instance" >}}) created | `bpms:variable-instance:create` |
| [Variable]({{< ref "/user-guide/process-engine/business-events-fields.md#variable-instance" >}}) updated | `bpms:variable-instance:update` |
| [Variable]({{< ref "/user-guide/process-engine/business-events-fields.md#variable-instance" >}}) migrated | `bpms:variable-instance:migrate` |
| [Variable]({{< ref "/user-guide/process-engine/business-events-fields.md#variable-instance" >}}) deleted | `bpms:variable-instance:delete` |
| [Identity link]({{< ref "/user-guide/process-engine/business-events-fields.md#identity-link" >}}) added (candidate/assignee/owner) | `bpms:identity-link-add:add-identity-link` |
| [Identity link]({{< ref "/user-guide/process-engine/business-events-fields.md#identity-link" >}}) deleted | `bpms:identity-link-delete:delete-identity-link` |

{{< note title="Upgrading from 1.3.1-ee" class="warning" >}}
In 1.3.1-ee, Variable business events used inconsistent past-tense type names — `variable-instance:created`, `variable-instance:updated`, `variable-instance:deleted` — instead of the imperative-style names every other entity uses. As of [1.3.2-ee]({{< ref "/release-notes/release-notes-1.3-ee.md" >}}#132-ee), these are corrected to `create`/`update`/`delete` as shown above (`migrate` was already correctly named). If you built downstream consumers against the 1.3.1-ee strings, update them — the old strings are no longer published.
{{< /note >}}

## Jobs, Batches & External Tasks

| Fired when | Event type |
|---|---|
| [Job]({{< ref "/user-guide/process-engine/business-events-fields.md#job" >}}) created | `bpms:job:create` |
| [Job]({{< ref "/user-guide/process-engine/business-events-fields.md#job" >}}) execution failed | `bpms:job:fail` |
| [Job]({{< ref "/user-guide/process-engine/business-events-fields.md#job" >}}) executed successfully | `bpms:job:success` |
| [Job]({{< ref "/user-guide/process-engine/business-events-fields.md#job" >}}) deleted | `bpms:job:delete` |
| [Batch]({{< ref "/user-guide/process-engine/business-events-fields.md#batch" >}}) started | `bpms:batch:start` |
| [Batch]({{< ref "/user-guide/process-engine/business-events-fields.md#batch" >}}) execution progress updated | `bpms:batch:update` |
| [Batch]({{< ref "/user-guide/process-engine/business-events-fields.md#batch" >}}) ended | `bpms:batch:end` |
| [External task]({{< ref "/user-guide/process-engine/business-events-fields.md#external-task" >}}) created | `bpms:external-task:create` |
| [External task]({{< ref "/user-guide/process-engine/business-events-fields.md#external-task" >}}) execution failed | `bpms:external-task:fail` |
| [External task]({{< ref "/user-guide/process-engine/business-events-fields.md#external-task" >}}) executed successfully | `bpms:external-task:success` |
| [External task]({{< ref "/user-guide/process-engine/business-events-fields.md#external-task" >}}) deleted | `bpms:external-task:delete` |

## Incidents & Decisions

| Fired when | Event type |
|---|---|
| [Incident]({{< ref "/user-guide/process-engine/business-events-fields.md#incident" >}}) created | `bpms:incident:create` |
| [Incident]({{< ref "/user-guide/process-engine/business-events-fields.md#incident" >}}) migrated | `bpms:incident:migrate` |
| [Incident]({{< ref "/user-guide/process-engine/business-events-fields.md#incident" >}}) resolved | `bpms:incident:resolve` |
| [Incident]({{< ref "/user-guide/process-engine/business-events-fields.md#incident" >}}) updated | `bpms:incident:update` |
| [Incident]({{< ref "/user-guide/process-engine/business-events-fields.md#incident" >}}) deleted | `bpms:incident:delete` |
| [DMN decision]({{< ref "/user-guide/process-engine/business-events-fields.md#dmn-decision-evaluation" >}}) evaluated | `bpms:decision:evaluate` |

## Forms & Audit Trail

| Fired when | Event type |
|---|---|
| [Form property]({{< ref "/user-guide/process-engine/business-events-fields.md#form-property" >}}) submitted/updated via a task or start form | `bpms:form-property:form-property-update` |
| [User operation log]({{< ref "/user-guide/process-engine/business-events-fields.md#user-operation-log" >}}) entry created (one event per changed property) | `bpms:user-operation-log:create` |
| [Script violation]({{< ref "/user-guide/process-engine/business-events-fields.md#script-violation" >}}) detected — [Script Guard]({{< ref "/user-guide/process-engine/script-guard.md" >}}) records a violation (`AUDIT` or `ENFORCE` mode) | `bpms:script-violation:create` |

# Configuration

Business Events are configured under the `eximeebpms.bpm.business-events` prefix and are **disabled by default**:

```yaml
eximeebpms:
  bpm:
    business-events:
      enabled: true
      publisher: kafka
      prefix: bpms
      enabled-event-types: "*"
      disabled-event-types: []
      dispatch-interval-ms: 5000
      dispatch-max-backoff-ms: 300000  # 5 minutes
      dispatcher-batch-size: 100
      events-per-publish: 1
      max-variable-event-size: 900000  # bytes
      outbox-retention-ms: 604800000   # 7 days
      outbox-cleanup-interval-ms: 3600000  # 1 hour
      publisher-properties:
        kafka.bootstrap-servers: "kafka-1:9092,kafka-2:9092"
        kafka.topic: "eximeebpms.business-events"
```

<table class="table desc-table">
  <tr><th>Property</th><th>Default</th><th>Description</th></tr>
  <tr><td><code>enabled</code></td><td><code>false</code></td><td>Master switch for the whole feature. When disabled, no outbox rows are written and the dispatcher does not run.</td></tr>
  <tr><td><code>publisher</code></td><td><code>noop</code></td><td>Symbolic name of the <a href="#built-in-publishers">publisher</a> to dispatch events to.</td></tr>
  <tr><td><code>prefix</code></td><td><code>bpms</code></td><td>Prefix prepended to every business event's fully-qualified type, i.e. the <code>&lt;prefix&gt;</code> in <code>&lt;prefix&gt;:&lt;entity&gt;:&lt;event&gt;</code>. Added in <a href="{{< ref "/release-notes/release-notes-1.3-ee.md" >}}#131-ee">1.3.1-ee</a>. Does not affect the envelope's <code>metadata.origin</code> field, which is always <code>"bpms"</code> — see <a href="#event-envelope">Event Envelope</a>.</td></tr>
  <tr><td><code>enabled-event-types</code></td><td><code>*</code></td><td>Allowlist of published event types — see <a href="#limiting-published-event-types">Limiting Published Event Types</a>. Added in 1.4.1-ee, <strong>Enterprise Edition only</strong>.</td></tr>
  <tr><td><code>disabled-event-types</code></td><td>empty</td><td>Denylist of published event types, applied after <code>enabled-event-types</code> and taking precedence over it. Added in 1.4.1-ee, <strong>Enterprise Edition only</strong>.</td></tr>
  <tr><td><code>dispatch-interval-ms</code></td><td><code>5000</code></td><td>Base scheduled delay after a dispatcher cycle finishes before the next cycle polls the outbox for undelivered events; scheduling latency can add time. When business events are enabled, a value of 0 or below stops the engine start from 1.4.5-ee (<code>ENGINE-00028</code>); earlier releases failed later in the start with an <code>IllegalArgumentException</code>.</td></tr>
  <tr><td><code>dispatch-max-backoff-ms</code></td><td><code>300000</code> (5 minutes)</td><td>Cap on the scheduled wait between dispatcher cycles while a row keeps failing; the wait doubles from <code>dispatch-interval-ms</code> after each failed cycle, and the running batch and scheduling latency can add time. A value at or below <code>dispatch-interval-ms</code> turns the backoff off, and the scheduled delay then stays at <code>dispatch-interval-ms</code>; a negative value stops the engine start (<code>ENGINE-00027</code>). See <a href="#backoff-after-repeated-failures">Backoff After Repeated Failures</a>. Added in 1.4.5-ee, <strong>Enterprise Edition only</strong>.</td></tr>
  <tr><td><code>dispatcher-batch-size</code></td><td><code>100</code></td><td>Maximum number of outbox rows read and handed to the publisher at a time. A dispatch cycle reads batch after batch until the outbox is empty, and each batch commits in its own transaction, so this is also the most an interrupted cycle delivers again. Per-batch transactions since 1.4.2-ee, <strong>Enterprise Edition only</strong>.</td></tr>
  <tr><td><code>events-per-publish</code></td><td><code>1</code></td><td>Maximum number of outbox rows handed to the publisher in one call. <code>1</code> publishes them one by one. A higher value is capped by <code>dispatcher-batch-size</code>; a value below <code>1</code> stops the engine start (<code>ENGINE-00024</code>). See <a href="#several-events-per-publisher-call">Several Events per Publisher Call</a>. Added in 1.4.5-ee, <strong>Enterprise Edition only</strong>.</td></tr>
  <tr><td><code>max-variable-event-size</code></td><td><code>900000</code></td><td>Maximum size of a variable event, in bytes of its JSON in UTF-8. A larger event is published without the variable's value. <code>-1</code> switches the limit off; <code>0</code> or a value below <code>-1</code> stops the engine start (<code>ENGINE-00029</code>). See <a href="#large-variable-values">Large Variable Values</a>. Added in 1.4.6-ee, <strong>Enterprise Edition only</strong>.</td></tr>
  <tr><td><code>outbox-retention-ms</code></td><td><code>604800000</code> (7 days)</td><td>How long delivered outbox rows are kept before cleanup removes them.</td></tr>
  <tr><td><code>outbox-cleanup-interval-ms</code></td><td><code>3600000</code> (1 hour)</td><td>How long the cleanup job waits before its next run once it has removed every expired row. The cleanup deletes at most 1,000 rows per run and, after a full batch, runs again at once. After a long outage that means many consecutive runs; each writes a historic job log entry and, if <code>job</code> events are published, a business event of its own. Deleting in chunks since 1.4.2-ee, <strong>Enterprise Edition only</strong>.</td></tr>
  <tr><td><code>publisher-properties</code></td><td>empty</td><td>Publisher-specific properties (see below), passed through to <code>BusinessEventPublisher.init(Map)</code>.</td></tr>
</table>

{{< note title="Upgrading from a release before 1.3.1-ee" class="warning" >}}
Releases before 1.3.1-ee published events with the hardcoded prefix `camunda7` (e.g. `camunda7:task-instance:complete`). Starting with 1.3.1-ee, the default prefix is `bpms`. If downstream consumers (SIEM rules, stream processors, dashboards) match on the literal type string, either update them to the `bpms:` prefix or set `prefix: camunda7` explicitly to preserve the previous behavior during migration.

The four tuning properties below were renamed in the same release, dropping their `business-event-` segment: `business-event-dispatch-interval-ms` → `dispatch-interval-ms`, `business-event-dispatcher-batch-size` → `dispatcher-batch-size`, `business-event-outbox-retention-ms` → `outbox-retention-ms` and `business-event-outbox-cleanup-interval-ms` → `outbox-cleanup-interval-ms`. The old names bind to nothing and are ignored without any startup warning, so an upgraded engine silently falls back to the defaults. Check your configuration if you tuned any of them.
{{< /note >}}

# Limiting Published Event Types

{{< note title="Enterprise Edition only" class="warning" >}}
Unlike the rest of this page, the `enabled-event-types`/`disabled-event-types` filter described in
this section is an **Enterprise Edition** feature, available from 1.4.1-ee onward. Community Edition
1.4.0 has no event-type filter: with Business Events `enabled`, every event type listed above is
published, and neither property exists — the engine plugin's `enabledEventTypes`, which never had
any effect, was removed in 1.4.0.
{{< /note >}}

`enabled` is a master switch: it turns the whole mechanism on or off. To publish only *some* of the
[event types](#business-event-types), narrow the selection with `enabled-event-types` and
`disabled-event-types`.

Both take a list of tokens naming event types by their `<entity>:<event>` pair — the same pair that
forms the fully-qualified `<prefix>:<entity>:<event>` type:

<table class="table desc-table">
  <tr><th>Token</th><th>Matches</th></tr>
  <tr><td><code>*</code></td><td>every event type</td></tr>
  <tr><td><code>&lt;entity&gt;:*</code>, or just <code>&lt;entity&gt;</code></td><td>every event on that entity, e.g. <code>variable-instance:*</code></td></tr>
  <tr><td><code>&lt;entity&gt;:&lt;event&gt;</code></td><td>a single type, e.g. <code>task-instance:complete</code></td></tr>
  <tr><td><code>&lt;prefix&gt;:&lt;entity&gt;:&lt;event&gt;</code></td><td>the same, written the way the tables above and <code>metadata.type</code> spell it; the prefix must be the <a href="#configuration">configured</a> one</td></tr>
</table>

An event is published when `enabled-event-types` matches it **and** `disabled-event-types` does not —
the denylist always wins. Tokens are matched case-insensitively.

Publish everything except the two highest-volume entities:

```yaml
eximeebpms:
  bpm:
    business-events:
      enabled: true
      disabled-event-types:
        - variable-instance:*
        - activity-instance:*
```

Publish only the task lifecycle, minus assignment/update changes:

```yaml
eximeebpms:
  bpm:
    business-events:
      enabled: true
      enabled-event-types:
        - task-instance:*
      disabled-event-types:
        - task-instance:update
```

Outside Spring Boot, the same two properties are set on the engine plugin, comma-separated —
in standalone `bpm-platform.xml` and, with the identical syntax, in the WildFly subsystem:

```xml
<process-engine name="default">
  ...
  <plugins>
    <plugin>
      <class>org.eximeebpms.bpm.engine.impl.businessevent.BusinessEventConfigurationPlugin</class>
      <properties>
        <property name="enabled">true</property>
        <property name="publisher">kafka</property>
        <property name="disabledEventTypes">variable-instance:*,activity-instance:*</property>
      </properties>
    </plugin>
  </plugins>
</process-engine>
```

{{< note title="A token that names nothing fails startup" class="warning" >}}
A token naming an unknown entity, or an unknown event on a known entity, aborts engine bootstrap with
`InvalidBusinessEventTypeException` rather than silently matching nothing. This is checked even while
`enabled` is still `false`, so a typo cannot lie in wait until the feature is switched on. When a
filter is in effect, the engine logs the resulting set of published types at startup.
{{< /note >}}

Two things worth knowing before narrowing the list:

* **Consumers see gaps, not reordering.** Disabling `process-instance:start` while leaving
  `process-instance:end` enabled means downstream systems receive an `end` event for an instance they
  never saw start. Delivery order among the types that *are* published is unaffected.
* **`process-instance:*` does not cover the update event.** Its entity is `process-instance-update`,
  not `process-instance` (see the [type table](#process--task-lifecycle) above), so it needs its own
  token: `process-instance-update:update`.

The filter is resolved once, when the engine starts; changing it requires a restart. It has no effect
on outbox rows already written — those are dispatched as normal.

# Built-in Publishers

## `noop` (default)

Writes to the outbox but never dispatches anywhere. Useful for exercising the outbox and cleanup mechanics without wiring an external system.

## `kafka`

Publishes events to an Apache Kafka topic. Run needs Kafka brokers 2.1 or later; so do the Tomcat and WildFly distributions since 1.4.6-ee (Enterprise Edition). If your application adds the plugin directly, check the version of `kafka-clients` selected by your build. The same requirements apply when moving to 4.4.0. Review [Kafka’s upgrade notes](https://kafka.apache.org/44/getting-started/upgrade/) for other client settings.

In Run, enable the publisher with `publisher: kafka` and configure it under `publisher-properties`. On Tomcat and WildFly, set these properties in the business event plugin’s `<properties>` element, with one Kafka setting per line in `publisherProperties`:

```xml
<property name="enabled">true</property>
<property name="publisher">kafka</property>
<property name="publisherProperties">
  kafka.bootstrap-servers=broker.example.org:9092
  kafka.topic=business-events
</property>
```

<table class="table desc-table">
  <tr><th>Property</th><th>Required</th><th>Description</th></tr>
  <tr><td><code>kafka.bootstrap-servers</code></td><td>yes</td><td>Comma-separated list of Kafka bootstrap servers. The engine does not start if the list contains an empty entry, such as a trailing comma (on Tomcat and WildFly since 1.4.6-ee).</td></tr>
  <tr><td><code>kafka.topic</code></td><td>yes</td><td>Kafka topic events are published to.</td></tr>
  <tr><td><code>kafka.client-id</code></td><td>no</td><td>Kafka client id.</td></tr>
  <tr><td><code>kafka.send-timeout-ms</code></td><td>no</td><td>Timeout waiting for broker acknowledgement. Default <code>30000</code>.</td></tr>
  <tr><td><code>kafka.client.*</code></td><td>no</td><td>Passed through verbatim to the underlying Kafka producer, with the <code>kafka.client.</code> prefix stripped (e.g. <code>kafka.client.acks=all</code> becomes producer property <code>acks=all</code>).</td></tr>
</table>

### Broker login with SASL {#kafka-sasl}

Set the Kafka client's own properties with the `kafka.client.` prefix, for example `kafka.client.security.protocol=SASL_SSL`, `kafka.client.sasl.mechanism=SCRAM-SHA-512` and `kafka.client.sasl.jaas.config`. On WildFly, `PLAIN` and `SCRAM` work since 1.4.6-ee; before, the engine did not start with them.

For `OAUTHBEARER` with Kafka’s built-in login handler, use `org.apache.kafka.common.security.oauthbearer.OAuthBearerLoginCallbackHandler`. The old class in the `.oauthbearer.secured` package was removed. In Run and on Tomcat (since 1.4.6-ee), this handler needs two settings:

* the JVM option `-Dorg.apache.kafka.sasl.oauthbearer.allowed.urls=<token endpoint URL>`
* the property `kafka.client.sasl.oauthbearer.jwt.validator.class=org.apache.kafka.common.security.oauthbearer.ClientJwtValidator`

Without them the engine does not start. If you embed the plugin and supply jose4j, you can keep the default JWT validator. The WildFly distribution does not support `OAUTHBEARER`.

### Producer defaults

Tomcat includes the library for the default LZ4 compression again in 1.4.6-ee. On Tomcat 1.2.19-ee through 1.4.5-ee and Community Edition 1.4.0 and 1.4.1, the missing library prevents delivery with the default settings. Set `kafka.client.compression.type=gzip` until you upgrade.

The publisher sets these producer defaults; a `kafka.client.*` property overrides any of them:

<table class="table desc-table">
  <tr><th>Producer property</th><th>Default</th></tr>
  <tr><td><code>acks</code></td><td><code>all</code></td></tr>
  <tr><td><code>enable.idempotence</code></td><td><code>true</code></td></tr>
  <tr><td><code>retries</code></td><td><code>2147483647</code></td></tr>
  <tr><td><code>linger.ms</code></td><td><code>0</code>. Since 1.4.5-ee (Enterprise Edition); before, <code>5</code>.</td></tr>
  <tr><td><code>compression.type</code></td><td><code>lz4</code></td></tr>
  <tr><td><code>max.in.flight.requests.per.connection</code></td><td><code>1</code>, so a retried request cannot land after a later one.</td></tr>
  <tr><td><code>request.timeout.ms</code></td><td>The smaller of <code>25000</code> and <code>kafka.send-timeout-ms</code> minus <code>linger.ms</code>. Since 1.4.5-ee (Enterprise Edition).</td></tr>
  <tr><td><code>delivery.timeout.ms</code></td><td><code>kafka.send-timeout-ms</code>, or <code>linger.ms</code> plus <code>request.timeout.ms</code> if that is longer. Since 1.4.5-ee (Enterprise Edition); before, the Kafka client's default of 120 seconds.</td></tr>
</table>

Successive single-event publishes from the dispatcher thread each wait for their acknowledgement, so a `linger.ms` above `0` only delays them: measured for the publisher alone, without the engine's transaction, against one local broker, about 170 single publishes per second with `5` and about 5900 with `0`. On a cluster, throughput depends on network round trips and replication. Events handed over together in one call can still be grouped while the previous request is in flight, in smaller producer batches than with a linger. Set `kafka.client.linger.ms=5` to keep the earlier behaviour.

The aligned defaults shorten the producer's retry window to about the time the publisher waits. Before, the producer kept retrying for the Kafka client's default of 120 seconds, so during a broker outage events the engine had already given up on and sent again could still reach the topic long afterwards. The alignment does not cancel a send when the publisher stops waiting, and an explicit, longer `kafka.client.request.timeout.ms` or `kafka.client.delivery.timeout.ms` lengthens the window again: a single-event publish still gives up after `kafka.send-timeout-ms`. When `kafka.send-timeout-ms` leaves less than one second beyond `linger.ms`, nothing is computed: explicitly set timeouts are kept, the Kafka client defaults apply to the rest, and a warning is logged. An event whose wait ends in a timeout or is interrupted has an unknown outcome: the broker may still have written it.

With `events-per-publish` above `1`, the publisher hands the events of a call to the producer in order without waiting for each acknowledgement, up to the first one it refuses, then waits for them together. Handing over is limited to `kafka.send-timeout-ms`, checked before each event, so it can run over by the time one event waits for Kafka metadata or buffer space (`max.block.ms`); the events not handed over are sent in the next cycle. The wait for the acknowledgements starts after the last event is handed over and lasts `delivery.timeout.ms` plus one second, or `kafka.send-timeout-ms` when the timeouts are not aligned. The first event the producer refuses, for example because it is larger than `max.request.size` or because the topic's metadata did not arrive in time, stops the call: no later event of the call is sent, and the dispatcher sends them again in its next cycle.

# Writing a Custom Publisher

To deliver events somewhere other than Kafka (a webhook, a message broker, a SIEM ingestion endpoint), implement the `BusinessEventPublisher` SPI:

```java
package org.eximeebpms.bpm.commons.eventbus;

public interface BusinessEventPublisher extends AutoCloseable {

  String getName();

  default void init(Map<String, String> properties) {
  }

  BusinessEventPublishResult publish(Event event);

  default List<BusinessEventPublishResult> publishAll(List<Event> events) {
    // publish(...) one by one, stopping at the first event that is not published
  }

  @Override
  default void close() {
  }
}
```

`publishAll` was added in 1.4.5-ee, **Enterprise Edition only**. Implement it if the target can take several events in one request; it is called when `events-per-publish` is above `1`. Return one result per event, in order. Once you know an event was not published, do not send any later event of the call; return a failed result for each of them without sending, for example `BusinessEventPublishResult.notAttempted()`. The dispatcher sends them again in its next cycle, so a later event sent anyway would reach the target before the failed one and again with the resend. If the target receives the events together and reports each outcome afterwards, return each event's own outcome; the dispatcher marks only the leading successful events as delivered and sends the rest again, in order.

Register the implementation so it's discoverable under its `getName()` value, then set `publisher: <name>` in configuration. `init(Map<String, String>)` receives whatever is configured under `publisher-properties` for that publisher name.

# Script Guard / SIEM Integration

As of [1.2.19-ee]({{< ref "/release-notes/release-notes-1.2-ee.md" >}}#12-19-ee), [Script Guard]({{< ref "/user-guide/process-engine/script-guard.md" >}}) violations are published as business events (`bpms:script-violation:create` by default) through this same mechanism. This means routing Script Guard violations to a SIEM is a matter of enabling Business Events and pointing the configured publisher at your SIEM ingestion endpoint (via the Kafka publisher, or a custom `BusinessEventPublisher` implementation) — no separate integration is required. The same applies to the [user operation log]({{< ref "/user-guide/process-engine/business-events-fields.md#user-operation-log" >}}) events introduced in 1.3.1-ee, which give a SIEM a real-time feed of administrative actions (task assignment/suspension, batch/job/deployment operations) in addition to the periodic `ACT_HI_OP_LOG` table.

# Querying the Outbox

The engine exposes a query API over the outbox via `BusinessEventService`:

```java
processEngine.getBusinessEventService()
    .createBusinessEventOutboxQuery()
    .processInstanceId(processInstanceId)
    .eventType("bpms:script-violation:create")
    .list();
```

This is primarily useful for diagnostics and for verifying delivery independently of the configured publisher. Results are ordered by id, which follows write order. `unprocessed()` restricts the query to events not yet delivered. So the delivery backlog and its oldest event are:

```java
BusinessEventQuery pending = processEngine.getBusinessEventService()
    .createBusinessEventOutboxQuery()
    .unprocessed();
long backlog = pending.count();
List<BusinessEventOutbox> oldest = pending.listPage(0, 1); // getCreatedDate() gives its age
```

`unprocessed()` and `BusinessEventOutbox.getCreatedDate()` are **Enterprise Edition** additions. Community Edition 1.4.0 has neither.

`count()` scans every undelivered event, so it slows down as the backlog grows, and with millions of events it is too slow to poll. To watch the backlog, use `getOutboxBacklog()` instead. It reads only the two ends of the outbox's id index, so its cost does not grow with the backlog. On PostgreSQL it also steps over the index entries of events delivered since the last vacuum:

```java
BusinessEventOutboxBacklog backlog = processEngine.getBusinessEventService().getOutboxBacklog();
long upTo = backlog.estimatedPending();               // upper bound, not a count
Instant oldest = backlog.oldestUnprocessedCreatedDate(); // null when nothing is waiting
```

`estimatedPending()` is the width of the id range from the oldest undelivered event to the newest event. Ids skipped by rolled-back transactions, or by identity caches the database discards on restart, make it larger than the true count. While business events are disabled, the method returns an empty backlog. `getOutboxBacklog()` is an **Enterprise Edition** addition, available from 1.4.2-ee.
