---
title: "MCP server"
description: "Connect an MCP client to the engine REST API in EximeeBPMS Run or a Spring Boot servlet application."
weight: 51
menu:
  main:
    identifier: "user-guide-mcp-server"
    parent: "user-guide"
---

{{< note title="Enterprise Edition only" class="warning" >}}
Use Java 21 or later with an Enterprise Run distribution or Spring Boot starter that includes MCP.
{{< /note >}}

The Model Context Protocol (MCP) server lets an AI agent inspect and operate the process engine over Streamable HTTP.
It is disabled by default. Start with `/mcp`, which groups REST operations into 75 tools in Enterprise.
Both MCP protocol generations use the same URL. Add your servlet context path before `/mcp` if you have one.

The `/mcp` endpoint itself does not authenticate: `initialize` and `tools/list` answer anonymous callers, so restrict
network access to it. A tool calls the engine REST API with the caller's `Authorization` header. The REST API authenticates the user and
the engine checks permissions. Use a dedicated account with the fewest permissions needed. Require human approval for
writes and destructive operations in your client. Tool annotations help clients identify these operations but do not
enforce access control. Treat process data returned to the agent as untrusted input.

## Start in Run

1. Before the first start, set `eximeebpms.bpm.admin-user.password` to a unique password for the `demo`
   administrator. On an existing database change the account
   password in Admin or your identity provider. Changing the bootstrap password alone does not update an existing user.
2. Merge these settings into the active [Run configuration]({{< ref "/user-guide/eximeebpms-bpm-run.md" >}}).
   Keep a single `eximeebpms.bpm` section.

   ```yaml
   eximeebpms.bpm:
     run:
       auth:
         enabled: true
     authorization:
       enabled: true
   ```

3. Configure [HTTPS]({{< ref "/user-guide/eximeebpms-bpm-run.md#https" >}}) with a certificate trusted by
   your client. Use the certificate's hostname and the configured HTTPS port in the client URL.
4. Run `./start.sh --mcp` or `start.bat --mcp`. This includes the REST API. Add `--webapps` if you also need
   Cockpit, Tasklist or Admin. Check the startup log for `STARTER-MCP001` and the endpoint path. The message says whether the
   REST API authentication and the engine authorization were detected or could not be verified; with a Run that
   started, both were detected.

### If Run refuses to start

Run stops the entire application if it cannot verify protection. Correct the reported condition or omit `--mcp`.

| Code | What to check |
| --- | --- |
| `RUN-CR005` | Set both `eximeebpms.bpm.run.auth.enabled` and `eximeebpms.bpm.authorization.enabled` to `true`. Remove any override of `eximeebpms.bpm.mcp.rest.base-url` so tools use this Run's REST API. |
| `RUN-CR006` | Register Jersey as a servlet. A Jersey filter can handle requests before authentication. |
| `RUN-CR007` | Remove `eximeebpms.cfg.xml` and `activiti-context.xml` from the classpath. These files can create engines after the startup check. |
| `RUN-CR008` | Enable authorization in every engine. Check whether a plugin turns it off. |

**For isolated development only**, `eximeebpms.bpm.run.mcp.allow-unauthenticated=true` skips all these checks
on any network interface and logs `RUN-CR004` at each MCP startup. It does not configure authentication or restrict
access to localhost. Without authentication anyone who can reach the port may administer the engine. Without
authorization any authenticated user may act without permission checks. With a remote target you rely on that
target's protection. Remove the override to restore the checks.

## Start in Spring Boot

Add the following dependency to a servlet application. Set `eximeebpms.version` to the same Enterprise release
as your other starters. The MCP starter includes the [REST starter]({{< ref "/user-guide/spring-boot-integration/rest-api.md" >}}).

```xml
<dependency>
  <groupId>org.eximeebpms.bpm.springboot</groupId>
  <artifactId>eximeebpms-bpm-spring-boot-starter-mcp</artifactId>
  <version>${eximeebpms.version}</version>
</dependency>
```

Secure `engine-rest` with an authentication filter, enable engine authorization and then set
`eximeebpms.bpm.mcp.enabled=true`. The starter logs `STARTER-MCP002` and continues if it cannot confirm either
protection. Your application is responsible for both. Check that a call without credentials fails and a restricted
account cannot perform a forbidden operation. A successful tool listing alone does not test REST access.

## Connect a client

Choose Streamable HTTP and configure a static header on **every request**. The following settings assume a TLS
endpoint and Run's HTTP Basic authentication. Substitute your host and supply the encoded credentials through your
client's secret store.

```http
POST https://bpms.example.org/mcp HTTP/1.1
Authorization: Basic <base64 of username:password>
```

Base64 is reversible. Use HTTPS and keep the header out of shared configuration and logs. A web application login
does not supply REST credentials. Run does not accept an OAuth bearer token for this integration.

