---

title: "Overview"
weight: 10
layout: "single"

menu:
  main:
    identifier: "rest-api-overview"
    parent: "rest-api"

---


The goal of the REST API is to provide access to all relevant interfaces of the engine.


# Structure

These documents explain all existing methods in the REST API. For each method they provide:

* An informal description
* HTTP verb and URL
* Possible query, path or message body parameters
* A detailed description of the response content
* Possible response codes
* A brief example request and response


# Engine Usage

The methods as described work on the default process engine as given by the available `ProcessEngineProvider` service.

You may prepend `/engine/{name}` to any of the methods (unless otherwise documented) to access another engine where `{name}` is the name of the process engine as returned by `ProcessEngine#getName()`, e.g., `/engine/myEngineName/task`.


# REST API v2

**Available in Enterprise Edition 1.4.5-ee and later.** Reads that the new Cockpit needs, and that cannot be added to the existing API without changing an existing operation, are offered in a second API, **v2**, beside the existing one. The existing API is not deprecated and does not change; both are used together.

Use `/v2/...` for the default engine or `/engine/{name}/v2/...` for a named engine. The OpenAPI document groups v2 operations under tags ending in "(v2)".

## Collection searches

Use `POST /v2/<resources>/search` to search a collection, for example `POST /v2/process-definitions/search`.

* The JSON request body has three optional parts: `filter`, the criteria, combined with AND; `sort`, a list of `{"field": ..., "order": "asc" | "desc"}`; and `page`, `{"from": ..., "limit": ...}`. A read can take further optional properties, which its description names. An unknown property, criterion or sort field is rejected with status `400`.
* The response holds `items`, the page, and `page.totalItems`, the number of rows that match the filter, so the list and its total come in one call.
* Every criterion whose name ends in `Like` is a SQL `LIKE` pattern, with `%` for any characters, `_` for one character and `\` as the escape character; you supply the wildcards. Unlike some `Like` parameters of the existing API, it ignores letter case.
* Rows with equal sort values keep a stable order across pages, because the endpoint appends a unique key to your sort. `limit` is 50 if you omit it; if the engine configures a maximum number of query results, a larger `limit` of an authenticated user is rejected, as in the existing API (see [Query Maximum Results Limit Exceptions](#query-maximum-results-limit-exceptions)).
* Errors have the format of the existing API, see [Error Handling](#error-handling).
* A read returns, and counts, only what the user may read, under the same permissions as the corresponding lists of the existing API.


## Engine information

**Unreleased.** Use `GET /v2/info` to read the default engine or `GET /engine/{name}/v2/info` to select another engine. Send no request body. The response is a single JSON object with `Cache-Control: no-store`.

Access is the same on both routes and depends on two separate checks:

* **HTTP authentication** identifies the user. The deployment must provide it, for example by enabling the [authentication filter]({{< ref "/reference/rest/overview/authentication.md" >}}). Enabling engine authorization does not turn it on. If engine authorization is enabled and the request has no authenticated user, the response is `401 Unauthorized`.
* **Engine permission.** If engine authorization is enabled, the authenticated user must be an administrator or have `READ` on `SYSTEM`. Otherwise the response is `403 Forbidden`.

With engine authorization disabled, neither check applies: anyone who can reach the endpoint can read the configuration and host details.

Example response (excerpt):

```json
{
  "build": {"product": "EximeeBPMS"},
  "runtime": {"engineName": "default"},
  "history": {"events": {"INCIDENT_CREATE": false}},
  "configuration": {"queryMaxResultsLimit": 100}
}
```

All fields are optional. A missing value means unknown. Keep explicit values such as `false`, zero and empty lists.

* `build` identifies the engine artifact. Use the build time and commit to distinguish builds of the same version.
* `runtime` describes the responding node, its clock and time zone, Java runtime, application server and database. `schemaVersion` is the version at the highest numeric schema log ID. A log entry alone does not confirm that a migration completed.
* `history` reports the effective level, exclusions, retention and cleanup settings. In the example, the level disables incident creation events. Check individual event flags even for custom levels. A value of `true` means the level generally produces that event. Exclusions and retention can still leave a history query empty.
* `configuration` includes permissions, query limits, retries, serialization, DMN, metrics and job executor settings. In the example, request pages of at most 100 results. A limit of `2147483647` means unlimited. Under `jobExecutor`, `active` reports whether the job executor runs on this node now, and `deploymentAware` indicates whether acquisition depends on registered deployments. `activate` is the engine's own `jobExecutorActivate` flag and does not tell whether the executor starts: the Spring Boot starter, also used by EximeeBPMS Run, sets it to `false` and starts the executor itself unless `eximeebpms.bpm.job-execution.enabled` is `false`. There, `activate: false` with `active: true` is normal.

# Error Handling

For every method this documentation gives possible HTTP status codes. The error explanations do not cover all possible error causes that may arise when the request is served, for example, most of the requests will not work properly if there are problems with database access. Any of these undocumented errors will be translated to a HTTP 500 error.

All errors also provide a JSON response body of the form:

```json
  {
    "type" : "SomeExceptionClass",
    "message" : "a detailed message",
    "code" : 10000
  }
