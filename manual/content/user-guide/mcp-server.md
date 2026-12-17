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
Use Java 21 or 25 with an Enterprise Run distribution or Spring Boot starter that includes MCP.
{{< /note >}}

The Model Context Protocol (MCP) server lets an AI agent inspect and operate the process engine over Streamable HTTP.
It is disabled by default. Start with `/mcp`, which groups REST operations into 75 tools in Enterprise.
Both MCP protocol generations use the same URL. Add your servlet context path before `/mcp` if you have one.

With REST authentication enabled in Run, send credentials on every MCP request. A tool calls the REST API
with the accepted credentials. The REST API authenticates the user and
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
   REST API authentication and the engine authorization were detected or could not be verified. When Run starts
   without `eximeebpms.bpm.run.mcp.allow-unauthenticated`, both were detected.

### Production configuration

Start with `./start.sh --mcp --production` or `start.bat --mcp --production`.
The supplied `production.yml` enables REST authentication and engine authorization and serves HTTPS on port 8443.
Replace its demonstration certificate with a certificate trusted by your client. On a new database, add
`eximeebpms.bpm.admin-user.id` and `eximeebpms.bpm.admin-user.password` to the active configuration to create the initial
administrator. Use a separate account for the agent. On existing databases use your configured identity provider
or an existing administrator to provision the account.

For containers, see [Docker]({{< ref "/installation/docker.md#mcp-in-enterprise-run" >}}) and [Helm]({{< ref "/installation/kubernetes.md#mcp-in-enterprise-run" >}}).

### If Run refuses to start

Run stops the entire application if it cannot verify protection. Correct the reported condition or omit `--mcp`.

| Code | What to check |
| --- | --- |
| `RUN-CR005` | Set both `eximeebpms.bpm.run.auth.enabled` and `eximeebpms.bpm.authorization.enabled` to `true`. Use local REST or review the remote forwarding rules below. |
| `RUN-CR006` | Remove `spring.jersey.type=filter`; Run registers Jersey as a servlet by default. A Jersey filter can handle requests before authentication. |
| `RUN-CR007` | Remove `eximeebpms.cfg.xml` and `activiti-context.xml` from the classpath. These files can create engines after the startup check. |
| `RUN-CR008` | Enable authorization in every engine. Check whether a plugin turns it off. |

**For isolated development only**, `eximeebpms.bpm.run.mcp.allow-unauthenticated=true` relaxes the MCP protection checks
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

The starter confirms REST authentication only for an enabled `ProcessEngineAuthenticationFilter` that is registered
through a `FilterRegistrationBean` and whose URL pattern covers the REST application path, for example `/engine-rest/*`,
or that has no pattern at all. With the REST resource server enabled, the filter must also accept bearer tokens.
This registration uses HTTP Basic authentication against the engine's users:

```java
import org.eximeebpms.bpm.engine.rest.security.auth.ProcessEngineAuthenticationFilter;
import org.springframework.boot.web.servlet.FilterRegistrationBean;
import org.springframework.context.annotation.Bean;

@Bean
public FilterRegistrationBean<ProcessEngineAuthenticationFilter> restAuthentication() {
  FilterRegistrationBean<ProcessEngineAuthenticationFilter> registration =
      new FilterRegistrationBean<>(new ProcessEngineAuthenticationFilter());
  registration.addUrlPatterns("/engine-rest/*");
  registration.addInitParameter("authentication-provider",
      "org.eximeebpms.bpm.engine.rest.security.auth.impl.HttpBasicAuthenticationProvider");
  return registration;
}
```

Use the pattern of your REST path if you changed `spring.jersey.application-path`.
If your own Spring Security rules or another filter protect the REST API instead, the starter cannot inspect them and logs
`STARTER-MCP002` on every start. That warning is then expected: verify the protection with the checks above.
When you set `eximeebpms.bpm.mcp.rest.base-url`, the starter always logs `STARTER-MCP002` because local
filters cannot confirm authentication at the remote REST API. Verify authentication and authorization on that target.
Enable engine authorization with `eximeebpms.bpm.authorization.enabled=true`.

