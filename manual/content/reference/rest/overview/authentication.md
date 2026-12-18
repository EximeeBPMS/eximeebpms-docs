---

title: "Configure Authentication"
description: "Configure HTTP Basic for REST or use JWT access tokens in Enterprise Run and Spring Boot."
weight: 10

menu:
  main:
    identifier: "rest-api-overview-authentication"
    parent: "rest-api-overview"

---

The REST API ships with an implementation of [HTTP Basic Authentication](http://en.wikipedia.org/wiki/Basic_access_authentication). By default it is switched off, but can be activated by adding a servlet filter as follows:

```xml
<filter>
  <filter-name>eximeebpms-auth</filter-name>
  <filter-class>
    org.eximeebpms.bpm.engine.rest.security.auth.ProcessEngineAuthenticationFilter
  </filter-class>
  <async-supported>true</async-supported>
  <init-param>
    <param-name>authentication-provider</param-name>
    <param-value>org.eximeebpms.bpm.engine.rest.security.auth.impl.HttpBasicAuthenticationProvider</param-value>
  </init-param>
</filter>
<filter-mapping>
  <filter-name>eximeebpms-auth</filter-name>
  <url-pattern>/*</url-pattern>
</filter-mapping>
```

Any engine-specific request will then be authenticated against that engine's identity service. The GET `/engine` request that supplies a list of all available process engines is the only request that does not require authentication. Any request that does not address a specific engine (i.e., it is not of the form `/engine/{name}/...`) will be authenticated against the default engine.

In the pre-built distributions, the engine authentication is switched off by default. You may have a look at the distribution's `web.xml` file and remove the comment markers from the above mentioned filter declaration to activate authentication.

Note that HTTP Basic Authentication *does not provide encryption* and should be secured by an SSL connection.

The authentication provider is exchangeable. You can implement the interface `org.eximeebpms.bpm.engine.rest.security.auth.AuthenticationProvider` to provide another authentication method and change the filter's initialization parameter accordingly.

# RESTEasy Specifics

The authentication filter works fine whenever the JAX-RS application containing the REST API is deployed as a servlet. This is not necessarily the case. One such case we are aware of is with some types of RESTEasy deployments:

RESTEasy allows deployment of a JAX-RS application as a servlet filter (see the [RESTEasy docs](http://docs.jboss.org/resteasy/docs/2.3.5.Final/userguide/html/Installation_Configuration.html#filter)). If you choose this method to deploy the REST API application, the authentication filter requires an extra init-param named `rest-url-pattern-prefix`. The value has to correspond to the servlet path (see [HttpServletRequest#getServletPath()](http://docs.oracle.com/javaee/6/api/javax/servlet/http/HttpServletRequest.html#getServletPath%28%29)) as in the case that the JAX-RS application is deployed as a servlet.

Example: If the RESTEasy configuration is

```xml
<filter>
  <filter-name>Resteasy</filter-name>
  <filter-class>
      org.jboss.resteasy.plugins.server.servlet.FilterDispatcher
  </filter-class>
  <init-param>
      <param-name>jakarta.ws.rs.Application</param-name>
      <param-value>org.eximeebpms.bpm.engine.rest.impl.application.DefaultApplication</param-value>
  </init-param>
</filter>
<filter-mapping>
  <filter-name>Resteasy</filter-name>
  <url-pattern>/*</url-pattern>
</filter-mapping>
```

the following init-param has to be set:

```xml
<init-param>
  <param-name>rest-url-pattern-prefix</param-name>
  <param-value></param-value>
</init-param>
```

In the example above the value is empty because the RESTEasy filter mapping is `/\*` and a servlet with that mapping would have an empty servlet path. Similarly, the filter mapping url `/rest/\*` maps to the init-param `/rest` and so on.

## Enterprise Edition

### JWT access tokens

In Run, start with `./start.sh --rest --oauth2` and add these settings to the active YAML configuration.
Use your issuer's exact URL and an audience reserved for API access tokens. Replace the demo password
before starting with a new database. Grant engine permissions to the mapped user or groups.

```yaml
eximeebpms.bpm:
  run.auth:
    enabled: true
    authentication: oauth2
  authorization.enabled: true
  oauth2.resource-server:
    user-claim: sub
    required-scopes: [engine-rest]
spring.security.oauth2.resourceserver.jwt:
  issuer-uri: https://idp.example.org/realms/bpm
  audiences: [eximeebpms-rest]
```

With `eximeebpms.bpm.run.auth.enabled=true`, choose `eximeebpms.bpm.run.auth.authentication`
according to the clients that need access.

| Run mode | Credentials accepted by REST and protected Actuator endpoints |
| --- | --- |
| `basic` (default) | HTTP Basic |
| `oauth2` | Bearer JWT |
| `basic,oauth2` | Either scheme, one per request |

Run derives the resource server switches from this list. Conflicting switches, unknown or duplicate methods
and missing bearer prerequisites stop startup. With authentication disabled, the method list alone leaves
REST open. See [Run monitoring]({{< ref "/user-guide/process-engine/application-monitoring.md#http-export-and-authentication" >}})
for session precedence and access rules. In an embedded application use the
[Spring Security starter]({{< ref "/user-guide/spring-boot-integration/spring-security.md#rest-access-tokens" >}}).

Send one `Authorization: Bearer <access token>` header per request over HTTPS. A web application cookie alone
cannot authenticate a REST request. Use `GET /engine-rest/authentication/me` to check the engine identifier.
The engine list at `/engine-rest/engine` remains public. A rejected token returns HTTP 401 with
`invalid_token`. On protected engine resources this includes a token that passes validation but
whose configured user claim is missing, blank or not a string. The response then carries only the
`invalid_token` bearer challenge, also with Basic enabled. On such a 401, also check the `user-claim`
mapping. A valid token missing required scopes returns 403 with `insufficient_scope`.
Engine authorization then determines which operations the caller can perform.

### Identity and validation

The following properties share the prefix `eximeebpms.bpm.oauth2.resource-server`.

| Property | Default | Effect |
| --- | --- | --- |
| `user-claim` | `sub` | Required nonblank string used as the engine user ID. Authorization errors can show this ID. |
| `group-claim` | Unset | Look up groups through the identity service. When configured, use only the claim's string or array values. A missing claim gives no groups. |
| `group-claim-delimiter` | Comma | Splits a single string containing multiple group IDs. |
| `required-scopes` | Empty | Require every listed value in `scope` or `scp` for bearer requests. Basic bypasses this check. |
| `required-claims` | Empty | Require exact string values, for example `{typ: Bearer}` for Keycloak access tokens. |
| `jws-algorithms` | RS256, ES256, PS256 | Allowed asymmetric signatures. |
| `clock-skew` | 60s | Timestamp tolerance. |
| `http-timeout` | 5s | Connect and read timeout for discovery and signing keys. |
| `discovery-retry-initial`, `discovery-retry-max` | 1s, 60s | Failed discovery retries use increasing delays up to the maximum. |

Choose stable, issuer-controlled IDs. Prevent users from choosing a name or group that matches a privileged
local account or group. Use an opaque identifier if displaying an email address would disclose personal data.
Database identity lookup supports web application OAuth2 login alongside REST. For LDAP lookup, disable
the web application OAuth2 identity provider with `eximeebpms.bpm.oauth2.identity-provider.enabled=false`.

The resource server discovers signing keys on first use. Both the issuer and key set require HTTPS except
on loopback. Redirects are rejected. A discovery failure can cause 401 even after successful startup.
Tokens need a valid signature, matching issuer, an accepted audience and an expiration time. Sender-constrained
tokens with `cnf` are rejected. Keep the API audience off ID tokens. If both token types share that audience,
a signed ID token may pass the same checks unless an access-token-specific claim distinguishes them.
