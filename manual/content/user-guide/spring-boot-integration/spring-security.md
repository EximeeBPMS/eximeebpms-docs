---

title: 'Spring Security OAuth2 Integration'
weight: 80

menu:
  main:
    identifier: "user-guide-spring-security-integration"
    parent: "user-guide-spring-boot-integration"

---


EximeeBPMS provides Spring Security OAuth2 integration with the `eximeebpms-bpm-spring-boot-starter-security` library.
This library contains the Spring Security and Spring Security OAuth2 dependencies along with
configuration classes that integrate Spring Security with EximeeBPMS Webapp's authentication.

This is available both for Spring Boot and EximeeBPMS Run.

EximeeBPMS's integration comes with multiple components and configurations. In the next sections you can find more details to each of them.

# Activate OAuth2

## Spring Boot

In order to enable the Spring Security OAuth2 integration in Spring Boot, add the following dependency to your project:

```xml
<dependency>
  <groupId>org.eximeebpms.bpm.springboot</groupId>
  <artifactId>eximeebpms-bpm-spring-boot-starter-security</artifactId>
</dependency>
```

## EximeeBPMS Run

EximeeBPMS Run already contains the required libraries, all you need to do is to activate them.
In order to enable the Spring Security OAuth2 integration in EximeeBPMS Run, start Run with an extra `--oauth2` argument:

```shell
./start.sh --webapps --rest --oauth2
```

# Auto Configuration

The web application login integration has two default auto configurations. Depending on the OAuth2 client
registration in the application properties (`spring.security.oauth2.client.registration`) either the
`EximeeBpmsSpringSecurityOAuth2AutoConfiguration` or the `EximeeBpmsBpmSpringSecurityDisableAutoConfiguration` will be activated.

## OAuth2 Enabled Configuration

Configuration activates if there is OAuth2 client registration configured. This class configures the Spring
Security filter chain to secure the EximeeBPMS Webapps.

Spring auto configuration class: {{< javadocref page="org/eximeebpms/bpm/spring/boot/starter/security/oauth2/EximeeBpmsSpringSecurityOAuth2AutoConfiguration.html" text="EximeeBpmsSpringSecurityOAuth2AutoConfiguration" >}}

## Spring Security Disabled Auto Configuration