## Authorization

To accept JWT access tokens in Run, start with `./start.sh --mcp --oauth2`. Merge the following
settings into the active configuration. Replace the sample URLs and audience and protect the bootstrap
account as described above. For an embedded application enable the [REST resource server]({{< ref "/user-guide/spring-boot-integration/spring-security.md#rest-access-tokens" >}})
and use the same MCP and issuer settings.

```yaml
eximeebpms.bpm:
  run.auth:
    enabled: true
    authentication: oauth2
  authorization.enabled: true
  oauth2.resource-server:
    user-claim: preferred_username
    required-claims: {typ: Bearer}
    required-scopes: [engine-rest]
  mcp.oauth2:
    resource-url: https://bpms.example.org/public
    scopes-supported: [engine-rest]
    required-scopes: [engine-rest]
spring.security.oauth2.resourceserver.jwt:
  issuer-uri: https://idp.example.org/realms/bpm
  audiences: [eximeebpms-rest]
```

Choose `basic,oauth2` to keep Basic clients. With authentication enabled, Run requires one Authorization header per request,
including initialization and tool listing. A Basic header passes the scheme check and the REST
API checks the password on a tool call. MCP validates a bearer token before dispatch and forwards
it to REST, which validates it again. Map both MCP URLs and REST to the same API audience.
A bearer token accepted here can also call REST directly. Use engine permissions to limit operations.

| Response | Client action |
| --- | --- |
| 401 without credentials | Read the Bearer challenge's `resource_metadata` URL. Mixed mode also offers Basic. |
| 401 `invalid_token` | Obtain a fresh access token for this issuer and audience. Check the user claim. |
| 403 `insufficient_scope` | Request the scopes in the challenge, then retry with the new token. |
| 403 before authentication | Check the allowed Origin list. |

These responses occur before any REST call. Under `eximeebpms.bpm.mcp.oauth2`, set
`scopes-supported` for discovery and the initial 401. Set `required-scopes` for enforcement and
the 403 challenge. Both lists default to empty. Include all REST required scopes in the MCP
required list or startup fails. Supply token values in both lists and omit `offline_access`. The optional `scope-challenge`
map translates them to request values. Basic credentials are exempt from scope checks.

### Discovery behind a proxy

Set `resource-url` to the public HTTPS base including any external prefix. Omit the endpoint suffix,
trailing slash, query string and fragment. HTTP is allowed on
loopback only. With the example above, a request to `https://bpms.example.org/public/mcp`
points to `https://bpms.example.org/.well-known/oauth-protected-resource/public/mcp`.
Check that the public JSON document names the exact endpoint as `resource`. The authorization
server defaults to the validation issuer. Override `authorization-server` only to publish a
different discovery URL.

For an application mounted at `/internal`, configure these proxy routes. Preserve the Authorization
request header and all WWW-Authenticate response headers.

| Public path | Upstream path |
| --- | --- |
| `/public/mcp` | `/internal/mcp` |
| `/.well-known/oauth-protected-resource/public/mcp` | `/internal/.well-known/oauth-protected-resource/public/mcp` |

Append `/full` to both sides of both routes for the full profile. Its metadata returns 404 while
disabled. Each client should use its exact endpoint URL as the OAuth resource identifier.

### Keycloak

1. Register a public OpenID Connect client for authorization code with PKCE S256. Register the
   client's exact callback URI. For dynamic registration, check the realm's trusted hosts and
   registration policies. A registration 403 occurs before token issuance.
2. Assign a client scope named `engine-rest` and include it in the token scope. Add an audience
   mapper for `eximeebpms-rest` to access tokens only. Keep **Add to ID token** off.
   The example checks the Keycloak payload claim `typ=Bearer` as an additional discriminator.
3. Ensure `preferred_username` is controlled by the issuer and corresponds to the engine account.
   For claim-based groups, add a group membership mapper, turn **Full group path** off and set
   `eximeebpms.bpm.oauth2.resource-server.group-claim` to its claim name. Prevent collisions with
   privileged local users and groups. See [identity mapping]({{< ref "/reference/rest/overview/authentication.md#identity-and-validation" >}}).
