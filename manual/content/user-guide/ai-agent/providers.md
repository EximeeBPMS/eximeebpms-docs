---
title: 'Model Providers'
weight: 10
menu:
  main:
    identifier: 'ai-agent-providers'
    parent: 'ai-agent-worker'
---

{{< note title="Enterprise Edition only" class="warning" >}}
Enterprise Connectors includes direct OpenAI and Anthropic providers. Azure
OpenAI, AWS Bedrock and arbitrary OpenAI-compatible gateways are not delivered
provider types. A custom implementation can use the provider SPI. A gateway that
implements the OpenAI or Anthropic API can be set as the `endpoint` of a named
provider; test it as described in
[Secure Model Access]({{< ref "/user-guide/ai-agent/secure-model-access.md" >}}).
{{< /note >}}

## Named providers

Configure providers on the worker and refer to one with the BPMN input
`provider.ref`. This keeps credentials and transport settings in worker configuration. Each
element may optionally select a model:

```yaml
eximeebpms:
  connectors:
    aiagent:
      providers:
        default:
          type: openai
          model: ${AI_MODEL}
          api-key: ${AI_API_KEY}
          api: responses
          timeout: 2m
        reviewer:
          type: anthropic
          model: ${REVIEW_MODEL}
          api-key: ${REVIEW_API_KEY}
          max-tokens: 4096
```

```xml
<camunda:inputParameter name="provider.ref">default</camunda:inputParameter>
```

The type and model must be supported by the configured account. The worker does
not download model weights or select an alternative vendor automatically.

To override the configured default, add `provider.model` alongside `provider.ref`.
The worker keeps the configured endpoint, credentials and request options.

```xml
<camunda:inputParameter name="provider.ref">default</camunda:inputParameter>
<camunda:inputParameter name="provider.model">gpt-5.1</camunda:inputParameter>
```

The operator can set `providers.default.models` to an allowlist such as
`["gpt-5.1", "gpt-5*-mini"]`. Names are case-sensitive. `*` matches any
sequence of characters, including `/`. The default `["*"]` permits every
model. The configured default model must match the allowlist. Otherwise the
worker warns at startup and elements using that provider raise an incident.
An override outside the allowlist also raises an incident without retries.

The configured provider name appears as `providerRef` in model-call audit
records and metrics. Inline connections use a null audit reference and the
metric tag value `inline`. That name is reserved for inline connections and
cannot name a configured provider. JDBC schema V3 adds nullable `PROVIDER_REF_`
columns to the instance and history tables. Apply the new migration before
starting an upgraded worker when automatic schema updates are disabled.

## The catalog for modelers

A modeler can offer these as choices instead of typed text: the configured providers, the models
of a provider, the MCP clients and their tools, the memory stores and the names of the secrets. The
worker reads them from its own configuration and from the providers; it never returns an
endpoint, an API key, a header or a secret's value. The Actuator endpoint `aiagentcatalog` is off
until `management.endpoint.aiagentcatalog.access=read-only` is set and `aiagentcatalog` is exposed;
the bundle answers it only to a user with the `catalog` role (see
[JDBC Storage and Administration]({{< ref "/user-guide/ai-agent/jdbc-storage.md" >}}) for the
roles, HTTP Basic and OIDC). A modeler whose browser page calls the worker directly also needs
`management.endpoints.web.cors.*` for its origin; one whose back end forwards the requests does
not. An application that embeds the Spring Boot
starter instead of the bundle brings its own security: the starter adds none, and the enabled
endpoint would show the provider names, MCP clients and secret names to anyone who can reach it.

The exposure setting is one list, so name every endpoint you use in it. With the agent data
endpoint as well:

```properties
management.endpoint.aiagentcatalog.access=read-only
management.endpoint.aiagentdata.access=unrestricted
management.endpoints.web.exposure.include=health,info,prometheus,aiagentdata,aiagentcatalog
```

The catalog describes the worker that answers. Give all workers that serve the same topic the same
providers, allowlists, MCP clients, memory stores and secrets; otherwise a choice offered by one
worker can fail on another.

| Request | Answer |
| --- | --- |
| `GET /actuator/aiagentcatalog` | The provider types, the configured providers (name, `label`, type, default model, whether usable and why not), whether inline settings are allowed, the MCP clients, the memory stores |
| `GET /actuator/aiagentcatalog/providers/<name>` | The models of the provider, a page of them: `purpose=agent` (default) leaves out models known not to call tools, `purpose=task` does not; `q` filters, `offset` and `limit` (50, at most 200) page |
| `GET /actuator/aiagentcatalog/mcp-clients/<id>/tools` | The tool names and descriptions of an HTTP or SSE MCP client; a stdio client is not opened and answers `unsupported` |
| `GET /actuator/aiagentcatalog/secrets` | The names of the secrets, and whether the list is complete |

