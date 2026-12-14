---

title: 'Incidents'
weight: 210

menu:
  main:
    identifier: "user-guide-process-engine-incidents"
    parent: "user-guide-process-engine"

---


Incidents are notable events that happen in the process engine. Such incidents usually indicate some kind of problem related to process execution. Examples of such incidents may be a failed job with depleted retries (retries = 0), indicating that an execution is stuck and manual administrative action is necessary to repair the process instance. If such incidents arise, the process engine fires an internal event which can be handled by a configurable incident handler.

In the default configuration, the process engine writes incidents to the process engine database. You may then query the database for different types and kinds of incidents using the `IncidentQuery` exposed by the `RuntimeService`:

```java
runtimeService.createIncidentQuery()
  .processDefinitionId("someDefinition")
  .list();
```

Incidents are stored in the ACT_RU_INCIDENT database table.

{{< note title="" class="info" >}}
For incident metrics (created, resolved, deleted, currently open), see [Application Monitoring]({{< ref "/user-guide/process-engine/application-monitoring.md#incidents" >}}). Note that the counter meters there require `history-level: full`.
{{< /note >}}

If you want to customize the incident handling behavior, it is possible to replace the default incident handlers in the process engine configuration and provide custom implementations (see below).


# Incident Types

There are different types of incidents. Currently the process engine supports the following incidents:

* **failedJob**: is raised when automatic retries for a job (timer or asynchronous continuation) have been depleted. The incident indicates that the corresponding execution is stuck and will not continue automatically. Administrative action is necessary. The incident is resolved when the job is manually executed or when the retries for the corresponding job are set to a value > 0.
* **failedExternalTask**: is raised when a worker of an [External Task]({{< ref "/user-guide/process-engine/external-tasks.md" >}}) reports a failure and the given retries are set to a value <= 0. The incident indicates that the corresponding external task is stuck and will not be fetched by a worker. Administrative action is necessary to reset the retries.

It is possible to create custom incidents of any type with the Java API.

# Creating and Resolving Custom Incidents

An incident of any type can be created by calling `RuntimeService#createIncident` ...

```java
runtimeService.createIncident("someType", "someExecution", "someConfiguration", "someMessage");
```

... or directly `DelegateExecution#createIncident`.
```java
delegateExecution.createIncident("someType", "someConfiguration", "someMessage");
```

Custom incidents must always be related to an existing Execution.

An incident of any type, except for **failedJob** and **failedExternalTask**, can be resolved by calling `RuntimeService#resolveIncident`.

Incidents can be {{< restref page="createIncident" text="created" tag="Execution" >}} and {{< restref page="resolveIncident" text="resolved" tag="Incident" >}} through the REST API as well.


# Reading Incidents with Related Details

{{< note title="Enterprise Edition 1.4.5-ee and later" class="warning" >}}
Reading incidents with related details, and the process definition key on runtime incidents, are available in Enterprise Edition 1.4.5-ee and later.
{{< /note >}}

An incident raised in a called process instance is propagated to every calling process instance: the incident on the call activity carries no message or configuration of its own, only the ids of its *cause* incident (one level down) and its *root cause* incident (where the failure happened).

Every incident read with an incident query carries its process definition key (`Incident#getProcessDefinitionKey`). On request, a query also returns what is needed to show and act on an incident without further reads per incident:

```java
List<Incident> incidents = runtimeService.createIncidentQuery()
  .withRelatedDetails()
  .list();

Incident incident = incidents.get(0);
incident.getActivityName();        // e.g. "Check invoice", from the BPMN
incident.getFailedActivityName();
Incident rootCause = incident.getRootCauseIncident();
if (rootCause != null) {
  rootCause.getIncidentMessage();  // the error that started the propagation
  rootCause.getConfiguration();    // the failed job or external task id
  rootCause.getProcessInstanceId();
}
```

`HistoryService#createHistoricIncidentQuery` offers the same with `HistoricIncidentQuery#withRelatedDetails`. Through the REST API, pass `withRelatedDetails=true` to {{< restref page="getIncidents" text="Get Incidents" tag="Incident" >}}, {{< restref page="getIncident" text="Get Incident" tag="Incident" >}} or {{< restref page="getHistoricIncidents" text="Get Historic Incidents" tag="Historic-Incident" >}}; the details come as flat properties such as `activityName`, `rootCauseIncidentMessage` and `rootCauseIncidentConfiguration`.