```

## Authorization Exceptions

If an already authenticated user interacts with a resource in an unauthorized way, the status code of the response will be set to `403 Forbidden`. Details about the unauthorized interaction are provided in the response body.

#### Type

`AuthorizationException`

#### Response Body

```json
{"type" : "AuthorizationException",
 "message" : "The user with id 'jonny' does not have 'DELETE' permission on resource 'Mary' of type 'User'.",
 "code" : 0,
 "userId" : "jonny",
 "permissionName" : "DELETE",
 "resourceName" : "User",
 "resourceId" : "Mary"}
```

## Migration Validation Exceptions

If a migration plan from one process definition version to another is not
valid, a migration exception is thrown. It can be a *migration plan validation
exception* where the plan itself is not valid, e.g., it contains an invalid
instruction. Or it can be a *migrating process instance validation exception* when a
migration plan cannot be applied to a specific process instance, e.g., an active
activity was not mapped by the migration plan.

### Migration Plan Validation Exceptions

#### Type

`MigrationPlanValidationException`

#### Response Body

A JSON object with the following properties:

<table class="table table-striped">
  <tr>
    <th>Name</th>
    <th>Type</th>
    <th>Description</th>
  </tr>
  <tr>
    <td>type</td>
    <td>String</td>
    <td>The type of exception, here <code>MigrationPlanValidationException</code>.</td>
  </tr>
  <tr>
    <td>message</td>
    <td>String</td>
    <td>The error message.</td>
  </tr>
  <tr>
    <td>code</td>
    <td>Number</td>
    <td>
        The code allows your client application to identify the error in an automated fashion. 
        You can look up the meaning of all built-in codes and learn how to add custom codes in the 
        <a href="{{< ref "/user-guide/process-engine/error-handling.md#exception-codes" >}}">User Guide</a>.
    </td>
  </tr>
  <tr>
    <td>validationReport</td>
    <td>Object</td>
    <td>
      A JSON object containing details about all detected validation errors.
      Its properties are described below.
    </td>
  </tr>
</table>

Every validation report object contains the following properties:

<table class="table table-striped">
  <tr>
    <th>Name</th>
    <th>Type</th>
    <th>Description</th>
  </tr>
  <tr>
    <td>instructionReports</td>
    <td>Array</td>
    <td>
      A JSON array describing a single instruction validation report.
      Each report object consists of an <code>instruction</code> that is
      invalid and a <code>failures</code> array containing the validation
      messages for this instruction.
    </td>
  </tr>
</table>

#### Example

```json
{
  "type": "MigrationPlanValidationException",
  "message": "ENGINE-23001 Migration plan for process definition 'invoice:1:8aa1533c-23e5-11e6-abb7-f6aefe19b687' to 'invoice:2:8accd012-23e5-11e6-abb7-f6aefe19b687' is not valid:\n\t Migration instruction MigrationInstructionImpl{sourceActivityId='approveInvoice', targetActivityId='assignApprover', updateEventTrigger='false'} is not valid:\n\t\tActivities have incompatible types (UserTaskActivityBehavior is not compatible with DmnBusinessRuleTaskActivityBehavior)\n",
  "code" : 0,
  "validationReport": {
    "instructionReports": [
      {
        "instruction": {
          "sourceActivityIds": [
            "approveInvoice"
          ],
          "targetActivityIds": [
            "assignApprover"
          ],
          "updateEventTrigger": false
        },
        "failures": [
          "Activities have incompatible types (UserTaskActivityBehavior is not compatible with DmnBusinessRuleTaskActivityBehavior)"
        ]
      }
    ]
  }
}
```

### Migrating Process Instance Validation Exceptions

#### Type

`MigratingProcessInstanceValidationException`

#### Response Body

A JSON object with the following properties:

<table class="table table-striped">
  <tr>
    <th>Name</th>
    <th>Type</th>
    <th>Description</th>
  </tr>
  <tr>
    <td>type</td>
    <td>String</td>
    <td>The type of exception, here <code>MigratingProcessInstanceValidationException</code>.</td>
  </tr>
  <tr>
    <td>code</td>
    <td>Number</td>
    <td>
        The code allows your client application to identify the error in an automated fashion. 
        You can look up the meaning of all built-in codes and learn how to add custom codes in the 
        <a href="{{< ref "/user-guide/process-engine/error-handling.md#exception-codes" >}}">User Guide</a>.
    </td>
  </tr>
  <tr>
    <td>message</td>
    <td>String</td>
    <td>The error message.</td>
  </tr>
  <tr>
    <td>validationReport</td>
    <td>Object</td>
    <td>
      A JSON object containing details about all detected validation errors.
      Its properties are described below.
    </td>
  </tr>
</table>

Every validation report object contains the following properties:

<table class="table table-striped">
  <tr>
    <th>Name</th>
    <th>Type</th>
    <th>Description</th>
  </tr>
  <tr>
    <td>processInstanceId</td>
    <td>String</td>
    <td>The id of the process instance that cannot be migrated when following the migration plan.</td>
  </tr>
  <tr>
    <td>failures</td>
    <td>Array</td>
    <td>
      An array of general failure messages, which are not related to
      a specific activity or transition.
    </td>
  </tr>
  <tr>
    <td>activityInstanceValidationReports</td>
    <td>Array</td>
    <td>
      An array of JSON objects describing the single activity instance
      validation errors. Each activity instance validation report
      consists of a <code>migrationInstruction</code>, if the error is
      related to an existing migration instruction, the
      <code>activityInstanceId</code> and <code>sourceScopeId</code>
      of the activity which cannot be migrated and an array
      <code>failures</code>, which is a list of all validation error
      messages for this report.
    </td>
  </tr>
  <tr>
    <td>transitionInstanceValidationReports</td>
    <td>Array</td>
    <td>
      An array of JSON objects describing the single transition instance
      validation errors. Each transition instance validation report
      consists of a <code>migrationInstruction</code>, if the error is
      related to an existing migration instruction, the
      <code>transitionInstanceId</code> and <code>sourceScopeId</code>
      of the transition which cannot be migrated and an array
      <code>failures</code>, which is a list of all validation error
      messages for this report.
    </td>
  </tr>
</table>

#### Example

```json
{
  "type": "MigratingProcessInstanceValidationException",
  "message": "ENGINE-23004 Cannot migrate process instance '96dc383f-23eb-11e6-8e4a-f6aefe19b687':\n\tCannot migrate activity instance 'approveInvoice:f59925bc-23eb-11e6-8e4a-f6aefe19b687':\n\t\tThere is no migration instruction for this instance's activity\n\tCannot migrate transition instance 'f598897a-23eb-11e6-8e4a-f6aefe19b687':\n\t\tThere is no migration instruction for this instance's activity\n",
  "code": 0,
  "validationReport": {
    "processInstanceId": "96dc383f-23eb-11e6-8e4a-f6aefe19b687",
    "failures": [],
    "activityInstanceValidationReports": [
      {
        "migrationInstruction": null,
        "activityInstanceId": "approveInvoice:f59925bc-23eb-11e6-8e4a-f6aefe19b687",
        "sourceScopeId": "approveInvoice",
        "failures": [
          "There is no migration instruction for this instance's activity"
        ]
      }
    ],
    "transitionInstanceValidationReports": [
      {
        "migrationInstruction": null,
        "transitionInstanceId": "f598897a-23eb-11e6-8e4a-f6aefe19b687",
        "sourceScopeId": "ServiceTask_1",
        "failures": [
          "There is no migration instruction for this instance's activity"
        ]
      }
    ]
  }
}
```

## Parse Exceptions

If the process bpmn resource cannot be parsed during deployment, the deployment of it will fail and the status code of the response will be set to `400 Bad Request`. Details about the parsing problems are provided in the response body.

#### Type

`ParseException`

#### Response Body

```json
{
	"type": "ParseException",
	"message": "ENGINE-09005 Could not parse BPMN process. Errors: Exclusive Gateway 'ExclusiveGateway_1' has outgoing sequence flow 'SequenceFlow_0' without condition which is not the default flow.",
	"code" : 0,
	"details": {
		"invoice.bpmn": {
			"errors": [
				{
					"message": "Exclusive Gateway 'ExclusiveGateway_1' has outgoing sequence flow 'SequenceFlow_0' without condition which is not the default flow.",
					"line": 77,
					"column": 15,
					"mainBpmnElementId": "ExclusiveGateway_1",
					"bpmnElementIds": [
						"ExclusiveGateway_1",
						"SequenceFlow_0"
					]
				}
			],
			"warnings": [
				{
					"message": "It is not recommended to use a cancelling boundary timer event with a time cycle.",
					"line": 87,
					"column": 20,
					"mainBpmnElementId": "BoundaryEvent_1",
					"bpmnElementIds": [
						"BoundaryEvent_1"
					]
				}
			]
		}
	}
```

## Query Maximum Results Limit Exceptions

When the [maximum results limit of a query]({{< ref "/user-guide/process-engine/process-engine-api.md#query-maximum-results-limit">}})
is exceeded, an exception is thrown which results in an HTTP status code 400.

## Exception codes

Whenever an error occurs, the REST API exposes a property `"code"` with a numeric code as value in 
the response body of the failed request. Like this, your client application can handle the error in 
a reliable and automated fashion. The `type` property might be too coarse-grained, and the `message` 
property might change with newer versions. 

You can look up the meaning of all built-in codes and learn how to add custom codes in the 
[User Guide]({{< ref "/user-guide/process-engine/error-handling.md#exception-codes" >}}).

# Authentication

The REST API ships with an implementation of [HTTP Basic Authentication](http://en.wikipedia.org/wiki/Basic_access_authentication). By default it is switched off (in the rest-api web application and therefore also in the pre-built EximeeBPMS distributions). You can activate it by adding a servlet filter as described in the [Authentication]({{< ref "/reference/rest/overview/authentication.md" >}}) section.