The models are the provider's own list, cut to the provider's `models` allowlist; OpenAI's own
list is cut to its chat models. The list is kept for `model-catalog.ttl` (one hour), and a failure
for 30 seconds. A provider that cannot be asked answers `unavailable` with the reason, and the
exact entries of its allowlist are still offered. A custom provider type lists models by
overriding both `ChatModelProvider#listsModels` (returning `true`) and `listModels`, which says why it
cannot with a `ModelListingException`; otherwise its answer is `unsupported`, and any other exception
is shown as a fixed text. The text of a `ModelListingException` is shown to the analyst, so keep
addresses and credentials out of it. Built-in providers have a six-second listing budget, and a request waits at most 3
seconds for another request's listing of the same provider. The worker sets no time limit on a custom
provider: its `listModels` must bound its own calls.
MCP discovery reports an unavailable list if it exceeds 1000 tools or 131072
UTF-16 code units of names and descriptions across all pages.

The names of the secrets are those the worker's secret providers list. The environment provider lists
`eximeebpms.connectors.secrets.NAME` and `EXIMEEBPMS_CONNECTORS_SECRETS_NAME`, only valid
placeholder names that resolve. A custom `SecretProvider` lists its names by implementing `names()`;
the worker does not check them, so return only valid names that resolve. The answer says
`complete: false` when a provider does not implement `names()` or there is no secret provider, and a
modeler always lets the analyst type a name. Set `eximeebpms.connectors.management.catalog.secrets.enabled=false`
to not list the names at all.

To let elements name only a configured provider and a model, set
`eximeebpms.connectors.aiagent.inline-providers.enabled=false`. An element that still carries
inline provider settings then raises an incident without retries, naming the setting.

## Inline provider settings and secrets

An element may instead supply `provider.type`, `provider.model` and other
provider fields. Use a secret placeholder for `provider.apiKey`:

```xml
<camunda:inputParameter name="provider.type">openai</camunda:inputParameter>
<camunda:inputParameter name="provider.model">${modelName}</camunda:inputParameter>
<camunda:inputParameter name="provider.apiKey">{{secrets.AI_API_KEY}}</camunda:inputParameter>
```

Provide its value through `eximeebpms.connectors.secrets.AI_API_KEY` or
`EXIMEEBPMS_CONNECTORS_SECRETS_AI_API_KEY`. Secret names contain uppercase
letters, digits and underscores. A named provider uses its runtime configuration
as a whole; choose either a reference or an inline definition, rather than
depending on a mix of the two. Credentials are resolved in credential fields,
not by substituting secrets into prompts or tool descriptions.

## Options and limits

| Field | Meaning |
| --- | --- |
| `type`, `model`, `apiKey` | Required provider type, model identifier and credentials |
| `endpoint` | Optional base URL override; normal vendor endpoint otherwise |
| `api` | OpenAI `responses` (default) or `chatCompletions`; not an Anthropic setting |
| `temperature`, `topP` | OpenAI sampling controls; Anthropic rejects these settings |
| `maxTokens` | Answer-token bound; Anthropic defaults to `4096` when omitted |
| `timeout` | Whole model-call duration; default ten minutes, including response reading |
| `options` | Allowed vendor request-body options only, never transport or credentials |
| `promptCache` | Anthropic prompt caching: `none`, `5m` or `1h`; see [Prompt caching](#prompt-caching-anthropic) |

OpenAI Responses allows `reasoning`, `text`, `prompt_cache_key` and
`prompt_cache_retention`. Chat Completions allows `reasoning_effort`,
`response_format`, `prompt_cache_key` and `prompt_cache_retention`. Anthropic
allows `thinking`, `output_config` and `cache_control` (prefer `promptCache`,
below). Options still need to be
valid for the selected model; accepting an option name is not a promise that
every model supports it. Unsupported option names are rejected.

The Anthropic provider uses Messages API version `2026-10-21` and rejects
`temperature` and `topP`; remove those fields when migrating older provider
configuration. Its SDK version is listed in
[Dependencies and Compatibility]({{< ref "/reference/ai-agent-and-connectors/dependencies.md" >}}).

OpenAI Responses carries function-call ids and reasoning checkpoint data through
conversation memory. Anthropic carries its thinking/signature blocks. Treat
`agentContext` as worker-managed state; do not reconstruct it from the displayed
answer. JSON Schema output is native only on OpenAI Responses; the worker also
validates final responses and requests corrections within `maxModelCalls`.

## Prompt caching (Anthropic)

`promptCache` and the default caching are available from the first Enterprise
Connectors release after `1.2.0-ee`. Earlier releases reject a non-empty input
`provider.promptCache`, ignore the property `prompt-cache` and cache only with
`cache_control` in `options`.

Anthropic can cache the start of a request and charge much less for reading it
again than for sending it uncached. An agent sends the same tool definitions and
system prompt with every model call, so a long system prompt is the part worth
caching. The Anthropic provider marks them for the cache by default on
Anthropic's own API; set `promptCache` to change it:

| `promptCache` | Effect |
| --- | --- |
| not set | `5m` when the provider has no `endpoint`; no cache marks with a custom `endpoint` or with `cache_control` in `options` |
| `none` | No cache marks |
| `5m` | Cache entries live 5 minutes after their last use |
| `1h` | Cache entries live 1 hour after their last use |

```yaml
eximeebpms:
  connectors:
    aiagent:
      providers:
        reviewer:
          type: anthropic
          model: ${REVIEW_MODEL}
          api-key: ${REVIEW_API_KEY}
          prompt-cache: 1h
```

Inline, the input is `provider.promptCache`; the AI agent and AI task templates
offer it as **Prompt caching**. With a lifetime set, the provider marks the tool
definitions and the system prompt. While the agent's context window
(`memory.contextWindowSize`) still holds the whole conversation, it also marks
the conversation, so that the next call can read it from the cache as well.
Once the window leaves older messages out, the start of the conversation
usually changes with every call, so the conversation is no longer marked and
only the tools and the system prompt can be read from the cache. The AI task
marks its system prompt only.

The marks make caching possible; whether a call reads from the cache is shown
by its token counts. A call reads only a cache entry that is still alive and
matches its model, tools and system prompt exactly; otherwise it writes a new
entry, if its prefix is long enough. So after the lifetime expired, or after the
tools, the system prompt or the model changed, a call usually reads nothing and
writes again. Changed thinking settings make at least the conversation miss,
on some models the whole prefix. Calls sent at the same moment, such as the
first calls of several process instances, may all write.

What it costs and saves:

- The first call with a new prefix writes it: 1.25 times the input price for
  the cached part with `5m`, 2 times with `1h`. Calls within the lifetime that
  read it pay the model's cache-read price, a fraction of the input price.
- A prefix shorter than the model's minimum (for example 512 tokens for Claude
  Opus 5.5, more for some other models; see Anthropic's prompt caching
  documentation) is not cached, without an error.