Configuration activates if there is **no** OAuth2 client registration configured. This class configures the Spring
Security filter chain to a permit all mode. In Enterprise, a separate chain protects REST when
you enable [REST access tokens](#rest-access-tokens).

Spring auto configuration class: {{< javadocref page="org/eximeebpms/bpm/spring/boot/starter/security/oauth2/EximeeBpmsBpmSpringSecurityDisableAutoConfiguration.html" text="EximeeBpmsBpmSpringSecurityDisableAutoConfiguration" >}}

# OAuth2 Client Registration

For the client registration, please refer to the official Spring
Security's [OAuth2 Core Configuration][OAuth2Config] documentation to configure your choice of
identity provider.

Once there is an OAuth2 client registration configured and the EximeeBPMS Spring Security OAuth2
integration is enabled, the Webapps will use the configured OAuth2 provider for
authentication.

# User Name Mapping

EximeeBPMS's integration uses the **name** field from Spring Security's principal object as the User ID
in the Webapps.

Spring Security by default uses the subject (`sub`) claim as the principal name. As the User ID in EximeeBPMS is
an important part for authorizations, it's important that the right claim is used. 

Spring Security provides a way to change the default attribute used for the username.
This is the `spring.security.oauth2.client.provider.[providerId].user-name-attribute` from the
above-mentioned [OAuth2 Core Configuration][OAuth2Config].

{{< note title="Heads Up!" class="info" >}}
Make sure to correctly configure which token attribute should be used as the User ID.
{{< /note >}}

## Configuring Initial Authorizations

For creating initial authorizations in your application, you have the following options available:

1. The [Administrator Authorization Plugin]({{< ref "/user-guide/process-engine/authorization-service.md#the-administrator-authorization-plugin" >}})
to grant administrator authorizations for a particular OAuth2 user or group — the recommended option when OAuth2/SSO is your sign-in path, since it doesn't create a local account alongside it.
2. The `eximeebpms.bpm.admin-user` property to create a local administrator user with authorizations:
   ```yaml
   eximeebpms.bpm:
     admin-user:
       id: demo
       password: demo
       firstName: Demo
       lastName: Demo
   ```

  - See [EximeeBPMS Engine Properties]({{< ref "/user-guide/spring-boot-integration/configuration#eximeebpms-engine-properties" >}}) documentation for more details.

{{< note title="Heads Up!" class="warning" >}}
Setting `admin-user.id` while an OAuth2 client registration is also configured (as on this page) now fails
startup with a configuration error by design — creating a full-privilege local account alongside SSO is
usually unintentional. If you deliberately want both (e.g. a local break-glass account), set
`eximeebpms.bpm.admin-user.allow-with-external-identity-provider: true`. Otherwise, prefer option 1 above.
{{< /note >}}

# OAuth2 Identity Provider

Additionally to the OAuth2 login, EximeeBPMS also provides support to use groups from OAuth2.
This is achieved with a custom [identity service]({{< ref "/user-guide/process-engine/identity-service.md" >}}), called {{< javadocref page="org/eximeebpms/bpm/spring/boot/starter/security/oauth2/impl/OAuth2IdentityProvider.html" text="OAuth2IdentityProvider" >}}.

This is a **writable** identity provider (not read-only, unlike the LDAP identity provider) that configures user's groups from the [Spring Security's granted authorities][Authorities].
This identity provider also supports the default EximeeBPMS Database Identity Service as a fallback for authentications for the REST API.

The identity provider is activated by default. You can override this with the following properties:
```yaml
eximeebpms.bpm.oauth2:
  identity-provider:
    enabled: false
```

