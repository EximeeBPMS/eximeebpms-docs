---
title: 'Secure Model Access'
description: "Keep an AI agent's model calls under your control: one model gateway, no provider keys on the worker, TLS with a private CA, restricted network access and known handling of personal data."
weight: 15
menu:
  main:
    identifier: 'ai-agent-secure-model-access'
    parent: 'ai-agent-worker'
---

{{< note title="Enterprise Edition only" class="warning" >}}
This page needs the first Enterprise Connectors release after `1.2.0-ee`. Earlier
releases do not have model allowlists, the inline-provider restriction or the
catalog for modelers.
{{< /note >}}

By default the worker calls the model vendor directly and an element can bring its
own provider and key. An organization usually wants one controlled way out instead:
a model gateway that holds the vendor keys, sets budgets and logs usage. This page
shows how to make that gateway the only way.

```
Process ──> Engine <── Worker ──> Model gateway ──> Model on own servers
                                                └─> Approved vendor
```

Only the worker calls the gateway. The engine and the browser of a person who models
a process never do.

## Point the worker at the gateway

Use a named provider with an `endpoint`. The gateway must implement the API of the
provider type you choose, including tool calls: the Messages API for `anthropic`,
the Responses or Chat Completions API for `openai`. The example uses a gateway such
as LiteLLM with the Messages API:

```yaml
eximeebpms:
  connectors:
    http:
      network-policy:
        allow:
          - host: models.example.internal
    aiagent:
      inline-providers:
        enabled: false
      providers:
        company:
          label: Company model
          type: anthropic
          endpoint: https://models.example.internal
          model: company-model
          models:
            - company-model
```

Set the key outside this file, in the variable
`EXIMEEBPMS_CONNECTORS_AIAGENT_PROVIDERS_COMPANY_APIKEY`.

- `allow` is needed because the worker calls only public addresses by default. Name
  the host, not its network: the entry also admits the host for the REST connector
  and remote MCP clients.
- `inline-providers.enabled=false` refuses an element that brings its own provider,
  address or key.
- `models` refuses any other model, even if the gateway offers it.

A gateway is not a separately supported provider type. Before you rely on one, test
your model through it with the released worker: several turns with tool calls, an
answer in the required JSON format, reported token usage, a rejected key and an
exceeded limit. A model can answer single questions well and still call tools
unreliably.

## Give the worker a limited key

- Keep vendor keys in the gateway only.
- Issue a separate gateway key for each environment, with a budget and a list of
  models. Do not use a person's key.
- Store it in your secret manager and rotate it there. The worker reads it at startup,
  so restart the worker after a change.
- Set it on the provider as above, not as `EXIMEEBPMS_CONNECTORS_SECRETS_<NAME>`.
  Every process on the engine can use the latter as `{{secrets.NAME}}`.

## Close the direct route in the network too

Configuration protects against an element that names another provider. A network rule
also protects against a mistake in the configuration. Allow the worker to reach only:

| Destination | Why |
| --- | --- |
| DNS | Name resolution |
| The engine's REST API | Fetching and completing tasks |
| The model gateway | Model calls |
| The worker's database | Only with JDBC memory or audit |
| Named hosts of REST and MCP tools | Only those your processes use |
| The identity provider: issuer and signing keys | Only if the worker accepts OIDC tokens for its management endpoints |

Allow incoming connections only from your monitoring and from the modeler's back end,
if it reads the [catalog]({{< ref "/user-guide/ai-agent/providers.md#the-catalog-for-modelers" >}}).
In Kubernetes, use a `NetworkPolicy` and check that your network plug-in enforces it.
Do not publish the worker's port outside the cluster.

## Encrypt every connection that carries a credential

A network rule limits who can connect. It does not encrypt anything.

| Connection | What it carries |
| --- | --- |
| Worker to gateway | The gateway key, prompts, tool results |
| Worker to engine | The worker's engine account, process variables |
| Modeler's back end to worker | A technical account's password or a user's token |

Use HTTPS or a service mesh with mutual TLS on all three. If a private authority
issued the gateway's certificate, make the worker trust it with a
[`ssl-bundle`]({{< ref "/reference/ai-agent-and-connectors/configuration.md#http-transport" >}})
or with the trust store of its Java runtime. The bundle replaces the runtime's trust,
so it must also contain the public authorities if REST or MCP tools call public hosts.
Never switch certificate checks off.

## Decide who can deploy processes

A person who can deploy a process to the engine can have the worker run it. That
process can use every `{{secrets.NAME}}` of the worker and send data to every host the
worker may reach. Therefore:

- turn on [authentication of the engine's REST API]({{< ref "/user-guide/security.md" >}})
  and restrict deployment;
- give the worker only the secrets its processes need, with the least privileges;
- run a separate worker for each engine, so that environments share no secrets.

Give the `catalog` role to its own group rather than to the engine's administrators.
Set `eximeebpms.connectors.management.catalog.secrets.enabled=false` if people who model
processes do not need the names of secrets.

## Know where personal data goes

A prompt contains the process data that you map into it, the results of tools, and
earlier turns of the conversation. Settle these points before you use real data:

| Place | What to decide |
| --- | --- |
| BPMN mapping | Pass only the fields the agent needs. Prefer an identifier to a full record |
| Gateway | Whether it logs prompts and answers, for how long, and who can read them |
| Vendor or own model | Region, retention, and whether data can be used for training |
| Worker database: audit | Retention. History rows hold prompts and answers at `content-level: content`, not at `metadata` |
| Worker database: saved answers | With JDBC memory or audit on, an answer whose delivery is not confirmed is stored in full, also at `metadata`, until retention or erasure removes it |
| Engine variables and history | With the default `variable` memory, the conversation is kept in process variables |

See [Memory and Audit]({{< ref "/user-guide/ai-agent/memory-and-audit.md" >}}) for the
choice of storage and [JDBC Storage and Administration]({{< ref "/user-guide/ai-agent/jdbc-storage.md" >}})
for retention and erasure.

## Checklist

1. An agent completes a process with a tool call through the gateway.
2. An element with its own provider settings raises an incident.
3. An element that names a model outside the allowlist raises an incident.
4. From the worker's container, a connection to a vendor's address fails.
5. The catalog refuses a request without a login and a user without the role, and
   answers a user with it. With OIDC, check this with a real token.
6. The gateway shows the calls under the key of this environment.
7. The gateway's log and the worker's audit hold only the data you decided to keep.