Clients without an `Origin` header can connect by default. Both endpoints reject malformed or unlisted origins
with HTTP 403. If a client sends an origin, list the trusted scheme, host and port in
`eximeebpms.bpm.mcp.allowed-origins` (empty by default), for example `https://agent.example.org`.
Run's REST CORS settings do not apply to MCP.

## Choose a tool

Use `tools/list` to read each tool's description, annotations and `inputSchema`. The schema lists argument names,
types, defaults and conditions. Use the optional `engine` argument for a named engine. Omit it for the default engine.
To list engines call `get_engine_info` with `{"action":"getProcessEngineNames"}`.

| Group | Example tools |
| --- | --- |
| Engine and metrics | `get_engine_info`, `get_current_user`, `get_metrics` |
| Deployments | `search_deployments`, `deploy_resources`, `delete_deployment` |
| Process and decision definitions | `search_process_definitions`, `get_diagram`, `evaluate_decision` |
| Instances, variables and migration | `search_process_instances`, `start_process_instance`, `set_variables`, `execute_migration` |
| User tasks | `search_tasks`, `assign_task`, `complete_task` |
| External tasks, incidents and jobs | `search_external_tasks`, `search_incidents`, `set_retries` |
| Batches | `search_batches`, `set_batch_suspension` |
| History and audit | `search_user_operation_log`, `get_history_reports`, `delete_history` |
| Identity, permissions and script security | `search_identity`, `search_authorizations`, `get_script_security` |

To find ended instances of the invoice process, select `search_process_instances` in your MCP client
and supply these arguments. The client handles the protocol headers and request format.

```json
{
  "processDefinitionKey": "invoice",
  "history": true,
  "finished": true
}
```

By default the search reads current instances from runtime. **History includes both running and ended instances**
because recording begins during execution. With `history=true` the search reads just history, subject to recording
and retention. Omit `finished` to see both or use `unfinished=true` for ongoing instances. Use `businessKey` in runtime
and `processInstanceBusinessKey` in history. For a count add `countOnly=true` and omit paging and sorting.
For one historic record pass just `id` and `history=true`. For another page pass the returned `nextFirstResult` as `firstResult`.

### Full REST profile

In Run or the starter, set `eximeebpms.bpm.mcp.full-profile.enabled=true` alongside MCP to add `/mcp/full`.
Use a client with deferred tool loading or tool search. The full catalog has hundreds of tools, one per OpenAPI
operation, including destructive operations. Each tool uses its `operationId`, for example `getProcessInstances`.
Pass path and query parameters at the top level and JSON request data in `body`. Use comma-separated text for
query parameters that specify it. Follow the individual schema for arrays and uploads. The same REST permissions apply.

## Limits and REST target

All settings below use the prefix `eximeebpms.bpm.mcp.` and apply to both profiles.

| Setting | Default | Effect |
| --- | --- | --- |
| `limits.default-max-results` | 20 | Page size when omitted |
| `limits.max-results` | 200 | Larger pages are capped. A lower engine query limit takes precedence. |
| `limits.max-binary-size` | 1 MB | Maximum binary content sent or received |
| `limits.max-response-size` | 4 MB | Larger non-binary REST responses fail the call |
| `limits.max-in-flight-calls` | 16 | Excess calls are rejected immediately |
| `rest.connect-timeout` | 10s | Time to connect to REST |
| `rest.timeout` | 60s | REST call timeout |
| `rest.base-url` | Local REST API | Override only for a trusted engine, for example `https://engine.example.org/engine-rest`. Run accepts it only together with `allow-unauthenticated=true`, otherwise it refuses to start with `RUN-CR005` |

A remote REST target receives the caller's credentials. HTTPS is required except on loopback. The target is fixed
at startup. The server does not retry calls automatically. After a timeout check the engine state before repeating a write.

## Logging

Use the category `org.eximeebpms.bpm.spring.boot.starter.mcp`. The codes below share the prefix `STARTER-MCP`.

| Code | Level | Meaning |
| --- | --- | --- |
| `001` | INFO | Endpoint paths, tool counts, port, REST target and protection status |
| `002` | WARN | REST authentication or engine authorization could not be confirmed |
| `003` | DEBUG | Tool name, outcome and duration |
| `004`, `005` | WARN | Unexpected tool or request failure and exception type |
| `006` | DEBUG | REST method, path template, status and duration |
| `007` | DEBUG | Local REST URL |
| `008` | DEBUG | Reason for rejecting a malformed request |
| `009` | Startup failure | A category still logs more detail than allowed. Check the category named in the message. |
| `010` | Startup failure | Spring Boot cannot read or set logging levels. Keep its logging system enabled. |

With MCP enabled, startup restricts MCP SDK, Apache HTTP client, REST exception and JSON schema validator logging
across the application to INFO or less detail, including explicit child logger settings.
`io.modelcontextprotocol.server.McpStatelessAsyncServer` is limited to WARN or less detail.
Later changes through Actuator, JMX or a Logback configuration reload can expose request data.

The REST API logs a failed tool call like any other failed REST request. Even WARN messages can quote request data.
Restrict access to logs and review retention before connecting clients.
