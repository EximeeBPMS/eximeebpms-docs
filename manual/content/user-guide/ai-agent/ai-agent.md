---
title: 'AI Agent'
description: "How the agent runs in an ad-hoc subprocess: inputs and local state, tool selection and completion, events and cancellation, limits and errors."
weight: 20
menu:
  main:
    identifier: 'ai-agent-worker'
    parent: 'ai-agent-and-connectors'
---

{{< note title="Enterprise Edition only" class="warning" >}}
The agent worker executes decision turns of Enterprise worker-driven ad-hoc
subprocesses. It is shipped separately from the engine in Enterprise Connectors.
{{< /note >}}

## Inputs and local state

The agent reads local variables of its ad-hoc subprocess instance. A variable
named `agentContext` or `provider` on the enclosing process is not implicitly
an input: map it explicitly if this agent should consume it. Names containing
dots, such as `limits.maxModelCalls`, bind nested input fields.

| Model input | Meaning | Default |
| --- | --- | --- |
| `provider` | Named `ref`, or inline provider settings | Required |
| `systemPrompt` | Instructions included with every model call | None |
| `userPrompt` | Message starting or continuing a conversation in a new subprocess instance | Required |
| `memory.storage` | Conversation store | `variable` |
| `memory.contextWindowSize` | Recent conversation window sent to the provider | Worker default, `20` |
| `limits.maxModelCalls` | Maximum model calls for this subprocess instance | Worker default, `10` |
| `events` | Policy for event results while calls run | `waitForToolCallResults` |
| `audit.contentLevel` | Lower the worker audit level for this agent | Worker setting |
| `response.format` | `text` or `json` | `text` |
| `response.schema` | JSON Schema as an object or JSON object text | None |
| `response.includeAssistantMessage` | Add `responseMessage` to `agent` | `false` |
| `response.includeAgentContext` | Add `context` to `agent` for an explicit conversation handoff | `false` |
| `retries`, `retryBackoff` | External-task execution attempts and delay | `3`, `PT30S` |

The engine supplies `adHocSubProcessElements` and `toolCallResults`; the worker
maintains `agentContext`. Do not author their internal state in a model.

## Tool selection and completion

The engine describes activatable activities and their `fromAi` parameters. The
worker builds schemas from them and offers the corresponding tools to the model.
For an MCP gateway it first discovers the server's tools. Requested arguments
are validated before execution. Tool flows are persisted engine executions;
return values leave each flow through the subprocess's configured collection.

With tool calls outstanding, the agent waits for their results rather than
inventing a result or ending the process. A final usable assistant response
sets `agent` and completes the subprocess. The result is an object containing
`responseText` or `responseJson`, optionally `responseMessage` and `context`.
Map the typed local value out:

```xml
<camunda:outputParameter name="answer">${execution.getVariableLocalTyped('agent')}</camunda:outputParameter>
```

For JSON responses the worker validates the result. OpenAI Responses receives
the schema natively; other provider paths receive it in the system prompt.
An empty answer or invalid JSON/schema result triggers a correction within the
model-call limit. This is distinct from retrying a failed external task.

## Events and cancellation

A non-interrupting event can contribute new information while tools run. The
`events` policy controls whether the agent waits for tool results or requests
cancellation. [Events and Cancellation]({{< ref "/user-guide/ai-agent/events-and-cancellation.md" >}})
explains both policies, process modification, MCP discovery and external effects.

## Process instance migration

Since Connectors 1.3.0, a running agent can be migrated to another version of
its process together with its ad-hoc subprocess, as the
[ad-hoc subprocess reference]({{< ref "/reference/bpmn20/subprocesses/ad-hoc-subprocess.md#process-instance-migration" >}})
describes for the engine. The run goes on in the same ad-hoc subprocess instance
and conversation: tool calls in progress finish in the target version, their
results reach the model, and none is answered as cancelled.

* From its next model call, the agent offers the tools the target version adds
  and uses the target's definition of a changed tool (name, documentation,
  `fromAi()` parameters).
* A tool the conversation knows that the target no longer has, or an MCP client
  element the target adds or removes, raises an incident before any model call:
  the agent discovers MCP tools only when its run starts. Retrying fails the
  same way. Migrate the instance to a version that keeps them, or start the
  ad-hoc subprocess anew by process instance modification.
* The agent knows an MCP client element by its id only. Do not point an element
  with the same id at another MCP server in the target version, and do not
  reuse the id of a tool for an MCP client element or the other way round: the
  agent cannot tell. A tool call it makes while the migration commits goes to
  the target's element as it was made, and with another server under the same
  id, so does every later call of the tools the old server listed. Give such an
  element a new id, which raises the incident above.
* An agent whose run started before Connectors 1.3.0 did not record its MCP
  client elements. For such a run, the agent detects a removed MCP client
  element only while it still waits for that element's tool list or when the
  server listed tools, and does not detect an added one: the target's new MCP
  tools are not offered to that run.
* A migration does not evaluate inputs again: the agent keeps the system
  prompt, provider, limits and other inputs its ad-hoc subprocess instance
  received. To change one for a running agent, set that local variable of the
  ad-hoc subprocess instance (for example `systemPrompt`) through the API; the
  next turn reads it.
* With JDBC memory or audit enabled, a result kept after an engine completion
  error is delivered after the migration without another model call, as long
  as the target still fits it: every element it activates is in the target as
  the same kind (tool or MCP client), every tool its conversation knows is
  still there, and no MCP client element was added or removed since it was
  generated. Otherwise the agent runs the turn again, or
  raises the incident above when the run cannot go on. When the process model caused the
  error, for example an answer too long for the next activity, deploy a
  corrected version, migrate the instance and retry the incident.
* A migration that commits while the worker completes the turn, reports a
  failure or extends a lock conflicts with it; the worker sends it again, as
  [completion conflicts]({{< ref "/user-guide/ai-agent/running-the-connectors.md#completion-conflicts" >}})
  describes.

## Limits, errors and operations

`maxModelCalls` bounds logical calls recorded in this agent instance's state.
It is not a strict request/spending ceiling: failed or replaced attempts can
incur extra billable calls. Since Connectors 1.3.0, an engine completion error
raises an incident. With JDBC memory or audit enabled, the generated result is
kept and reused for the same task and unchanged inputs, including after a worker
restart, without another model call. Worker audit/provider records are the cost-reconciliation source.
Exceeding the recorded limit raises an incident; increase it and resolve/retry
deliberately. A timeout,
provider rate limit or provider server failure can consume external-task retries.
Invalid input, rejected credentials, a denied destination, refusal/filtered
content and an unusable response at the limit require correction rather than
blind retries. Keep provider/HTTP timeouts within deployment shutdown budgets.

Incident diagnostics omit prompts and answers. Content logging and content
audit are separate opt-ins that can contain personal data. Read
[Observability and Model Usage]({{< ref "/user-guide/ai-agent/observability.md" >}})
for token usage and worker-side model metrics, and
[JDBC Storage and Administration]({{< ref "/user-guide/ai-agent/jdbc-storage.md" >}})
for retention and erasure. Engine turn
history, business events and usage are distinct from that worker-side audit.