* **Activity names** are read from the deployed process definition and are `null` when the activity has no name. A definition not yet in the [deployment cache]({{< ref "/user-guide/process-engine/deployment-cache.md" >}}) is loaded into it once, which reads its deployment and parses its BPMN; if the engine uses more process definition versions than the cache holds (`cacheCapacity`, default 1000), raise the capacity, or definitions are read again after being evicted. For historic incidents, the names are also `null` when the process definition has been deleted. If the BPMN of a definition does not parse, or an expression in it does not compile or uses a function the engine no longer provides, its activity names are `null` and the engine logs the warning `ENGINE-26002` with the definition id; the incidents are still returned. A database failure while loading the definition or any failure while checking whether it still exists fails the read. An error that the engine identifies as an extension failure also fails the read, including when a parse listener reports the model invalid. If the definition is found deleted during loading, an extension failure that the engine does not identify as such and that has no infrastructure cause can leave the activity names `null`.
* **Cause and root cause incidents** are only returned if the authenticated user could read them with an incident query themselves; they usually belong to another process instance, possibly of another process definition or tenant. Otherwise they are `null` and only their ids are returned.
* Cause and root cause incidents are read for all returned incidents together, in batches of up to 1000 distinct related incident ids; the user's authorization and tenant checks can make the batches smaller. A page without propagated incidents needs no such read. Counting incidents is not affected.


# (De-)Activate Incidents


The process engine allows you to configure  whether certain incidents should be raised or not, based on the incident type.
The following properties are available in the `org.eximeebpms.bpm.engine.ProcessEngineConfiguration` class:

  * `createIncidentOnFailedJobEnabled`: indicates whether Failed Job incidents should be raised or not.


# Implement Custom Incident Handlers

Incident Handlers are responsible for handling incidents of a certain type (see [Incident Types]({{< relref "#incident-types" >}}) ).

An Incident Handler implements the following interface:

```java
public interface IncidentHandler {

  String getIncidentHandlerType();

  Incident handleIncident(IncidentContext context, String message);

  void resolveIncident(IncidentContext context);

  void deleteIncident(IncidentContext context);

}
```

The `handleIncident` method is called when a new incident is created. The `resolveIncident` method is called when an incident is resolved. If you want to provide a custom incident handler implementation you can replace one or multiple incident handlers using the following method:

```java
org.eximeebpms.bpm.engine.impl.cfg.ProcessEngineConfigurationImpl.setCustomIncidentHandlers(List<IncidentHandler>)
```

An example of a custom incident handler could be a handler which extends the default behavior by sending an email to an administrator whenever an incident of type ``failedJob`` occurs. However, just adding the custom incident handler overwrites the default behavior with the custom incident handlers behavior. As a consequence, the default incident handler is not executed anymore. If the default behavior should be executed as well, then the custom incident handler also needs to invoke the default incident handler, which includes using internal API.

{{< note title="Use of Internal API" class="warning" >}}

Please be aware that this API is **not** part of the [public API]({{< ref "/introduction/public-api.md" >}}) and may change in later releases.

{{< /note >}}

# Composite Incident Handlers

By default, an incident can only be handled by one handler with a same type.
Composite incident handlers allow defining one main and multiple sub handlers. Only the result from the "main" incident handler will be returned.

To enable composite incident handlers, configure the following property:

```xml
<property name="compositeIncidentHandlersEnabled" value="true" />
```

If you want to provide multiple incident handlers, you can add them using the following method:

```java
org.eximeebpms.bpm.engine.impl.cfg.ProcessEngineConfigurationImpl.setCustomIncidentHandlers(List<IncidentHandler>)
```

All additional incident handlers will be added as sub handlers to the `CompositeIncidentHandler` for the same handler type.

By default, the main handler is `DefaultIncidentHandler`. To override the main handler, create a `CompositeIncidentHandler` with your own main `IncidentHandler` and initialize the incident handlers in the engine configuration before setting up the engine.

See javadoc for more details
{{< javadocref page="org/eximeebpms/bpm/engine/impl/incident/CompositeIncidentHandler.html" text="Composite Incident Handler" >}}.
