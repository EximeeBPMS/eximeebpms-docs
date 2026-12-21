---

title: 'Timer Events'
weight: 40

menu:
  main:
    identifier: "bpmn-ref-events-timer-events"
    parent: "bpmn-ref-events"
    pre: "Events waiting on a timer condition."
---


Timer events are events which are triggered by a defined timer. They can be used as start event, intermediate event or boundary event. Boundary events can be interrupting or not.

<div data-bpmn-diagram="../bpmn/event-timer" ></div>


# Configuration

Timers are only fired when the [Job Executor]({{< ref "/user-guide/process-engine/the-job-executor.md" >}}) is enabled.


# Defining a Timer

Timers are configured using an [ISO 8601][iso-8601] time format. A timer definition must have exactly one of the following elements.

## Time Date

This format specifies a fixed time and date in adhering to the [ISO 8601][iso-8601] format, when the trigger will be fired.

Example:

```xml
<timerEventDefinition>
  <timeDate>2011-03-11T12:13:14Z</timeDate>
</timerEventDefinition>
```

## Time Duration

To specify how long the timer should run before it is fired, a timeDuration can be specified as a sub-element of timerEventDefinition. It is possible to define the duration in two different [ISO 8601 Durations](http://en.wikipedia.org/wiki/ISO_8601#Durations) formats:
<ul>
  <li>PnYnMnDTnHnMnS</li>
  <li>PnW</li>
</ul>

Example (interval lasting 10 days):

```xml
<timerEventDefinition>
  <timeDuration>P10D</timeDuration>
</timerEventDefinition>
```

## Time Cycle

Specifies repeating intervals, which can be useful for starting process periodically, or for sending multiple reminders for overdue user tasks. A time cycle element can be in two formats. One option is the format of recurring [time duration](#time-duration), as specified by the [ISO 8601 Repeating Intervals](http://en.wikipedia.org/wiki/ISO_8601#Repeating_intervals) standard.

Example (3 repeating intervals, each lasting 10 hours):

```xml
<timerEventDefinition>
  <timeCycle>R3/PT10H</timeCycle>
</timerEventDefinition>
```

A time cycle can also be a cron expression. The following one fires every 5 minutes, starting at the full hour:

```
0 0/5 * * * ?
```

A value that starts with `R` is read as an ISO 8601 repeating interval; any other value is read as a cron expression.

### Cron expressions

The engine parses cron with the `SPRING53` preset of the cron-utils library, which follows the dialect of the Spring Framework 5.3 `CronExpression`, not the Quartz `CronTrigger` dialect and not Unix crontab. A cron pattern has exactly six fields, separated by spaces:

| Field | Allowed values | Special characters |
|---|---|---|
| Seconds | 0–59 | `*` `,` `-` `/` |
| Minutes | 0–59 | `*` `,` `-` `/` |
| Hours | 0–23 | `*` `,` `-` `/` |
| Day of month | 1–31 | `*` `,` `-` `/` `?` `L` `W` `LW` |
| Month | 1–12 or `JAN`–`DEC` | `*` `,` `-` `/` |
| Day of week | 0–7 or `MON`–`SUN` | `*` `,` `-` `/` `?` `L` `#` |

Differences from the dialects you may know:

* **Day-of-week numbers.** `1` is Monday and `7` is Sunday; `0` is Sunday as well. In Quartz, `1` is Sunday and `7` is Saturday. `0 0 0 ? * 5#2` therefore fires on the second **Friday** of a month, not on the second Thursday. Names (`MON`–`SUN`) mean the same in every dialect and avoid the ambiguity: `0 0 0 ? * FRI#2`. Write day and month names in uppercase: the engine converts an expression to uppercase using the default locale of the JVM, so lowercase names can fail to parse, for example under a Turkish locale.
* **No year field.** Quartz allows an optional seventh field for the year; the engine rejects an expression with seven fields. It also rejects the five-field Unix crontab form: the six fields start with the seconds.
* **Day of month and day of week together.** When both fields are restricted, a time must match both: `0 0 0 1 * MON` fires only on a Monday that is the first day of a month. Quartz does not allow both fields to be restricted, and Unix crontab fires when either matches. To restrict only one of them, put `?` or `*` in the other; `?` in both fields never matches.
* **Macros.** `@yearly` (or `@annually`), `@monthly`, `@weekly` (Sunday), `@daily` (or `@midnight`) and `@hourly` stand for the corresponding expressions, at the start of the period. Macros are lowercase only.

Examples:

| Expression | Fires |
|---|---|
| `0 0 9 * * MON-FRI` | at 9:00 Monday through Friday |
| `0 0/15 8-16 * * ?` | every 15 minutes from 8:00 to 16:45 |
| `0 0 0 L * ?` | at midnight on the last day of every month |
| `0 0 12 15W * ?` | at noon on the weekday (Monday to Friday) nearest to the 15th |
| `0 30 6 ? * 5L` | at 6:30 on the last Friday of every month |
| `0 0 0 ? * MON#1` | at midnight on the first Monday of every month |

An expression with no next execution, such as `0 0 0 30 2 ?` (February 30th), `0 0 0 ? * 5#6` (a sixth Friday) or `0 0 0 ? * ?`, is accepted at deployment. Such a timer is due immediately, and a repeating one becomes due again immediately every time it fires, so check an expression before you deploy it.

{{< note title="Enterprise Edition 1.4.6-ee and later" class="warning" >}}
In Enterprise Edition 1.4.6-ee and later, the engine fails to schedule such a timer instead: calculating a due date fails when the cron cycle has no next execution after the date it starts from, in the engine's time zone. For a process-level timer start event this fails the deployment; for any other timer it fails the command that reaches the timer, for example the start of the process instance. When a repeating timer job calculates its next occurrence, including one whose cycle is evaluated again (`reevaluateTimeCycleWhenDue`), the job fails instead.

Before upgrading, check the cron cycles of deployed timers, including those returned by expressions. A repeating timer job that already fires without pause fails from then on and, if failed jobs create incidents (the default), raises an incident once its retries are used up. Deleting the latest version of a process, or its deployment, schedules the timer start events of the version before it again, so it fails while that version has such a start timer. Delete that older version first, once it has no running process instances (deleting it with cascade also deletes its instances and their history), or, if its timer cycle is an expression, make the expression return a valid cycle; deploying a corrected model adds a new version and leaves the older one as it is.
{{< /note >}}

A cron expression is evaluated in the default time zone of the JVM that runs the engine (see [Handling of Timezones](#handling-of-timezones)). When a repeating cron timer job starts, the engine uses the current time to calculate its next due date. When clocks go back, a local time in the repeated hour can match once or at both UTC offsets, depending on when the next due date is computed; to avoid this, schedule outside that hour or run the JVM in UTC. Holidays are not taken into account.

### Which timers repeat

A cycle repeats only where the timer can fire more than once: on a timer start event, a non-interrupting timer start event of an event subprocess, a non-interrupting boundary event and a timeout task listener. A timer intermediate catching event, an interrupting boundary event and an interrupting timer start event of an event subprocess fire once, at the first due date of the cycle. An ISO 8601 repeating interval limits the repetitions: `R3/PT10H` schedules due dates 10, 20 and 30 hours after its start, and `R/PT10H` has no limit. When calculating the next due date, the engine skips missed occurrences, so late execution can reduce the total number of firings; a job executed exactly at the last due date can schedule that due date once more. A cron expression repeats without end.

The [job definition]({{< ref "/user-guide/process-engine/process-engine-concepts.md#job-types" >}}) of a timer shows the timer definition as its configuration, prefixed with its kind: `DATE: 2011-03-11T12:13:14Z`, `DURATION: P10D`, `CYCLE: 0 0 9 * * MON-FRI`. An expression appears as written in the model, for example `CYCLE: ${cycle}`.

The recurring time duration option is better suited for handling relative timers, which are calculated in respect to some particular point in time (e.g., the time when a user task was started), while cron expressions can handle absolute timers - which is particularly useful for timer start events.

### Modify a Time Cycle
A timer's repeat cycle can be controlled via the {{< restref page="setJobDuedate" text="REST API" tag="Job" >}} or by calling the ManagementService. By setting the due date of a timer, it is possible to change the point in time when a timer is executed. 

```java
managementService.setJobDuedate(String jobId, Date newDuedate)
```

Changes to one timer instance do not automatically affect subsequent timer instances. For example, a certain recurring timer produces a timer event every 30 minutes. If the due date of one timer event is changed (e.g. +15minutes), it would be executed 45 minutes after the previous timer. However, the following timer would follow the old pattern and would execute 15 minutes after the changed timer.

If the desired outcome is to calculate the due dates of all subsequent timers based on the changes made, then it is possible to pass a `cascade` flag (when using the {{< restref page="setJobDuedate" text="REST API" tag="Job" >}}) or use the following Java API method:

```java
managementService.setJobDuedate(String jobId, Date newDuedate, boolean cascade)
```


## Expressions

You can use expressions for the timer event definitions. By doing so you can influence the timer definition based on process variables. The process variables must contain the [ISO 8601][iso-8601] (or cron for cycle type) string for the appropriate timer type. For a top-level timer start event, the engine evaluates the expression at deployment, before process variables are available. The expression can reference a bean.

```xml
<boundaryEvent id="escalationTimer" cancelActivity="true" attachedToRef="firstLineSupport">
  <timerEventDefinition>
    <timeDuration>${duration}</timeDuration>
  </timerEventDefinition>
</boundaryEvent>
```

### Re-evaluate a time cycle

A timer's repeat cycle can be updated if the defined expression is changed. This is achieved by re-evaluation of the expression next time when a timer is fired. So the new cycle will be effective from the next scheduled timer.

Let's observe a scenario with the following timer defined where `myBean.getCycle()="R3/PT2H"`:

```xml
<startEvent id="theStart">
  <timerEventDefinition>
    <timeCycle>#{myBean.getCycle()}</timeCycle>
  </timerEventDefinition>
</startEvent>
```
Let's assume the timer is meant to fire at 1 p.m., 3 p.m., and 5 p.m.

At 4 p.m., after the timer has fired two times, we adjust the bean to return `myBean.getCycle()="R2/PT30M"`. In effect, the timer will still be triggered at 5 p.m. (as initially scheduled and calculated by the previous cycle). Afterward, it will fire at 5:30 p.m. and 6 p.m. (based on the new cycle).

The feature is disabled by default. To enable it, set the `reevaluateTimeCycleWhenDue` property to `true` in the process engine configuration.

{{< note title="Heads-up!" class="info" >}}
To enforce an immediate re-evaluation of a time cycle, follow the steps:

1. Change the expression of the time cycle (e.g., Adjust the Spring bean that resolves the cycle).
1. Update the current timer job due date:
  * via Java API: {{< javadocref page="org/eximeebpms/bpm/engine/ManagementService.html#setJobDuedate%28java.lang.String,java.util.Date%29" text="ManagementService#setJobDuedate" >}}
  * via REST API: {{< restref page="setJobDuedate" text="Job/operation/setJobDuedate" tag="Job" >}}
  * via Cockpit: Navigate to the Job view of the currently running process instance and select "Change due date for this Job" button.

After this job is executed, the next jobs will be created with adjusted time cycle.
{{< /note >}}
## Handling of Timezones

The configuration `2022-03-11T12:13:14` does not specify a time zone. At runtime, such a date is interpreted in the local time zone of the JVM executing the process. This can be problematic in various cases, such as when running multiple EximeeBPMS nodes in different time zones or when you cannot assume the time zone the platform runs in. Furthermore, there can be glitches with respect to daylight saving time (DST). If in doubt, specify the time in UTC (e.g., `2022-03-11T12:13:14Z`) or with a UTC-relative offset (e.g., `2022-03-11T12:13:14+01`).

## Camunda Extensions

<table class="table table-striped">
  <tr>
    <th>Attributes</th>
    <td>
      <a href="{{< ref "/reference/bpmn20/custom-extensions/extension-attributes.md#asyncbefore" >}}">camunda:asyncBefore</a>,
      <a href="{{< ref "/reference/bpmn20/custom-extensions/extension-attributes.md#asyncafter" >}}">camunda:asyncAfter</a>,
      <a href="{{< ref "/reference/bpmn20/custom-extensions/extension-attributes.md#exclusive" >}}">camunda:exclusive</a>,
      <a href="{{< ref "/reference/bpmn20/custom-extensions/extension-attributes.md#jobpriority" >}}">camunda:jobPriority</a>
    </td>
  </tr>
  <tr>
    <th>Extension Elements</th>
    <td>
      <a href="{{< ref "/reference/bpmn20/custom-extensions/extension-elements.md#failedjobretrytimecycle" >}}">
        camunda:failedJobRetryTimeCycle</a>,
      <a href="{{< ref "/reference/bpmn20/custom-extensions/extension-elements.md#inputoutput" >}}">
        camunda:inputOutput</a>
    </td>
  </tr>
  <tr>
    <th>Constraints</th>
    <td>&ndash;</td>
  </tr>
</table>


# Timer Start Event

A timer start event is used to create process instance at a given time. It can be used both for processes which should start only once and for processes that should start in specific time intervals.

Note: A subprocess cannot have a timer start event.

Note: A timer start event is scheduled as soon as process is deployed. There is no need to call `startProcessInstanceBy...`, although calling start process methods is not restricted and will cause one more start of the process at the time of the `startProcessInstanceBy...` invocation.

The XML representation of a timer start event is the normal start event declaration, with a timer definition sub-element. The following example process will start 4 times, in 5 minute intervals, starting on 11th of March 2022, at 12:13 (UTC +01, 24 hour clock system):


```xml
<startEvent id="theStart">
  <timerEventDefinition>
    <timeCycle>R4/2022-03-11T12:13+01/PT5M</timeCycle>
  </timerEventDefinition>
</startEvent>
```

and this process will start once, on a selected date, at Greenwich time:

```xml
<startEvent id="theStart">
  <timerEventDefinition>
    <timeDate>2022-03-11T12:13:14Z</timeDate>
  </timerEventDefinition>
</startEvent>
```


# Timer Intermediate Catching Event

A timer intermediate event acts as a stopwatch. When an execution arrives in catching event activity, a timer is started. When the timer fires (e.g., after a specified interval), the sequence flow going out of the timer intermediate event is followed.

A timer intermediate event is defined as an intermediate catching event. The specific type sub-element in this case is a timerEventDefinition element.

```xml
<intermediateCatchEvent id="timer">
  <timerEventDefinition>
    <timeDuration>PT5M</timeDuration>
  </timerEventDefinition>
</intermediateCatchEvent>
```


# Timer Boundary Event

A timer boundary event acts as a stopwatch and as an alarm clock. When an execution arrives in the activity to which the boundary event is attached, a timer is started. When the timer fires (e.g.,  after a specified interval), the activity is interrupted and the sequence flow going out of the timer boundary event are followed.

There is the difference between an interrupting and a non interrupting timer event. The interrupting event is the default. The non-interrupting event leads to the original activity not being interrupted, the activity stays there. Instead, an additional execution is created and sent over the outgoing transition of the event. In the XML representation, the cancelActivity attribute is set to false:

```xml
<boundaryEvent id="escalationTimer" cancelActivity="false" />
  <timerEventDefinition>
    <timeDuration>PT4H</timeDuration>
  </timerEventDefinition>
</boundaryEvent>
```

{{< note title="A path back to the same activity" class="warning" >}}
A non-interrupting event leaves the activity running. If its outgoing sequence flow leads back to that activity, every pass adds another instance of it while the previous one stays, so the process instance grows until the timer stops firing. A timer on a fixed date in the past makes this worse, because it fires again immediately. The engine logs a warning when it deploys such a model. To bound the damage, the engine property `maxExecutionsPerProcessInstance` can be set (see [Process Engine Configuration]({{< ref "/reference/deployment-descriptors/tags/process-engine.md" >}})). The deployment warning and `maxExecutionsPerProcessInstance` were added in 1.4.5-ee, <strong>Enterprise Edition only</strong>.
{{< /note >}}

[iso-8601]: https://en.wikipedia.org/wiki/ISO_8601