- A cache entry serves only requests with the same model, tools and system
  prompt. Prompts that differ per process instance (variables in the system
  prompt) are cached per instance only.
- Caches belong to an Anthropic workspace; nothing is shared across workspaces.
- Choose `1h` for agents whose model calls are usually more than 5 minutes
  but less than an hour apart, for example agents that wait for people
  between turns; with `5m` such a call usually writes the prefix again, unless
  another call with the same prefix used it in the meantime.
- Choose `1h` when AI task executions with the same system prompt are more
  than 5 minutes but less than an hour apart.

A custom `endpoint` (a gateway or a proxy to another platform) gets no cache
marks unless `promptCache` is set, because some of them reject the field. Set
`promptCache` once the endpoint is known to accept what the element sends.
An AI task sends Anthropic's `cache_control` only on the non-blank system
prompt sent in the request, which can be generated from `response.schema`.
An agent also sends it at the top level of the request while its context
window leaves no message out, typically on its first call; an endpoint that
rejects the top-level field fails the calls that carry it.
Setting both `promptCache` and `cache_control` in `options` is an invalid
configuration; `cache_control` in `options` alone works as before
and replaces the provider's own marks.

Cache reads and writes appear in the audit and the token metrics (see
[Observability]({{< ref "/user-guide/ai-agent/observability.md" >}})).

## Network and failure behavior

Provider endpoints pass the same network policy, proxy and SSL-bundle settings
as REST destinations. Non-public destinations require an explicit allow entry;
an endpoint override does not bypass that rule. Vendor SDK retries and redirects
are disabled, so external-task retry policy controls attempts. A proxy must also
enforce destination policy at the proxy, where destination DNS is resolved.
An inline `provider.endpoint` must use HTTPS. An HTTP endpoint, such as the
local deterministic fixture, can be selected only in a named runtime provider.

Authentication failures, refusals, invalid inputs and token-limit truncation
require correction. Transient provider/network failures can be retried through
the external task runtime. A retry can generate a second billable model request
when the previous request's outcome is unknown. See
[AI Agent]({{< ref "/user-guide/ai-agent/ai-agent.md" >}}) for instance-level limits.

A rejected provider configuration of a built-in provider is reported without
the SDK's or parser's exception text, which can contain a token or an endpoint
carrying a secret. Startup warnings, incidents and catalog responses show the
same diagnostic: a known validation error names its setting, and anything else,
including an unsupported option name, gives a generic configuration error.
Check the named provider's configuration locally.

## Custom providers

Implement `ChatModelProvider` and register it as a Spring bean in an embedded
worker; its type identifies it in provider settings. The implementation must
preserve model-call/tool ids, usage semantics, lifecycle and error contracts.
Use a custom worker image/application containing the implementation. Adding an
SPI bean does not add that provider to the unmodified stock bundle.

## SDK and API compatibility

See [Connector Dependencies and Compatibility]({{< ref "/reference/ai-agent-and-connectors/dependencies.md" >}})
for the SDK versions in the documented worker baseline and planned upgrades.
The supported provider fields and APIs above remain the connector contract,
independently of which additional features a vendor SDK exposes.