See [Configuration](#configuration) section for more information.

## Granted Authorities Mapper

We also provide a default granted authorities mapper, that can override the Spring Security
authorities, that are by default populated with the scope (`scp`) claim.

This mapper can be enabled with the `group-name-attribute` property:
```yaml
eximeebpms.bpm.oauth2:
  identity-provider:
    enabled: true
    group-name-attribute: cognito:groups
```

The mapper is only activated if the property is configured.
It supports claims with types of collection of `String`s and `String`.
If the claim is a `String`, it will try to split it with a delimiter which is comma by default.
You can override the default delimiter with the `group-name-delimiter` property.

See [Configuration](#configuration) section for more information.

### Custom Granted Authorities Mapper

Alternatively, you can also define your own [GrantedAuthoritiesMapper][GrantedAuthoritiesMapper], if you need more customization.

In Spring Boot this can be done by registering your own `GrantedAuthoritiesMapper` bean.

In EximeeBPMS Run a JAR file needs to be built and copied into the `userlib` folder.
This needs to contain a [Spring auto configuration][AutoConfig] with the custom granted authorities mapper bean.

## Configuration

All configuration properties of the identity provider start with the prefix `eximeebpms.bpm.oauth2.identity-provider`.
The following properties are available:

<table class="table table-striped">
  <tr>
    <th style="min-width: 150px">Property name</th>
    <th>Description</th>
    <th style="min-width: 100px">Default value</th>
  </tr>
  <tr>
    <th>enabled</th>
    <td>
      Enables the OAuth2 identity provider.<br/>
      <b>Enabled by default!</b>
    </td>
    <td><code>true</code></td>
  </tr>
  <tr>
    <th>group-name-attribute</th>
    <td>Enables and configures the OAuth2 Granted Authorities Mapper.</td>
    <td>-</td>
  </tr>
  <tr>
    <th>group-name-delimiter</th>
    <td>
      Configures the delimiter used in the OAuth2 Granted Authorities Mapper.
      It's only used if the configured <code>group-name-attribute</code> contains <code>String</code> value.
    </td>
    <td><code>,</code> (comma)</td>
  </tr>
</table>

## Limitations

As previously mentioned, this provider is a read-only provider, so creating users, groups or memberships is not available.
Due to the fallback to DB Identity Service this provider is still defined as writeable which means the create buttons are still visible on the Admin pages, but are non-functional.

OAuth2 doesn't return information about other users or groups. This means users and even admins can only see their own user and groups on the Admin pages.

Furthermore, it only shows groups from OAuth2 and doesn't show groups configured in EximeeBPMS database.

## Disabling Identity Provider

With the [above-mentioned property](#configuration), the identity provider can be deactivated.
Without identity provider OAuth2 is only used for authentication. This means, that the user needs to
be also configured with the matching User ID in EximeeBPMS database.

If the user is not available or doesn't have sufficient authorizations, they won't be able to access
the Webapps.

# Logout

We provide support for local and client initiated SSO logout as well.
In order to support both logouts, the EximeeBPMS integration also contains a Frontend Plugin that overrides the Webapps default logout behaviour.
As a consequence, when the Webapp user clicks on the logout, it invokes Spring's logout endpoint (`/logout`) instead of EximeeBPMS's.

## Client Initiated SSO Logout

We support client initiated OIDC SSO logout.
Please refer Spring's [OpenID Connect 1.0 Client-Initiated Logout][SSOLogout] section for more information.

In order to configure this feature, use the following properties:

```yaml
eximeebpms.bpm.oauth2:
  sso-logout:
    enabled: true
    postLogoutRedirectUri: https://eximeebpms.com/
```

## Configuration

All configuration properties of the identity provider start with the prefix `eximeebpms.bpm.oauth2.sso-logout`.
The following properties are available:

<table class="table table-striped">
  <tr>
    <th style="min-width: 150px">Property name</th>
    <th>Description</th>
    <th style="min-width: 100px">Default value</th>
  </tr>
  <tr>
    <th>enabled</th>
    <td>Activates the client initiated OIDC logout feature.</td>
    <td><code>false</code></td>
  </tr>
  <tr>
    <th>post-logout-redirect-uri</th>
    <td>Configures the URI the user is redirected after SSO logout from the provider.</td>
    <td><code>{baseUrl}</code></td>
  </tr>
</table>

## Limitations

Currently, it's not possible to change the default Spring logout endpoint, which is `/logout`.

# Security Recommendations

EximeeBPMS's integration heavily relies on Spring Security's OAuth2 support.

If you decide to use OAuth2 for login in EximeeBPMS, we highly recommend to consult and implement the current industry recommended security standards.
Additionally, also follow the security recommendations specified by your identity provider.

## Token Lifetime

As OAuth2 works with the exchange of tokens and tokens are valid until the specified expiration (`exp`),
it is inevitable that in a few cases tokens might outlive the main SSO session.
Meaning, the user might be already logged out but still have valid tokens on other pages.

In order to minimize the risk of this, we recommend the use of short-lived access tokens along with
refresh tokens.
Refresh tokens can be revoked, and issuing new access tokens require interaction with the provider,
which means the user session can be revalidated more frequently.

# Logging

You can switch the level of the following logger to track bean registrations, user authentication or logout, and token authorizations.
Logging can be enabled for the package via the following property:

```yaml
logging:
  level:
    org.eximeebpms.bpm.spring.boot.starter.security.oauth2: DEBUG
```

# Example

In this section we provide an example configuration with OKTA as OIDC provider.
Additionally, we also mark and explain a few lines:

```yaml
eximeebpms.bpm.oauth2:
 sso-logout: # 1
   enabled: true
   postLogoutRedirectUri: https://eximeebpms.com/
 identity-provider:
   group-name-attribute: okta-groups # 2

spring.security: # 3
 oauth2:
   client:
     registration:
       okta:
         clientId: <clientId>
         clientSecret: <clientSecret>
         scope: openid,profile,email,offline_access # 4
     provider:
       okta:
         issuerUri: <issuerUri>
         user-name-attribute: preferred_username # 5
```

1. Client initiated SSO activated, redirect uri overridden.
2. Identity provider groups loaded from custom `okta-groups` claim.
   - This also needs to be configured on the provider page in order for the id token to contain the claim.
3. Uses the traditional Spring Security properties.
   - Alternatively, `okta-spring-security-oauth2` library and its properties could be used too.
4. Defines the `openid,profile,email,offline_access` scopes.
   - Scopes are provider dependent. `openid` is required usually.
   - In case of OKTA, `profile` and `email` are useful to access firstname, lastname and email in EximeeBPMS but not mandatory.
   - `offline_access` activates the refresh_token grant, not mandatory.
5. Configures the `preferred_username` as the username attribute, which is also used as the EximeeBPMS User ID.

# Disable Auto Configuration

If you wish to use Spring Security but without EximeeBPMS's integration classes, you can do so by
excluding the two auto configuration classes:

Either with the `@EnableAutoConfiguration` annotation:

```java
@EnableAutoConfiguration(exclude={
    EximeeBpmsSpringSecurityOAuth2AutoConfiguration.class,
    EximeeBpmsBpmSpringSecurityDisableAutoConfiguration.class
});
```

Or in the application properties:

```yaml
spring:
  autoconfigure:
    exclude:
      - org.eximeebpms.bpm.spring.boot.starter.security.oauth2.EximeeBpmsSpringSecurityOAuth2AutoConfiguration
      - org.eximeebpms.bpm.spring.boot.starter.security.oauth2.EximeeBpmsBpmSpringSecurityDisableAutoConfiguration
```

For more information, please refer to Spring's [Disabling Specific Auto-configuration Classes][DisableAutoConfig] documentation.

## OAuth2 Endpoints

EximeeBPMS allows configuring the OAuth2 endpoints used by the Spring Security integration to start the login flow and handle the authorization response.

The default values are aligned with Spring Security defaults:

```yaml
eximeebpms:
  bpm:
    oauth2:
      endpoints:
        authorization-base-uri: /oauth2/authorization
        redirection-base-uri: /login/oauth2/code/*
```

The `authorization-base-uri` property defines the base endpoint used to initiate the OAuth2/OIDC login flow.

The `redirection-base-uri` property defines the base callback endpoint used by the OAuth2/OIDC provider to redirect the user back to EximeeBPMS after authentication.

### Running the web application under a custom path

OAuth2 endpoints respect the configured web application path:

```yaml
eximeebpms:
  bpm:
    webapp:
      application-path: /eximeebpms
```

With the configuration above and the default OAuth2 endpoint values, EximeeBPMS exposes the following endpoints:

```text
/eximeebpms/oauth2/authorization/{registrationId}
/eximeebpms/login/oauth2/code/{registrationId}
```

This allows the web application to be exposed behind a reverse proxy or Kubernetes Ingress under a single URL prefix, without additional routing rules for `/oauth2` and `/login`.

### Redirect URI configuration

The `redirection-base-uri` value must be aligned with the OAuth2 client redirect URI:

```properties
spring.security.oauth2.client.registration.*.redirect-uri
```

For an application exposed under `/eximeebpms`, the redirect URI should include the same prefix:

```properties
SPRING_SECURITY_OAUTH2_CLIENT_REGISTRATION_AZURE_REDIRECT_URI={baseUrl}/eximeebpms/login/oauth2/code/{registrationId}
```

The same callback URL must also be configured on the OAuth2/OIDC provider side, for example in Azure Entra ID:

```text
https://adm.example.org/eximeebpms/login/oauth2/code/azure
```

{{< note title="Note" class="warning" >}}
The `eximeebpms.bpm.oauth2.endpoints.redirection-base-uri` property must be aligned with `spring.security.oauth2.client.registration.*.redirect-uri`.

If you change `redirection-base-uri`, update the OAuth2 client `redirect-uri` and the callback URL configured in the OAuth2/OIDC provider.
{{< /note >}}

### Environment variables

The endpoint properties can be overridden with environment variables:

```properties
EXIMEEBPMS_BPM_OAUTH2_ENDPOINTS_AUTHORIZATION_BASE_URI=/oauth2/authorization
EXIMEEBPMS_BPM_OAUTH2_ENDPOINTS_REDIRECTION_BASE_URI=/login/oauth2/code/*
```

Example with custom endpoint paths:

```properties
EXIMEEBPMS_BPM_OAUTH2_ENDPOINTS_AUTHORIZATION_BASE_URI=/custom/oauth2/authorization
EXIMEEBPMS_BPM_OAUTH2_ENDPOINTS_REDIRECTION_BASE_URI=/custom/oauth2/callback/*
SPRING_SECURITY_OAUTH2_CLIENT_REGISTRATION_AZURE_REDIRECT_URI={baseUrl}/eximeebpms/custom/oauth2/callback/{registrationId}
```

### Reverse proxy and Ingress

When EximeeBPMS runs behind a reverse proxy, load balancer, or Kubernetes Ingress, enabling forwarded header support is recommended:

```properties
SERVER_FORWARD_HEADERS_STRATEGY=framework
```

This is especially important when the OAuth2 client `redirect-uri` uses the `{baseUrl}` placeholder.

### REST API

The `eximeebpms.bpm.webapp.application-path` setting applies to the web application and to the OAuth2 endpoints used by the web login flow.

It does not automatically change the REST API path. If the REST API is exposed under `/engine-rest`, the reverse proxy or Ingress configuration should continue to route `/engine-rest` separately.

[SpringSecurity]: https://docs.spring.io/spring-security/reference/index.html
[SpringSecurityOAuth2]: https://docs.spring.io/spring-security/reference/servlet/oauth2/index.html
[OAuth2Config]: https://docs.spring.io/spring-security/reference/servlet/oauth2/login/core.html
[Authorities]: https://docs.spring.io/spring-security/reference/servlet/authorization/architecture.html
[GrantedAuthoritiesMapper]: https://docs.spring.io/spring-security/reference/servlet/oauth2/login/advanced.html#oauth2login-advanced-map-authorities
[DisableAutoConfig]: https://docs.spring.io/spring-boot/reference/using/auto-configuration.html#using.auto-configuration.disabling-specific
[AutoConfig]: https://docs.spring.io/spring-boot/reference/features/developing-auto-configuration.html#features.developing-auto-configuration.locating-auto-configuration-candidates
[SSOLogout]: https://docs.spring.io/spring-security/reference/reactive/oauth2/login/logout.html#oauth2login-advanced-oidc-logout


# REST access tokens

**Enterprise Edition only.** Include the REST starter and
`org.eximeebpms.bpm.springboot:eximeebpms-bpm-spring-boot-starter-security`. Use the issuer,
audiences and identity settings from [JWT access tokens]({{< ref "/reference/rest/overview/authentication.md#jwt-access-tokens" >}}).
Replace the Run authentication settings with these embedded application switches.

| `eximeebpms.bpm.oauth2.resource-server.enabled` | `basic-enabled` under the same prefix | Starter behavior |
| --- | --- | --- |
| `false` (default) | Either | The application supplies REST authentication. |
| `true` | `false` (default) | Bearer JWT only |
| `true` | `true` | Bearer JWT or HTTP Basic |

Keep Jersey in servlet mode. Registering the engine authentication filter with `spring.jersey.type=filter`
prevents startup, including Basic deployments. With bearer enabled, the starter registers the filter on
the Jersey servlet by default. Set `eximeebpms.bpm.oauth2.resource-server.register-filter=false` only if
your own bearer-capable engine filter covers the entire REST mapping, including named engines, for
REQUEST dispatches after Spring Security. Missing coverage stops startup.

The OAuth2 identity provider reads web application login identities only. Basic and bearer requests use
the configured REST identity mapping. A resource server can run without an interactive login client.