4. Verify that clients requesting `offline_access` have it as an optional client scope.
   Claude Code can request this scope for an offline refresh token. Ensure that the user
   has the `offline_access` realm role, typically through `default-roles-<realm>`, and
   that the client's scope permits that role. If the role check fails during token
   issuance, Keycloak returns "Offline tokens not allowed for the user or client".

The Keycloak 26.8.1 integration test used a pre-registered client with
`http://127.0.0.1:49192/callback` and a fixed audience mapper for both profiles.
See the [Keycloak administration guide](https://www.keycloak.org/docs/latest/server_admin/).

### Microsoft Entra ID

Register the API separately from the interactive client. Expose a delegated scope such as
`mcp.access` under the API's Application ID URI and request v2 access tokens. Grant the client
that permission and register its redirect URI. Use the tenant-specific issuer
`https://login.microsoftonline.com/<tenant-id>/v2.0` and the API's application ID **GUID** as
the accepted audience. Replace the Keycloak user and type settings with a stable identifier
such as `oid` and remove the Keycloak-specific `typ` requirement. Check the resulting IDs
against engine permissions. See [Microsoft's access token claims](https://learn.microsoft.com/en-us/entra/identity-platform/access-token-claims-reference).

Use `[mcp.access]` for REST required scopes. The token's `scp` contains the short name.
Configure MCP to request the full scope, substituting the API's application ID.

```yaml
eximeebpms.bpm.mcp.oauth2:
  scopes-supported: [mcp.access]
  required-scopes: [mcp.access]
  scope-challenge:
    "[mcp.access]": "api://<api-app-id>/mcp.access"
```

Use a pre-registered client ID. Dynamic registration is unavailable for this setup.
Entra consent, scope step-up and Client ID Metadata Documents remain unverified.

### Client setup and verified results

For OAuth, omit static credentials and register the exact redirect URI the client sends.
In [Claude Code](https://code.claude.com/docs/en/mcp), use `claude mcp add --transport http --client-id CLIENT_ID --callback-port 49192 eximeebpms https://bpms.example.org/public/mcp`
with `http://localhost:49192/callback`. In [Codex](https://developers.openai.com/codex/config-reference/),
set the server's `oauth.client_id` and `oauth.callback_port` and check the actual `redirect_uri`
in the URL printed by `codex mcp login eximeebpms --no-browser`. For VS Code, configure an HTTP
server in `mcp.json` and follow its sign-in prompt. Use the callback reported by that client.

Local Linux checks used mixed mode (`basic,oauth2`) at `/mcp` with Keycloak 26.8.1.
Discovery means the client retrieved resource metadata. Interactive login records reported browser sign-in. The Claude Code 2.1.352
and Codex CLI 0.179.0 checks used pre-registered public clients configured to require PKCE S256.

| Client | Static Basic | Static Bearer JWT | Discovery | Interactive login |
| --- | --- | --- | --- | --- |
| Claude Code 2.1.348 | Connected | Connected | Retrieved metadata | Unverified |
| Claude Code 2.1.352 | — | — | — | Signed in, tool call |
| Codex CLI 0.178.0 | 75 tools | 75 tools | Retrieved metadata | Unverified |
| Codex CLI 0.179.0 | — | — | — | Signed in, tool call |
| VS Code 1.151.0 | 75 tools | 75 tools | Resource and authorization server metadata | Unverified |

A dash indicates no recorded result for that version. Tool call means that after signing in as
`alice`, the user reported that `get_current_user` returned `alice` in that client. The Keycloak
admin API showed a user session and an offline session for `alice` on each client. Keycloak's
Trusted Hosts policy rejected dynamic registration for Codex CLI 0.178.0.

Cursor and hosted ChatGPT remain unverified. If a client ignores a static header during discovery,
use its OAuth flow. For headless use, obtain a JWT through a confidential client's client credentials
grant and supply `Authorization: Bearer <access token>` on every request. Refresh it before expiry.
Map the service account to a dedicated engine identity. Verify that the issuer includes the required
scopes and user claim. An application role alone does not satisfy a delegated scope check.

## Connect a client

Choose Streamable HTTP and configure a static header on **every request**. The following settings assume a TLS
endpoint and Run's HTTP Basic authentication. Substitute your host and supply the encoded credentials through your
client's secret store.

```http
POST https://bpms.example.org/mcp HTTP/1.1
Authorization: Basic <base64 of username:password>
```

Base64 is reversible. Use HTTPS and keep the header out of shared configuration and logs. A web application login
does not supply REST credentials.

For Claude Code, run the following in Bash with the username and password of your MCP account.
The password prompt keeps the password out of shell history. Claude Code stores the configured header, so protect
its local configuration as a credential. Use your client's secret store when it supports one.

~~~bash
read -rp 'MCP username: ' MCP_USER
read -rsp 'MCP password: ' MCP_PASSWORD
printf '\n'
MCP_BASIC=$(printf '%s:%s' "$MCP_USER" "$MCP_PASSWORD" | base64 | tr -d '\n')
unset MCP_PASSWORD
claude mcp add --transport http --header "Authorization: Basic $MCP_BASIC" -- eximeebpms https://bpms.example.org/mcp
unset MCP_BASIC MCP_USER
~~~

For another Streamable HTTP client, set the server URL to `https://bpms.example.org/mcp` and add an
`Authorization` entry to its headers with value `Basic <encoded credentials>`. To verify the credentials,
call `search_deployments` with `{"maxResults":1}` using an account with permission to read deployments.
Tool discovery alone does not check REST credentials.

Clients without an `Origin` header can connect by default. Both endpoints reject malformed or unlisted origins
with HTTP 403. If a client sends an origin, list the trusted scheme, host and port in
`eximeebpms.bpm.mcp.allowed-origins` (empty by default), for example `https://agent.example.org`.
Run's REST CORS settings do not apply to MCP.

## Choose a tool

The [curated tool reference]({{< ref "/user-guide/mcp-tool-reference.md" >}}) lists every tool with its effect and REST
operations. Use `tools/list` to read each tool's description, annotations and `inputSchema`. The schema lists argument names,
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

### Read-only account example

Create a dedicated user and group, then grant the group read permissions for the data the agent monitors. With
resource ID `*` these grants cover all definitions; use a definition key or deployment ID to scope them.

| Tools | Resource | Permissions |
| --- | --- | --- |
| `search_deployments` | Deployment | `READ` |
| `search_process_definitions` | Process Definition | `READ`; `READ_INSTANCE` for the instance and incident counts in `searchProcessDefinitionSummaries` |
| `get_process_definition_statistics` | Process Definition | `READ` and `READ_INSTANCE` for runtime statistics, `READ_HISTORY` for historic activity statistics |
| `get_diagram` | Process Definition, Decision Definition or Decision Requirements Definition | `READ` on the resource of the diagram; `READ_INSTANCE` on the Process Definition with `highlightInstanceId` |
| `search_process_instances`, `search_variables`, `search_incidents` | Process Definition | `READ_INSTANCE` |
| `search_jobs` | Process Definition | `READ_INSTANCE`; `READ` for job definitions |
| `search_tasks` | Process Definition | `READ_TASK`; `READ` on Task `*` for the candidate group counts |
| Process-related searches with `history=true` | Process Definition | `READ_HISTORY` |

Instead of `READ_INSTANCE` or `READ_TASK` on the definition you can grant `READ` on **Process Instance** or **Task**.
For other tools, look up each operation's required permissions in the REST reference before adding grants. Keep the
account out of administrator groups and check for broader grants through other groups or global authorizations.
Test the actual account against the data it should see.

Run started with `--mcp` alone has no Admin webapp. You can add `--webapps` to use Admin or provision the account
through REST. For Run's built-in identity service, the following script creates user `mcpagent`, adds it to a new
group `mcpreaders` and grants the permissions above **across all definitions, deployments and tasks**.
Use fresh IDs. The default identity service rejects hyphens in user and group IDs.

Save the script, replace the example URL and run it with Bash, `base64`, `curl` 7.55 or later and `jq`.
Enter the administrator credentials and a new password at the prompts. The script stops on the first HTTP error. Earlier changes remain in place,
so check which steps succeeded before retrying.

~~~bash
#!/usr/bin/env bash
set -eo pipefail
BPMS=https://bpms.example.org/engine-rest
IFS= read -rp 'Administrator username: ' admin
IFS= read -rsp 'Administrator password: ' password; printf '\n'
IFS= read -rsp 'New mcpagent password: ' agent_password; printf '\n'
: "${agent_password:?A password is required}"

auth=$(printf '%s:%s' "$admin" "$password" | base64 | tr -d '\n')
unset password
rest() {
  curl -fsS -H @<(printf 'Authorization: Basic %s\n' "$auth") \
    -H 'Content-Type: application/json' "$BPMS$1" "${@:2}"
}

printf '%s' "$agent_password" | jq -Rs \
  '{profile: {id: "mcpagent", firstName: "MCP", lastName: "Agent"}, credentials: {password: .}}' |
  rest /user/create --data-binary @-
unset agent_password
rest /group/create -d '{"id":"mcpreaders","name":"MCP readers"}'
rest /group/mcpreaders/members/mcpagent -X PUT

grant() {
  jq -n --argjson resource "$1" --args \
    '{type: 1, groupId: "mcpreaders", resourceType: $resource, resourceId: "*", permissions: $ARGS.positional}' \
    "${@:2}" | rest /authorization/create --data-binary @-
}
grant 9 READ                                      # Deployment
grant 6 READ READ_INSTANCE READ_TASK READ_HISTORY # Process Definition
grant 10 READ                                     # Decision Definition
grant 14 READ                                     # Decision Requirements Definition
grant 7 READ                                      # Task
~~~

Type `1` creates a grant. See the [authorization service]({{< ref "/user-guide/process-engine/authorization-service.md" >}})
for resource types and permissions. Connect your MCP client as `mcpagent` and call `search_process_instances`
for a known running instance to verify access.

See the [curated tool reference]({{< ref "/user-guide/mcp-tool-reference.md" >}}) for the effect and REST operations behind each tool.

### Full REST profile

In Run or the starter, set `eximeebpms.bpm.mcp.full-profile.enabled=true` alongside MCP to add `/mcp/full`.
Use a client with deferred tool loading or tool search. The full catalog has hundreds of tools, one per OpenAPI
operation, including destructive operations. Each tool uses its `operationId`, for example `getProcessInstances`.
Pass path and query parameters at the top level and JSON request data in `body`. Use comma-separated text for
query parameters that specify it. Follow the individual schema for arrays and uploads. The same REST permissions apply.

## Limits and REST target

All settings below use the prefix `eximeebpms.bpm.mcp.` and apply to both profiles.

| Setting | Type | Default | Effect |
| --- | --- | --- | --- |
| `enabled` | Boolean | false | Enable MCP in Spring Boot. In Run use `--mcp`. |
| `allowed-origins` | List of origins | Empty | Accept these browser origins. |
| `full-profile.enabled` | Boolean | false | Enable `/mcp/full` alongside the curated profile. |
| `limits.default-max-results` | Integer | 20 | Page size when omitted |
| `limits.max-results` | Integer | 200 | Larger pages are capped. A lower engine query limit takes precedence. |
| `limits.max-binary-size` | Data size | 1 MB | Maximum binary content sent or received in one call. A request body may hold it as base64 plus 4 MB for the other arguments; a larger body gets HTTP 413. |
| `limits.max-response-size` | Data size | 4 MB | Larger non-binary REST responses fail the call |
| `limits.max-in-flight-calls` | Integer | 16 | Excess calls are rejected immediately |
| `rest.connect-timeout` | Duration | 10s | Time to connect to REST |
| `rest.timeout` | Duration | 60s | REST call timeout |
| `rest.base-url` | URI | Local REST API | Override only for a trusted engine, for example `https://engine.example.org/engine-rest`. |
| `rest.forward-bearer-to-remote` | Boolean | false | Allow forwarding a validated token to a trusted HTTPS REST target. Logs a warning at startup. |

For Basic-only remote targets, use HTTPS unless connecting over loopback.
Local bearer calls require a reachable loopback connector. With TLS, the connector must present the server's
own certificate or a trusted certificate valid for the loopback host. A remote target in a bearer mode always requires HTTPS, including loopback.
Enable forwarding only when the remote engine validates the same issuer, audience and required scopes.
Run also requires REST authentication and engine authorization. In mixed mode the remote engine receives
Basic credentials too. Embedded applications require the HTTPS opt-in and warn about unverified protection.

Run normally refuses a remote target in Basic-only mode or without the required bearer opt-in.
The development override `eximeebpms.bpm.run.mcp.allow-unauthenticated=true` permits startup in these
cases. It cannot authorize bearer forwarding. In a bearer mode with authentication enabled, if the opt-in or engine authorization is missing, a valid bearer
can list tools but calls fail without contacting remote REST. Basic credentials can still reach the remote
target. When Run authentication is disabled, MCP can process anonymous calls and drops bearer credentials.

The target is fixed
at startup. The server does not retry calls automatically. After a timeout check the engine state before repeating a write.

With Run REST authentication or bearer authentication enabled, requests without accepted credentials are refused
before the body is read. The endpoint refuses any other request body that is still arriving after 30 seconds
(HTTP 408) and a message of more than 100,000 JSON tokens or nested deeper than 100 levels (a JSON-RPC error). Every
name, value and bracket counts as a token. Send binary content as one base64 string, not as an array of numbers.

## Troubleshoot client calls

| Symptom | What to check |
| --- | --- |
| Tool error with REST HTTP 401 | Send valid credentials on each call. Listing tools does not check the Basic password. |
| Tool error with REST HTTP 403 | Check the account's engine permissions for the underlying operation. |
| HTTP 403 from the MCP endpoint | Check the Bearer scope challenge and the browser’s `Origin` against `allowed-origins`. |
| HTTP 503 with `Retry-After`, or an MCP busy error | Reduce concurrency. Wait before retrying a read. |
| Fixed text such as “the request was rejected” or “not found” | The REST response may be empty or may repeat a request value that MCP suppresses. Check the REST logs if you are authorized to see them. |
| No REST target in a WAR deployment | Set `eximeebpms.bpm.mcp.rest.base-url` explicitly when using an external servlet container. |
| Local HTTPS with client authentication required (`STARTER-MCP011` at startup) | The loopback MCP client does not present a client certificate. Set `server.ssl.client-auth` to `want` or `none`. Alternatively set `rest.base-url` to an engine REST connector that does not require one and protect that connector; In Basic-only mode Run accepts it only with `allow-unauthenticated=true` (`RUN-CR005`). In a bearer mode the connector must use HTTPS and tools receive the token only with `rest.forward-bearer-to-remote=true`. Run also requires its REST authentication and engine authorization; see the remote forwarding rules above. |
| HTTP 413 or 408 from the MCP endpoint | The request body is larger than the limit derived from `limits.max-binary-size`, or was still arriving after 30 seconds. |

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
| `011` | WARN | The web server requires a client certificate, which the tools' REST client does not present |
| `013` | WARN | An embedded application permits forwarding bearer tokens to a remote REST target. Run logs `RUN-CR009` instead. |

With MCP enabled, startup restricts MCP SDK, Apache HTTP client, REST exception and JSON schema validator logging
across the application to INFO or less detail, including explicit child logger settings.
`io.modelcontextprotocol.server.McpStatelessAsyncServer` is limited to WARN or less detail.
Later changes through Actuator, JMX or a Logback configuration reload can expose request data.

The REST API logs a failed tool call like any other failed REST request. Even WARN messages can quote request data.
Restrict access to logs and review retention before connecting clients.
